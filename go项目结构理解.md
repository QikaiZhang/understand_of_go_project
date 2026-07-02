# Go 项目结构理解

> 这份笔记是第一阶段的核心内容：在写任何业务代码之前，先搞清楚一个 Go 项目该长什么样。

---

## 为什么目录结构值得认真对待

很多人刚开始学 Go，随手建一个文件夹就开始写代码，项目一大就乱了。好的目录结构本质上是在回答一个问题：这段代码将来改动的时候，改动范围能不能控制在最小？

Go 官方没有强制的目录规范，但社区经过多年沉淀形成了一套大家都认可的实践。理解它，才能读懂 etcd、MinIO、Asynq 这些大项目的源码结构。

---

## 一、Go 官方推荐目录

下面是一个比较完整的中大型 Go 项目目录布局：

```
myproject/
    cmd/
    internal/
    pkg/
    api/
    configs/
    scripts/
    docs/
    deployments/
    test/
    go.mod
    go.sum
    Makefile
    README.md
```

每个目录都有自己明确的职责，下面逐一解释。

---

## 二、各目录详解

### cmd — 程序入口

cmd 目录放每一个可执行程序的入口，通常每个二进制对应一个子目录，里面只有一个 main.go。

```
cmd/
    server/
        main.go
    worker/
        main.go
    migrate/
        main.go
```

**为什么 cmd 里只放 main，不放业务逻辑？**

因为 main 包在 Go 里是特殊的，其他包无法 import main 包。如果你把业务逻辑写在 main 包里，那段逻辑就永远无法被复用，也无法被单独测试。

cmd/main.go 里只做三件事：读配置、初始化依赖、启动服务。所有真正的逻辑都在 internal 或 pkg 里面。

---

### internal — 核心业务实现

internal 是整个项目最重要的目录，绝大部分业务代码都住在这里。

**为什么 internal 不能被外部引用？**

这不是约定，是 Go 编译器的强制规则。只要代码放在 internal 目录下，Go 编译器会拒绝任何该模块外部的包 import 它。这意味着你可以随时重构 internal 里的代码，不用担心破坏其他项目。

internal 内部通常按职责分层：

```
internal/
    handler/        HTTP / gRPC 接入层
    service/        业务逻辑层
    repo/           数据访问层
    domain/         核心数据结构和接口
    infra/          基础设施适配（Redis、Kafka、外部API）
    config/         配置结构体和加载逻辑
    middleware/     认证、限流、日志等横切关注点
```

这几层的具体职责在后面「分层设计」章节详细说。

---

### pkg — 可对外分享的公共库

pkg 里放的代码是你愿意对外承诺稳定 API 的东西，外部项目可以 import 它。

常见的场景：工具函数、通用的错误类型、通用的分页结构体。

**什么时候用 pkg，什么时候用 internal？**

问自己一个问题：这段代码，我愿意让别的项目直接用吗？如果改了这里，我愿意保持向后兼容吗？

如果愿意，放 pkg。如果不愿意，放 internal。大多数业务代码应该在 internal 里，pkg 保持轻量。

---

### api — 接口定义文件

api 目录放协议文件，不是代码逻辑。常见的是 Protobuf 定义文件（.proto）或 OpenAPI 规范文件（openapi.yaml）。

```
api/
    v1/
        task.proto
        user.proto
    openapi.yaml
```

这里的原则是：接口定义和实现分离。api 目录是「契约」，internal 是「履约」。

---

### configs — 配置文件模板

放配置文件的模板或示例，比如 config.yaml.example、config.dev.yaml 等。

注意：真实的生产配置（含密钥）绝对不提交到代码仓库，configs 里只放模板。

---

### scripts — 构建和生成脚本

放 Shell 脚本、Python 脚本或其他辅助脚本，用于构建、代码生成、数据库迁移等自动化任务。

比如 protoc 的代码生成命令、数据库 schema 初始化脚本，都可以放在这里。

---

### docs — 文档

设计文档、架构说明、接口文档。如果用了 Swagger，生成的 HTML 文档也可以放在这里。

---

### deployments — 部署配置

Kubernetes 的 yaml 配置文件、Docker Compose 文件、Helm Chart 等，都放在这里。

---

### test — 集成测试和端到端测试

Go 的单元测试文件（_test.go）通常放在和源码相同的目录里，test 目录专门放需要真实环境的集成测试、端到端测试，或者测试用的 fixtures 数据。

---

## 三、分层设计：为什么 service 不直接操作数据库

这是整个目录理解里最关键的问题。

一个 HTTP 请求进来，完整的流动路径是这样的：

```
HTTP 请求
    ↓
handler（解析请求参数、验证格式、调用 service、序列化响应）
    ↓
service（执行业务规则、协调多个数据源、不知道 HTTP 是什么）
    ↓
repo（执行 SQL 或 ORM、返回 domain 对象、不知道业务规则是什么）
    ↓
数据库
```

**handler 的职责**

handler 是系统和外部世界的边界，它懂 HTTP，懂状态码，懂请求体的 JSON 格式。但它不应该知道业务规则。

handler 不写这样的代码：
```go
// 错误示范：handler 直接查数据库
rows, _ := db.Query("SELECT * FROM tasks WHERE status = 'pending'")
```

handler 只这样写：
```go
// 正确做法：handler 只调用 service
tasks, err := svc.ListPendingTasks(ctx, userID)
```

**service 的职责**

service 是业务规则的唯一居所。它知道「创建任务需要先检查配额」，但它不知道「HTTP 404 是什么意思」，也不写 SQL。

