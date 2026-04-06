# Go Web 项目规范文档 —— DDD 分层架构（复杂业务）

> 适用场景：业务规则复杂、多领域交织的项目
> 版本：v1.0 | 更新时间：2026-04-06

---

## 目录

1. [适用场景](#一适用场景)
2. [技术栈](#二技术栈)
3. [项目结构](#三项目结构)
4. [四层职责与依赖规则](#四四层职责与依赖规则)
5. [各层规范与示例](#五各层规范与示例)
6. [领域对象说明](#六领域对象说明)
7. [配置管理](#七配置管理)
8. [统一响应](#八统一响应)
9. [错误处理](#九错误处理)
10. [日志规范](#十日志规范)
11. [中间件规范](#十一中间件规范)
12. [数据库规范](#十二数据库规范)
13. [单元测试](#十三单元测试)
14. [Makefile 参考](#十四makefile-参考)

---

## 一、适用场景

满足以下条件的项目推荐使用 DDD 分层架构：

- 业务规则复杂，存在大量业务判断和状态流转
- 多个业务领域交织，需要清晰的边界划分
- 团队规模较大（5 人以上），需要明确分工
- 项目长期维护，对可扩展性要求高
- 需要对核心业务逻辑进行充分单元测试

> ⚠️ 小型或简单 CRUD 项目不建议使用，会增加不必要的复杂度。

---

## 二、技术栈

| 层级 | 库 | 说明 |
|------|----|------|
| Web 框架 | Gin v1.9+ | 高性能 HTTP 框架 |
| ORM | GORM v2.0+ | 仅在基础设施层使用 |
| 缓存 | go-redis v9+ | 仅在基础设施层使用 |
| 配置 | Viper v1.18+ | 多环境配置管理 |
| 日志 | Zap v1.27+ | 高性能结构化日志 |
| 参数校验 | validator v10+ | 接口层参数校验 |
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
│   │   └── main.go                  # HTTP 服务入口
│   ├── worker/
│   │   └── main.go                  # 异步任务入口
│   └── migrate/
│       └── main.go                  # 数据库迁移入口
│
├── config/
│   ├── config.go
│   ├── config.yaml
│   ├── config.dev.yaml
│   └── config.prod.yaml
│
├── internal/
│   │
│   ├── domain/                      # 【领域层】核心业务，不依赖任何外部框架
│   │   ├── user/                    # 用户领域
│   │   │   ├── entity.go            # 实体：用户核心对象
│   │   │   ├── repository.go        # 仓储接口（只定义，不实现）
│   │   │   └── service.go           # 领域服务：跨实体的业务逻辑
│   │   └── order/                   # 订单领域
│   │       ├── entity.go
│   │       ├── value_object.go      # 值对象：如金额、地址
│   │       ├── repository.go
│   │       └── service.go
│   │
│   ├── application/                 # 【应用层】编排业务流程，控制事务
│   │   ├── user/
│   │   │   ├── service.go           # 应用服务
│   │   │   └── command.go           # 命令对象（入参）
│   │   └── order/
│   │       ├── service.go
│   │       └── command.go
│   │
│   ├── infrastructure/              # 【基础设施层】实现领域层接口
│   │   ├── persistence/             # 数据库实现
│   │   │   ├── user_repo.go         # 实现 domain/user/repository.go 接口
│   │   │   ├── order_repo.go
│   │   │   └── po/                  # 数据库持久化对象（PO）
│   │   │       ├── user.go
│   │   │       └── order.go
│   │   ├── cache/                   # 缓存实现
│   │   │   └── user_cache.go
│   │   └── mq/                      # 消息队列实现
│   │       └── order_event.go
│   │
│   ├── interfaces/                  # 【接口层】对外暴露，处理 HTTP 请求
│   │   ├── handler/
│   │   │   ├── router.go
│   │   │   ├── user.go
│   │   │   └── order.go
│   │   ├── dto/                     # HTTP 请求 / 响应结构体
│   │   │   ├── user.go
│   │   │   └── order.go
│   │   └── middleware/
│   │       ├── auth.go
│   │       ├── logger.go
│   │       └── cors.go
│   │
│   └── wire/                        # 依赖注入
│       ├── wire.go
│       └── wire_gen.go
│
├── pkg/                             # 通用工具（与业务无关，可跨项目复用）
│   ├── response/
│   ├── encrypt/
│   └── pagination/
│
├── docs/
├── Makefile
├── go.mod
├── go.sum
└── README.md
```

---

## 四、四层职责与依赖规则

### 层级职责

```
┌──────────────────────────────────────────────┐
│               interfaces 接口层               │
│  • 接收 HTTP 请求，参数校验                    │
│  • DTO ↔ Command 转换                         │
│  • 调用 application 层，返回响应               │
└───────────────────────┬──────────────────────┘
                        │ 调用
                        ▼
┌──────────────────────────────────────────────┐
│              application 应用层               │
│  • 编排领域服务完成业务流程                    │
│  • 控制事务边界                               │
│  • 不包含业务规则                             │
└───────────────────────┬──────────────────────┘
                        │ 调用
                        ▼
┌──────────────────────────────────────────────┐
│               domain 领域层                   │
│  • 实体、值对象、领域服务                      │
│  • 核心业务规则                               │
│  • 不依赖任何外部框架和数据库                  │
│  • 只定义 Repository 接口，不实现             │
└──────────────────────────────────────────────┘
                        ▲ 实现接口
                        │
┌──────────────────────────────────────────────┐
│            infrastructure 基础设施层           │
│  • 实现 domain 层定义的 Repository 接口        │
│  • 数据库、缓存、消息队列的具体实现             │
│  • GORM、go-redis 只在此层使用                │
└──────────────────────────────────────────────┘
```

### 依赖方向（核心原则）

```
interfaces → application → domain ← infrastructure
```

- **domain 层**不依赖任何其他层，是整个系统的核心
- **infrastructure 层**依赖 domain 层（实现其接口），但不被 domain 依赖
- **禁止**跨层调用，如 interfaces 直接调用 domain 或 infrastructure

---

## 五、各层规范与示例

### 5.1 domain 领域层

领域层只允许引入 Go 标准库，禁止引入任何第三方框架。

**实体（Entity）**

```go
// internal/domain/order/entity.go
// ✅ 只引用标准库
import (
    "errors"
    "time"
)

type Order struct {
    ID        uint
    UserID    uint
    Status    OrderStatus
    Items     []OrderItem
    Amount    Money           // 值对象
    CreatedAt time.Time
    UpdatedAt time.Time
}

type OrderStatus string

const (
    OrderStatusPending   OrderStatus = "pending"
    OrderStatusPaid      OrderStatus = "paid"
    OrderStatusCancelled OrderStatus = "cancelled"
)

// ✅ 业务规则封装在实体方法中
func (o *Order) Cancel() error {
    if o.Status != OrderStatusPending {
        return errors.New("只有待支付订单可以取消")
    }
    if time.Since(o.CreatedAt) > 30*time.Minute {
        return errors.New("超过30分钟不可取消")
    }
    o.Status = OrderStatusCancelled
    o.UpdatedAt = time.Now()
    return nil
}

func (o *Order) Pay() error {
    if o.Status != OrderStatusPending {
        return errors.New("订单状态异常，无法支付")
    }
    o.Status = OrderStatusPaid
    o.UpdatedAt = time.Now()
    return nil
}
```

**值对象（Value Object）**

```go
// internal/domain/order/value_object.go
// 值对象：不可变，通过值判断相等
type Money struct {
    Amount   int64  // 单位：分，避免浮点精度问题
    Currency string // CNY / USD
}

func NewMoney(amount int64, currency string) (Money, error) {
    if amount < 0 {
        return Money{}, errors.New("金额不能为负数")
    }
    return Money{Amount: amount, Currency: currency}, nil
}

func (m Money) Add(other Money) (Money, error) {
    if m.Currency != other.Currency {
        return Money{}, errors.New("币种不一致")
    }
    return Money{Amount: m.Amount + other.Amount, Currency: m.Currency}, nil
}
```

**仓储接口（Repository Interface）**

```go
// internal/domain/order/repository.go
// ✅ 只定义接口，不实现，不引入任何数据库相关包
type OrderRepository interface {
    FindByID(ctx context.Context, id uint) (*Order, error)
    FindByUserID(ctx context.Context, userID uint) ([]*Order, error)
    Save(ctx context.Context, order *Order) error
    Update(ctx context.Context, order *Order) error
}
```

**领域服务（Domain Service）**

领域服务处理跨实体、无法归属于单一实体的业务逻辑。

```go
// internal/domain/order/service.go
type OrderDomainService struct {
    orderRepo OrderRepository
    userRepo  user.UserRepository
}

// 创建订单（需要跨用户和订单两个实体）
func (s *OrderDomainService) CreateOrder(ctx context.Context, u *user.User, items []OrderItem) (*Order, error) {
    if !u.IsActive() {
        return nil, errors.New("用户已被禁用，无法下单")
    }
    if len(items) == 0 {
        return nil, errors.New("订单商品不能为空")
    }

    amount := calculateAmount(items)
    order := &Order{
        UserID:    u.ID,
        Status:    OrderStatusPending,
        Items:     items,
        Amount:    amount,
        CreatedAt: time.Now(),
    }
    return order, nil
}
```

### 5.2 application 应用层

应用层只负责流程编排，不包含业务判断。

```go
// internal/application/order/service.go
type OrderAppService struct {
    orderRepo          domain.OrderRepository
    userRepo           userDomain.UserRepository
    orderDomainService *domain.OrderDomainService
    db                 *gorm.DB   // 仅用于事务控制
}

// Command 对象（应用层入参）
type CreateOrderCommand struct {
    UserID uint
    Items  []OrderItemCommand
}

func (s *OrderAppService) CreateOrder(ctx context.Context, cmd *CreateOrderCommand) (uint, error) {
    // 1. 查询用户
    u, err := s.userRepo.FindByID(ctx, cmd.UserID)
    if err != nil {
        return 0, fmt.Errorf("查询用户失败: %w", err)
    }

    // 2. 调用领域服务创建订单
    items := toOrderItems(cmd.Items)
    order, err := s.orderDomainService.CreateOrder(ctx, u, items)
    if err != nil {
        return 0, err
    }

    // 3. 持久化（应用层控制事务）
    err = s.db.WithContext(ctx).Transaction(func(tx *gorm.DB) error {
        return s.orderRepo.Save(ctx, order)
    })
    if err != nil {
        return 0, fmt.Errorf("保存订单失败: %w", err)
    }

    return order.ID, nil
}
```

### 5.3 infrastructure 基础设施层

基础设施层实现领域层定义的接口，GORM 只在此层出现。

```go
// infrastructure/persistence/po/order.go
// PO：数据库持久化对象，与领域实体分离
type OrderPO struct {
    gorm.Model
    UserID   uint    `gorm:"index;not null"`
    Status   string  `gorm:"size:20;not null"`
    Amount   int64   `gorm:"not null"`
    Currency string  `gorm:"size:10;not null"`
}

func (OrderPO) TableName() string { return "orders" }

// internal/infrastructure/persistence/order_repo.go
type orderRepository struct {
    db *gorm.DB
}

func NewOrderRepository(db *gorm.DB) domain.OrderRepository {
    return &orderRepository{db: db}
}

func (r *orderRepository) FindByID(ctx context.Context, id uint) (*domain.Order, error) {
    var po po.OrderPO
    err := r.db.WithContext(ctx).First(&po, id).Error
    if errors.Is(err, gorm.ErrRecordNotFound) {
        return nil, nil
    }
    if err != nil {
        return nil, err
    }
    // ✅ PO → 领域实体转换
    return toDomainOrder(&po), nil
}

func (r *orderRepository) Save(ctx context.Context, order *domain.Order) error {
    // ✅ 领域实体 → PO 转换
    po := toOrderPO(order)
    return r.db.WithContext(ctx).Create(&po).Error
}

// 转换函数
func toDomainOrder(po *po.OrderPO) *domain.Order {
    return &domain.Order{
        ID:        po.ID,
        UserID:    po.UserID,
        Status:    domain.OrderStatus(po.Status),
        Amount:    domain.Money{Amount: po.Amount, Currency: po.Currency},
        CreatedAt: po.CreatedAt,
    }
}
```

### 5.4 interfaces 接口层

接口层负责 HTTP 处理，DTO 与 Command 转换。

```go
// internal/interfaces/handler/order.go
type OrderHandler struct {
    orderAppService *application.OrderAppService
}

// @Summary 创建订单
// @Tags    订单管理
// @Accept  json
// @Produce json
// @Param   body body dto.CreateOrderRequest true "请求参数"
// @Success 200  {object} response.Response
// @Router  /api/v1/orders [post]
func (h *OrderHandler) CreateOrder(c *gin.Context) {
    var req dto.CreateOrderRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        response.Fail(c, http.StatusBadRequest, err.Error())
        return
    }

    // DTO → Command 转换
    cmd := &application.CreateOrderCommand{
        UserID: req.UserID,
        Items:  toOrderItemCommands(req.Items),
    }

    orderID, err := h.orderAppService.CreateOrder(c.Request.Context(), cmd)
    if err != nil {
        response.Fail(c, http.StatusInternalServerError, err.Error())
        return
    }
    response.Success(c, gin.H{"order_id": orderID})
}
```

---

## 六、领域对象说明

| 对象 | 说明 | 特点 |
|------|------|------|
| 实体（Entity） | 有唯一标识的核心对象，如 User、Order | 通过 ID 判断相等 |
| 值对象（Value Object） | 描述属性的对象，如 Money、Address | 不可变，通过值判断相等 |
| 领域服务（Domain Service） | 跨实体的业务逻辑 | 无状态 |
| 仓储接口（Repository） | 定义数据访问契约 | 只有接口，无实现 |
| 聚合根（Aggregate Root） | 一组实体的入口，如 Order 包含 OrderItem | 外部只能通过聚合根访问内部实体 |

---

## 七、配置管理

```yaml
# config/config.yaml
server:
  port: 8080
  mode: debug

database:
  dsn: "user:pass@tcp(127.0.0.1:3306)/dbname?charset=utf8mb4&parseTime=True"
  max_open_conns: 100
  max_idle_conns: 10

redis:
  addr: "127.0.0.1:6379"
  password: ""
  db: 0

jwt:
  secret: "your-secret-key"
  expire: 7200
```

---

## 八、统一响应

```go
// pkg/response/response.go
type Response struct {
    Code    int         `json:"code"`
    Message string      `json:"message"`
    Data    interface{} `json:"data"`
}

func Success(c *gin.Context, data interface{}) {
    c.JSON(http.StatusOK, Response{Code: 0, Message: "success", Data: data})
}

func Fail(c *gin.Context, httpCode int, msg string) {
    c.JSON(httpCode, Response{Code: httpCode, Message: msg, Data: nil})
}
```

---

## 九、错误处理

- 领域层返回业务语义明确的错误
- 应用层包装错误，补充上下文
- 接口层统一转换为 HTTP 响应，不对外暴露内部错误

```go
// 领域层：业务语义错误
return errors.New("超过30分钟不可取消")

// 应用层：补充上下文
return fmt.Errorf("取消订单失败: %w", err)

// 接口层：转换为响应
response.Fail(c, http.StatusBadRequest, err.Error())
```

---

## 十、日志规范

```go
// 结构化日志，携带 TraceID
logger.Info("订单创建成功",
    zap.String("trace_id", traceID),
    zap.Uint("user_id", userID),
    zap.Uint("order_id", orderID),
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

## 十一、中间件规范

```go
// 全局中间件注册顺序
r.Use(middleware.Recovery())  // 1. 捕获 panic
r.Use(middleware.Trace())     // 2. 注入 TraceID
r.Use(middleware.Logger())    // 3. 请求日志
r.Use(middleware.Cors())      // 4. 跨域处理
```

---

## 十二、数据库规范

- GORM 及数据库相关代码只允许出现在 `infrastructure/persistence` 层
- PO（持久化对象）与领域实体严格分离，通过转换函数互相转换
- 事务控制在应用层，不在领域层或基础设施层

```go
// ✅ 应用层控制事务
s.db.WithContext(ctx).Transaction(func(tx *gorm.DB) error {
    if err := s.orderRepo.Save(ctx, order); err != nil {
        return err
    }
    return s.inventoryRepo.Deduct(ctx, order.Items)
})
```

---

## 十三、单元测试

DDD 分层最大的优势之一是领域层可以完全脱离数据库进行测试。

```go
// 领域层测试：无需任何 Mock，直接测试业务规则
func TestOrder_Cancel(t *testing.T) {
    order := &Order{
        ID:        1,
        Status:    OrderStatusPending,
        CreatedAt: time.Now(),
    }

    err := order.Cancel()
    assert.NoError(t, err)
    assert.Equal(t, OrderStatusCancelled, order.Status)
}

func TestOrder_Cancel_Timeout(t *testing.T) {
    order := &Order{
        ID:        1,
        Status:    OrderStatusPending,
        CreatedAt: time.Now().Add(-31 * time.Minute), // 超时
    }

    err := order.Cancel()
    assert.Error(t, err)
    assert.Equal(t, OrderStatusPending, order.Status) // 状态未变
}

// 应用层测试：Mock Repository
func TestOrderAppService_CreateOrder(t *testing.T) {
    mockOrderRepo := new(MockOrderRepository)
    mockUserRepo := new(MockUserRepository)

    mockUserRepo.On("FindByID", mock.Anything, uint(1)).Return(&user.User{
        ID: 1, Status: user.StatusActive,
    }, nil)
    mockOrderRepo.On("Save", mock.Anything, mock.AnythingOfType("*domain.Order")).Return(nil)

    svc := NewOrderAppService(mockOrderRepo, mockUserRepo, ...)
    orderID, err := svc.CreateOrder(context.Background(), &CreateOrderCommand{
        UserID: 1,
        Items:  []OrderItemCommand{{ProductID: 1, Quantity: 2}},
    })

    assert.NoError(t, err)
    assert.Greater(t, orderID, uint(0))
}
```

**测试覆盖率要求：**

| 层级 | 覆盖率要求 |
|------|----------|
| domain 领域层 | ≥ 80% |
| application 应用层 | ≥ 60% |
| infrastructure 基础设施层 | ≥ 40% |
| interfaces 接口层 | ≥ 40% |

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

*DDD 分层通过清晰的边界隔离业务逻辑，使核心领域代码稳定可测，适合长期演进的复杂业务系统。*
