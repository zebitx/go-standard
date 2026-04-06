# Go Web 项目规范文档 —— 三层架构（简单 CRUD）

> 适用场景：业务逻辑简单、以 CRUD 为主的项目
> 版本：v1.0 | 更新时间：2026-04-06

---

## 目录

1. [适用场景](#一适用场景)
2. [技术栈](#二技术栈)
3. [项目结构](#三项目结构)
4. [分层职责](#四分层职责)
5. [各层规范与示例](#五各层规范与示例)
6. [配置管理](#六配置管理)
7. [统一响应](#七统一响应)
8. [错误处理](#八错误处理)
9. [日志规范](#九日志规范)
10. [中间件规范](#十中间件规范)
11. [数据库规范](#十一数据库规范)
12. [对象创建与依赖管理](#十二对象创建与依赖管理)
13. [单元测试](#十三单元测试)
14. [Makefile 参考](#十四makefile-参考)

---

## 一、适用场景

满足以下条件的项目推荐使用三层架构：

- 业务逻辑简单，主要为增删改查
- 团队规模较小（1~5 人）
- 项目生命周期较短或快速验证阶段
- 无复杂领域规则、无跨领域业务编排

> ⚠️ 当业务规则变得复杂、领域之间强耦合时，应考虑迁移至 DDD 分层架构。

---

## 二、技术栈

| 层级 | 库 | 说明 |
|------|----|------|
| Web 框架 | Gin v1.9+ | 高性能 HTTP 框架 |
| ORM | GORM v2.0+ | 支持 MySQL / PostgreSQL |
| 缓存 | go-redis v9+ | Redis 客户端 |
| 配置 | Viper v1.18+ | 多环境配置管理 |
| 日志 | Zap v1.27+ | 高性能结构化日志 |
| 参数校验 | validator v10+ | Gin 内置集成 |
| JWT | golang-jwt v5+ | 接口鉴权 |
| API 文档 | swaggo/swag | 自动生成 Swagger |
| 依赖注入 | Wire v0.6+ | 编译时依赖注入 |
| 单元测试 | testify v1.9+ | 断言 + Mock |

---

## 三、项目结构

```
myproject/
├── cmd/
│   ├── server/
│   │   └── main.go             # 极简入口，只做启动（加载配置 + 调用 app.Run）
│   └── migrate/
│       └── main.go             # 数据库迁移入口
│
├── internal/
│   ├── app/                    # 应用初始化与启动逻辑
│   │   └── app.go
│   ├── config/                 # 配置（仅限内部使用）
│   │   └── config.go           # 配置结构体与加载
│   ├── handler/                # 第一层：接收请求，返回响应
│   │   ├── router.go           # 路由注册
│   │   ├── user.go
│   │   └── order.go
│   ├── service/                # 第二层：业务逻辑
│   │   ├── user.go
│   │   └── order.go
│   ├── repository/             # 第三层：数据库操作
│   │   ├── user.go
│   │   └── order.go
│   ├── model/                  # 数据库表结构体
│   │   ├── user.go
│   │   └── order.go
│   ├── dto/                    # 请求 / 响应结构体
│   │   ├── user.go
│   │   └── order.go
│   ├── response/               # 统一响应封装（依赖 Gin，仅内部使用）
│   │   └── response.go
│   ├── middleware/             # 中间件
│   │   ├── auth.go
│   │   ├── logger.go
│   │   └── cors.go
│   └── wire/                   # 依赖注入
│       ├── wire.go
│       └── wire_gen.go
│
├── configs/                    # 配置文件（yaml，不含 Go 代码）
│   ├── config.dev.yaml         # 开发环境
│   └── config.prod.yaml        # 生产环境
│
├── api/                        # API 定义文件（手写的 OpenAPI / Swagger yaml）
│
├── pkg/                        # 通用工具（无框架依赖，可跨项目复用）
│   ├── encrypt/                # 加密工具
│   └── pagination/             # 分页工具
│
├── docs/                       # swag 自动生成的 Swagger 文档
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

---

## 四、分层职责

```
HTTP 请求
    │
    ▼
┌─────────────────────────────────┐
│         Handler 层              │
│  • 参数绑定与校验                │
│  • 调用 Service                 │
│  • 返回统一响应                  │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│         Service 层              │
│  • 业务逻辑处理                  │
│  • 事务控制                     │
│  • 调用 Repository              │
└─────────────┬───────────────────┘
              │
              ▼
┌─────────────────────────────────┐
│        Repository 层            │
│  • 数据库 CRUD                  │
│  • 禁止包含业务逻辑              │
└─────────────────────────────────┘
```

### 层间调用规则

- ✅ Handler → Service → Repository（只能单向调用）
- ❌ Repository 不能调用 Service
- ❌ Handler 不能直接调用 Repository
- ❌ 同层之间不互相调用

### 跨模块业务编排

当一个业务操作需要协调多个 Service 时，**不能让 Service 互相调用**，应在上层进行编排。

**简单场景**：直接在 Handler 中串联多个 Service：

```go
func (h *OrderHandler) Create(c *gin.Context) {
    // Handler 协调多个 Service，各自完成自己的职责
    user, err := h.userService.GetByID(c.Request.Context(), req.UserID)
    if err != nil || user == nil {
        response.Fail(c, http.StatusBadRequest, "用户不存在")
        return
    }
    if err := h.orderService.Create(c.Request.Context(), req); err != nil {
        response.Fail(c, http.StatusInternalServerError, err.Error())
        return
    }
    response.Success(c, nil)
}
```

**复杂场景**：抽出 Facade 层，放在 `internal/facade/` 下，专门负责跨模块编排：

```
Handler
   ↓
Facade（编排多个 Service，不含数据库操作）
   ↓           ↓            ↓
UserService  OrderService  StockService
   ↓              ↓
UserRepo     OrderRepo
```

```go
// internal/facade/checkout.go
type CheckoutFacade struct {
    userService  service.UserService
    orderService service.OrderService
    stockService service.StockService
}

func (f *CheckoutFacade) Checkout(ctx context.Context, req *dto.CheckoutRequest) error {
    if _, err := f.userService.GetByID(ctx, req.UserID); err != nil {
        return err
    }
    if err := f.stockService.Deduct(ctx, req.ItemID, req.Quantity); err != nil {
        return err
    }
    return f.orderService.Create(ctx, req)
}
```

> Facade 只做编排，不直接操作数据库；当 Facade 逻辑越来越重时，说明业务已超出三层架构的适用范围，应考虑迁移至 DDD。

---

## 五、各层规范与示例

### 5.1 Model 层

Model 只描述数据库表结构，不包含业务逻辑。

```go
// internal/model/user.go
type User struct {
    gorm.Model
    Username string `gorm:"uniqueIndex;size:50;not null"`
    Email    string `gorm:"uniqueIndex;size:100;not null"`
    Password string `gorm:"size:255;not null"`
    Status   int8   `gorm:"default:1;comment:1启用 0禁用"`
}
```

### 5.2 DTO 层

DTO 负责定义请求和响应的数据结构，与 Model 分离。

```go
// internal/dto/user.go

// 创建用户请求
type CreateUserRequest struct {
    Username string `json:"username" binding:"required,min=3,max=20"`
    Password string `json:"password" binding:"required,min=8"`
    Email    string `json:"email"    binding:"required,email"`
}

// 用户响应（不返回密码）
type UserResponse struct {
    ID       uint   `json:"id"`
    Username string `json:"username"`
    Email    string `json:"email"`
    Status   int8   `json:"status"`
}
```

### 5.3 Repository 层

只负责数据库操作，接口与实现分离。

```go
// internal/repository/user.go

// 接口定义
type UserRepository interface {
    FindByID(ctx context.Context, id uint) (*model.User, error)
    FindByUsername(ctx context.Context, username string) (*model.User, error)
    Create(ctx context.Context, user *model.User) error
    Update(ctx context.Context, user *model.User) error
    Delete(ctx context.Context, id uint) error
    List(ctx context.Context, page, pageSize int) ([]*model.User, int64, error)
}

// 实现
type userRepository struct {
    db *gorm.DB
}

func NewUserRepository(db *gorm.DB) UserRepository {
    return &userRepository{db: db}
}

func (r *userRepository) FindByID(ctx context.Context, id uint) (*model.User, error) {
    var user model.User
    err := r.db.WithContext(ctx).First(&user, id).Error
    if errors.Is(err, gorm.ErrRecordNotFound) {
        return nil, nil
    }
    return &user, err
}

func (r *userRepository) List(ctx context.Context, page, pageSize int) ([]*model.User, int64, error) {
    var users []*model.User
    var total int64
    offset := (page - 1) * pageSize

    err := r.db.WithContext(ctx).Model(&model.User{}).Count(&total).
        Offset(offset).Limit(pageSize).Find(&users).Error
    return users, total, err
}
```

### 5.4 Service 层

只包含业务逻辑，接口与实现分离。

```go
// internal/service/user.go

type UserService interface {
    GetByID(ctx context.Context, id uint) (*dto.UserResponse, error)
    Create(ctx context.Context, req *dto.CreateUserRequest) error
    List(ctx context.Context, page, pageSize int) ([]*dto.UserResponse, int64, error)
}

type userService struct {
    userRepo repository.UserRepository
}

func NewUserService(userRepo repository.UserRepository) UserService {
    return &userService{userRepo: userRepo}
}

func (s *userService) Create(ctx context.Context, req *dto.CreateUserRequest) error {
    // 检查用户名是否已存在
    existing, err := s.userRepo.FindByUsername(ctx, req.Username)
    if err != nil {
        return fmt.Errorf("查询用户失败: %w", err)
    }
    if existing != nil {
        return errors.New("用户名已存在")
    }

    // 密码加密
    hashed, err := encrypt.HashPassword(req.Password)
    if err != nil {
        return fmt.Errorf("密码加密失败: %w", err)
    }

    user := &model.User{
        Username: req.Username,
        Email:    req.Email,
        Password: hashed,
    }
    return s.userRepo.Create(ctx, user)
}
```

### 5.5 Handler 层

只负责 HTTP 相关逻辑，不写业务代码。

```go
// internal/handler/user.go

type UserHandler struct {
    userService service.UserService
}

func NewUserHandler(userService service.UserService) *UserHandler {
    return &UserHandler{userService: userService}
}

// @Summary 创建用户
// @Tags    用户管理
// @Accept  json
// @Produce json
// @Param   body body dto.CreateUserRequest true "请求参数"
// @Success 200  {object} response.Response
// @Router  /api/v1/users [post]
func (h *UserHandler) Create(c *gin.Context) {
    var req dto.CreateUserRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        response.Fail(c, http.StatusBadRequest, err.Error())
        return
    }

    if err := h.userService.Create(c.Request.Context(), &req); err != nil {
        response.Fail(c, http.StatusInternalServerError, err.Error())
        return
    }
    response.Success(c, nil)
}

func (h *UserHandler) GetUser(c *gin.Context) {
    idStr := c.Param("id")
    id, err := strconv.ParseUint(idStr, 10, 64)
    if err != nil {
        response.Fail(c, http.StatusBadRequest, "无效的用户ID")
        return
    }

    user, err := h.userService.GetByID(c.Request.Context(), uint(id))
    if err != nil {
        response.Fail(c, http.StatusInternalServerError, err.Error())
        return
    }
    if user == nil {
        response.Fail(c, http.StatusNotFound, "用户不存在")
        return
    }
    response.Success(c, user)
}
```

### 5.6 路由注册

```go
// internal/handler/router.go
func NewRouter(userHandler *UserHandler, orderHandler *OrderHandler) *gin.Engine {
    r := gin.New()

    // 全局中间件
    r.Use(middleware.Recovery())
    r.Use(middleware.Trace())
    r.Use(middleware.Logger())
    r.Use(middleware.Cors())

    // 公开路由
    public := r.Group("/api/v1")
    {
        public.POST("/login", userHandler.Login)
        public.POST("/register", userHandler.Create)
    }

    // 需要鉴权的路由
    auth := r.Group("/api/v1", middleware.Auth())
    {
        auth.GET("/users/:id", userHandler.GetUser)
        auth.GET("/users", userHandler.List)
        auth.PUT("/users/:id", userHandler.Update)
        auth.DELETE("/users/:id", userHandler.Delete)
    }

    return r
}
```

---

## 六、配置管理

```yaml
# configs/config.dev.yaml
server:
  port: 8080
  mode: debug

database:
  dsn: "user:pass@tcp(127.0.0.1:3306)/dbname?charset=utf8mb4&parseTime=True"
  max_open_conns: 100
  max_idle_conns: 10
  conn_max_lifetime: 3600

redis:
  addr: "127.0.0.1:6379"
  password: ""
  db: 0

jwt:
  secret: "your-secret-key"
  expire: 7200
```

```go
// internal/config/config.go
type Config struct {
    Server   ServerConfig   `mapstructure:"server"`
    Database DatabaseConfig `mapstructure:"database"`
    Redis    RedisConfig    `mapstructure:"redis"`
    JWT      JWTConfig      `mapstructure:"jwt"`
}

// APP_ENV 支持：dev（默认）、prod
func NewConfig() (*Config, error) {
    env := os.Getenv("APP_ENV")
    if env == "" {
        env = "dev"
    }
    viper.SetConfigFile(fmt.Sprintf("./configs/config.%s.yaml", env))

    if err := viper.ReadInConfig(); err != nil {
        return nil, fmt.Errorf("加载配置文件失败 [APP_ENV=%s]: %w", env, err)
    }
    var cfg Config
    return &cfg, viper.Unmarshal(&cfg)
}
```

---

## 七、统一响应

```go
// internal/response/response.go
type Response struct {
    Code    int         `json:"code"`
    Message string      `json:"message"`
    Data    interface{} `json:"data"`
}

func Success(c *gin.Context, data interface{}) {
    c.JSON(http.StatusOK, Response{
        Code:    0,
        Message: "success",
        Data:    data,
    })
}

func Fail(c *gin.Context, httpCode int, msg string) {
    c.JSON(httpCode, Response{
        Code:    httpCode,
        Message: msg,
        Data:    nil,
    })
}
```

---

## 八、错误处理

- 错误必须逐层向上传递，不得静默丢弃
- 使用 `fmt.Errorf("描述: %w", err)` 包装错误，保留调用链
- Handler 层统一处理错误，转换为 HTTP 响应
- 不对外暴露数据库内部错误信息

```go
// ✅ 正确：包装错误
func (s *userService) GetByID(ctx context.Context, id uint) (*dto.UserResponse, error) {
    user, err := s.userRepo.FindByID(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("查询用户失败: %w", err)
    }
    return toUserResponse(user), nil
}

// ❌ 错误：直接返回底层错误
return nil, err
```

---

## 九、日志规范

```go
// 推荐：结构化日志，携带上下文
logger.Info("用户创建成功",
    zap.String("trace_id", traceID),
    zap.String("username", req.Username),
)

logger.Error("数据库查询失败",
    zap.String("trace_id", traceID),
    zap.Uint("user_id", id),
    zap.Error(err),
)
```

| 级别 | 使用场景 |
|------|---------|
| Debug | 开发调试，生产关闭 |
| Info | 关键业务节点 |
| Warn | 可处理的异常情况 |
| Error | 需要关注的业务错误 |
| Fatal | 致命错误，进程退出 |

---

## 十、中间件规范

```go
// 注册顺序
r.Use(middleware.Recovery())  // 1. 捕获 panic
r.Use(middleware.Trace())     // 2. 注入 TraceID
r.Use(middleware.Logger())    // 3. 请求日志
r.Use(middleware.Cors())      // 4. 跨域处理
```

| 中间件 | 说明 |
|--------|------|
| Recovery | 捕获 panic，防止服务崩溃 |
| Trace | 每个请求注入唯一 TraceID |
| Logger | 记录请求路径、耗时、状态码 |
| Cors | 处理跨域请求头 |
| Auth | 验证 JWT Token |

---

## 十一、数据库规范

- 所有操作必须传入 `Context`
- 禁止在循环中执行查询（N+1 问题）
- 批量操作超过 100 条需分批处理
- 软删除优先，使用 GORM 的 `DeletedAt` 字段

```go
// ✅ 批量查询
db.WithContext(ctx).Where("id IN ?", ids).Find(&users)

// ❌ 循环查询
for _, id := range ids {
    db.Find(&user, id)
}
```

---

## 十二、对象创建与依赖管理

### 12.1 构造函数规范

每个结构体必须通过 `NewXxx` 构造函数创建，**禁止在外部直接初始化结构体字段**：

```go
// ✅ 通过构造函数创建
repo := repository.NewUserRepository(db)
svc  := service.NewUserService(repo)
h    := handler.NewUserHandler(svc)

// ❌ 禁止直接初始化
svc := &service.userService{userRepo: repo}
```

构造函数统一返回**接口类型**（Repository / Service），Handler 返回具体指针：

```go
func NewUserRepository(db *gorm.DB) UserRepository { ... }  // 返回接口
func NewUserService(repo UserRepository) UserService { ... } // 返回接口
func NewUserHandler(svc UserService) *UserHandler { ... }    // 返回指针
```

### 12.2 对象生命周期

所有对象均为**单例**，在应用启动时创建一次，贯穿整个进程生命周期：

| 对象 | 生命周期 | 说明 |
|------|---------|------|
| `*gorm.DB` | 进程级单例 | 内部维护连接池，全局共享 |
| `*redis.Client` | 进程级单例 | 同上 |
| `Repository` | 进程级单例 | 无状态，持有 DB 引用 |
| `Service` | 进程级单例 | 无状态，持有 Repository 引用 |
| `Handler` | 进程级单例 | 无状态，持有 Service 引用 |

> 单例安全的前提：各层结构体**不持有请求级状态**，请求数据只通过函数参数（`ctx`、`req`）传递。

### 12.3 Wire 依赖注入

使用 Wire 在编译期自动生成依赖串联代码，避免手动维护 `main.go` 中冗长的初始化链。

**provider 定义**（`internal/wire/wire.go`）：

```go
//go:build wireinject

package wire

import (
    "github.com/google/wire"
    "myproject/internal/config"
    "myproject/internal/handler"
    "myproject/internal/repository"
    "myproject/internal/service"
)

// ProviderSet 按层分组，方便复用
var RepositorySet = wire.NewSet(repository.NewUserRepository, repository.NewOrderRepository)
var ServiceSet    = wire.NewSet(service.NewUserService, service.NewOrderService)
var HandlerSet    = wire.NewSet(handler.NewUserHandler, handler.NewOrderHandler, handler.NewRouter)

func InitApp(cfg *config.Config) (*handler.Router, error) {
    wire.Build(
        database.NewDB,     // *gorm.DB
        cache.NewRedis,     // *redis.Client
        RepositorySet,
        ServiceSet,
        HandlerSet,
    )
    return nil, nil
}
```

运行 `make wire` 后，Wire 自动生成 `wire_gen.go`，其中包含完整的初始化链。

### 12.4 main.go 启动流程

`cmd/server/main.go` 保持极简，只负责启动，全部初始化逻辑收敛到 `internal/app/app.go`：

```go
// cmd/server/main.go
func main() {
    if err := app.Run(); err != nil {
        log.Fatal(err)
    }
}
```

```go
// internal/app/app.go
func Run() error {
    // 1. 加载配置
    cfg, err := config.NewConfig()
    if err != nil {
        return err
    }

    // 2. 初始化日志
    logger.Init(cfg.Server.Mode)

    // 3. Wire 注入，构建所有对象
    router, err := wire.InitApp(cfg)
    if err != nil {
        return err
    }

    // 4. 启动 HTTP 服务
    srv := &http.Server{
        Addr:    fmt.Sprintf(":%d", cfg.Server.Port),
        Handler: router,
    }
    return srv.ListenAndServe()
}
```

### 12.5 禁止事项

- ❌ 禁止使用全局变量持有 Service / Repository 实例
- ❌ 禁止在 Handler / Service 内部通过 `new()` 或字面量创建依赖对象
- ❌ 禁止跨层持有引用（如 Handler 直接持有 Repository）
- ❌ 禁止在结构体字段中存储请求级数据（用户 ID、TraceID 等通过 `ctx` 传递）

---

## 十三、单元测试

- Service 层必须编写单元测试
- 使用 Mock 隔离 Repository 依赖
- 测试覆盖率不低于 60%

```go
func TestUserService_Create(t *testing.T) {
    mockRepo := new(MockUserRepository)
    mockRepo.On("FindByUsername", mock.Anything, "testuser").Return(nil, nil)
    mockRepo.On("Create", mock.Anything, mock.AnythingOfType("*model.User")).Return(nil)

    svc := NewUserService(mockRepo)
    err := svc.Create(context.Background(), &dto.CreateUserRequest{
        Username: "testuser",
        Password: "password123",
        Email:    "test@example.com",
    })

    assert.NoError(t, err)
    mockRepo.AssertExpectations(t)
}
```

---

## 十四、Makefile 参考

```makefile
.PHONY: run build wire swag test lint migrate

run:
	go run ./cmd/server/

build:
	go build -o bin/server ./cmd/server/

wire:
	wire gen ./internal/wire/

swag:
	swag init -g cmd/server/main.go -o docs/

test:
	go test ./... -coverprofile=coverage.out

lint:
	golangci-lint run ./...

migrate:
	go run ./cmd/migrate/
```

---

*三层架构简单直观，适合快速开发，当业务复杂度上升时应适时迁移至 DDD 分层。*