service 依赖的是接口，不是具体实现：
```go
type TaskService struct {
    repo TaskRepo    // 这是接口，不是具体的数据库实现
    cache CacheRepo
}
```

这样做的直接好处：写单元测试的时候，把 repo mock 掉就可以了，完全不需要真实数据库。这才是测试友好的设计。

**repo 的职责**

repo 是唯一碰数据库的地方。它懂 SQL，懂事务，懂数据库特有的错误类型，但它不懂业务。

repo 只翻译「数据库语言」和「业务语言」之间的差距：
```go
func (r *taskRepo) FindByID(ctx context.Context, id int64) (*domain.Task, error) {
    // 把数据库的 row 转换成 domain.Task，把 sql.ErrNoRows 转换成业务错误
}
```

---

## 四、几个著名项目的目录结构

### Asynq（Redis 任务队列）

Asynq 是一个纯库项目，它就是让别人 import 用的，所以几乎没有 cmd，也没有 internal，核心代码全部在根目录暴露。

```
asynq/
    client.go        任务提交入口
    server.go        任务消费入口
    inspector.go     监控和管理工具
    queue.go
    task.go
    internal/        内部实现，不对外暴露
        base/
        rdb/         Redis 操作封装
    tools/
        asynq/       命令行工具的 cmd 入口
            main.go
```

**关键判断**：Asynq 是库，不是服务。库项目的根目录就是公开 API，不需要 pkg 那层套壳。

---

### etcd（分布式键值存储）

etcd 是一个大型分布式系统，多个二进制、多个模块，典型的企业级结构。

```
etcd/
    cmd/
        etcd/        etcd 服务器入口
            main.go
        etcdctl/     命令行客户端入口
            main.go
    client/          对外暴露的 Go 客户端库
        v3/
    server/          服务器核心逻辑（相当于 internal）
        auth/
        embed/
        etcdserver/
        lease/
        mvcc/        多版本并发控制
        wal/         预写日志
    pkg/             跨包通用工具
        types/
        fileutil/
    api/             API 定义（protobuf）
        etcdserverpb/
    tests/           集成测试
```

**关键判断**：etcd 有两个对外产品（服务器 + 客户端），所以 cmd 有两个入口。服务器内部实现没有用 internal 这个名字而是用了 server，但思路是一样的，外部不应该直接引用这里。

---

### MinIO（对象存储）

MinIO 是一个高性能对象存储服务，代码量巨大，目录组织非常清晰。

```
minio/
    cmd/             所有的命令入口（server、gateway 等）
        main.go
        server-main.go
        gateway-main.go
        object-handlers.go    HTTP handler 也在 cmd 下（MinIO 的特殊做法）
    internal/
        auth/
        config/
        crypto/
        event/
        logger/
    pkg/             通用工具库
        madmin/      管理 API 客户端（对外暴露）
        s3utils/
    docs/
    deployments/
        docker-compose/
        k8s/
```

**关键判断**：MinIO 把 HTTP handler 放在 cmd 下而不是 internal/handler，这是个有争议的做法，但因为 MinIO 只有一个服务器二进制，handler 不需要复用，就在 cmd 下管理。这说明目录结构没有绝对标准，要根据项目实际情况判断。

---

### Gin（Web 框架）

Gin 作为库项目，结构比服务类项目简单很多。

```
gin/
    gin.go           核心 Engine
    router.go
    context.go       最核心的 Context 对象
    middleware/      内置中间件
    render/          响应渲染
    binding/         请求参数绑定
    internal/
        json/        JSON 库的内部适配
    examples/        示例代码（不是 cmd，是给使用者参考的）
    testdata/
```

**关键判断**：Gin 是框架库，根目录就是公开 API。它的 internal 只有很少量的内部实现细节。

---

## 五、Web 项目的典型布局

如果你在做一个后端服务（HTTP API 服务），internal 的分层通常是这样的：

```
internal/
    handler/         或者叫 http/、transport/、controller/
        task.go
        user.go
        middleware.go
    service/         或者叫 usecase/、biz/
        task.go
        user.go
    repo/            或者叫 store/、dao/、repository/
        task.go
        user.go
    domain/          或者叫 model/、entity/
        task.go
        user.go
    infra/
        db.go        数据库连接初始化
        redis.go
        kafka.go
```

这些名字（handler、service、repo）各项目叫法不完全一样，但分层的意图是相通的：

- handler 这一层：知道 HTTP，不知道业务
- service 这一层：知道业务，不知道 HTTP 和 SQL
- repo 这一层：知道 SQL，不知道业务
- domain 这一层：只有数据结构，没有任何外部依赖

---

## 六、判断清单

面对一段代码，怎么决定放在哪里？

这段代码只在这个项目内部用吗？ → 放 internal

这段代码是对外承诺稳定的公共库吗？ → 放 pkg

这是程序启动入口吗？ → 放 cmd

这是协议定义文件（proto/openapi）吗？ → 放 api

这是配置文件模板吗？ → 放 configs

这是 K8s 或 Docker 配置吗？ → 放 deployments

这是需要真实环境的集成测试吗？ → 放 test

---

## 七、小结

Go 项目的目录结构，本质上是在管理「变化」。

internal 的存在是为了保护你：里面的代码随时可以重构，不怕影响外部。

分层（handler、service、repo）的存在是为了让每一层只承担一种职责，改数据库不影响业务逻辑，改协议不影响数据访问。

cmd 只放入口，是为了让业务代码可以被测试、被复用。

这三个设计原则弄懂了，你看任何大型 Go 项目的目录，都会觉得自然。
