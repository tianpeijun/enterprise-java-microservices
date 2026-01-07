# Microservice Architecture Design

企业级 Java 微服务架构设计规范

---

## 1. 架构设计原则

### 1.1 核心原则

```markdown
## 微服务设计原则

### 单一职责 (Single Responsibility)
- 每个服务只负责一个业务能力
- 服务边界清晰，职责明确
- 避免"上帝服务"反模式

### 自治性 (Autonomy)
- 服务可独立开发、部署、扩展
- 拥有独立的数据存储
- 最小化服务间依赖

### 弹性设计 (Resilience)
- 设计时考虑故障场景
- 实现优雅降级
- 避免级联故障

### 可观测性 (Observability)
- 统一的日志格式
- 分布式追踪
- 指标收集与告警

### 安全优先 (Security First)
- 零信任架构
- 服务间认证授权
- 数据加密传输与存储
```

### 1.2 设计模式选择矩阵

| 场景 | 推荐模式 | Spring Boot 实现 |
|------|----------|------------------|
| 服务入口 | API Gateway | Spring Cloud Gateway |
| 服务发现 | Service Discovery | Eureka / Consul / K8s DNS |
| 配置管理 | Externalized Config | Spring Cloud Config |
| 负载均衡 | Client-side LB | Spring Cloud LoadBalancer |
| 熔断降级 | Circuit Breaker | Resilience4j |
| 分布式事务 | Saga Pattern | Axon / Eventuate |
| 事件驱动 | Event Sourcing | Kafka / RabbitMQ |
| 数据查询 | CQRS | 读写分离架构 |

---

## 2. 服务架构模板

### 2.1 标准微服务结构

```
service-name/
├── src/
│   ├── main/
│   │   ├── java/com/company/service/
│   │   │   ├── api/                    # API 层
│   │   │   │   ├── controller/         # REST 控制器
│   │   │   │   ├── dto/                # 数据传输对象
│   │   │   │   └── mapper/             # DTO 映射器
│   │   │   ├── application/            # 应用层
│   │   │   │   ├── service/            # 应用服务
│   │   │   │   ├── command/            # 命令处理
│   │   │   │   └── query/              # 查询处理
│   │   │   ├── domain/                 # 领域层
│   │   │   │   ├── model/              # 领域模型
│   │   │   │   ├── repository/         # 仓储接口
│   │   │   │   ├── service/            # 领域服务
│   │   │   │   └── event/              # 领域事件
│   │   │   ├── infrastructure/         # 基础设施层
│   │   │   │   ├── persistence/        # 持久化实现
│   │   │   │   ├── messaging/          # 消息队列
│   │   │   │   ├── external/           # 外部服务客户端
│   │   │   │   └── config/             # 配置类
│   │   │   └── ServiceApplication.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       └── db/migration/           # Flyway 迁移脚本
│   └── test/
│       ├── java/
│       │   ├── unit/                   # 单元测试
│       │   ├── integration/            # 集成测试
│       │   └── contract/               # 契约测试
│       └── resources/
├── Dockerfile
├── docker-compose.yml
├── pom.xml / build.gradle
└── README.md
```

### 2.2 分层架构规范

```java
// API 层 - Controller
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Tag(name = "Order Management")
public class OrderController {
    
    private final OrderApplicationService orderService;
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @Operation(summary = "Create a new order")
    public OrderDTO createOrder(@Valid @RequestBody CreateOrderRequest request) {
        return orderService.createOrder(request);
    }
}

// 应用层 - Application Service
@Service
@Transactional
@RequiredArgsConstructor
@Slf4j
public class OrderApplicationService {
    
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;
    
    public OrderDTO createOrder(CreateOrderRequest request) {
        Order order = Order.create(request.getCustomerId(), request.getItems());
        order = orderRepository.save(order);
        eventPublisher.publish(new OrderCreatedEvent(order.getId()));
        return OrderMapper.toDTO(order);
    }
}

// 领域层 - Domain Model
@Entity
@Table(name = "orders")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Order extends BaseEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private Long customerId;
    
    @Enumerated(EnumType.STRING)
    private OrderStatus status;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
    private List<OrderItem> items = new ArrayList<>();
    
    public static Order create(Long customerId, List<OrderItemRequest> items) {
        Order order = new Order();
        order.customerId = customerId;
        order.status = OrderStatus.PENDING;
        items.forEach(item -> order.addItem(item));
        return order;
    }
    
    public void addItem(OrderItemRequest item) {
        this.items.add(new OrderItem(this, item));
    }
}

// 基础设施层 - Repository Implementation
@Repository
public interface JpaOrderRepository extends JpaRepository<Order, Long>, OrderRepository {
    
    @Query("SELECT o FROM Order o WHERE o.customerId = :customerId AND o.status = :status")
    List<Order> findByCustomerIdAndStatus(
        @Param("customerId") Long customerId, 
        @Param("status") OrderStatus status
    );
}
```

---

## 3. 服务通信设计

### 3.1 同步通信 (REST/gRPC)

```yaml
# REST API 设计规范
api_design:
  versioning: URI versioning (/api/v1/...)
  naming: 
    - 使用名词复数 (/orders, /users)
    - 使用连字符分隔 (/order-items)
  http_methods:
    GET: 查询资源
    POST: 创建资源
    PUT: 完整更新
    PATCH: 部分更新
    DELETE: 删除资源
  response_codes:
    200: 成功
    201: 创建成功
    204: 无内容
    400: 请求错误
    401: 未认证
    403: 未授权
    404: 资源不存在
    409: 冲突
    500: 服务器错误
```

```java
// WebClient 配置 (推荐替代 RestTemplate)
@Configuration
public class WebClientConfig {
    
    @Bean
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder()
            .filter(ExchangeFilterFunctions.basicAuthentication())
            .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE);
    }
    
    @Bean
    @LoadBalanced
    public WebClient.Builder loadBalancedWebClientBuilder() {
        return WebClient.builder();
    }
}

// 服务间调用 with Circuit Breaker
@Component
@RequiredArgsConstructor
public class PaymentServiceClient {
    
    private final WebClient.Builder webClientBuilder;
    
    @CircuitBreaker(name = "payment-service", fallbackMethod = "fallbackPayment")
    @Retry(name = "payment-service")
    @TimeLimiter(name = "payment-service")
    public Mono<PaymentResponse> processPayment(PaymentRequest request) {
        return webClientBuilder.build()
            .post()
            .uri("lb://payment-service/api/v1/payments")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(PaymentResponse.class);
    }
    
    public Mono<PaymentResponse> fallbackPayment(PaymentRequest request, Throwable ex) {
        log.warn("Payment service unavailable, using fallback", ex);
        return Mono.just(PaymentResponse.pending(request.getOrderId()));
    }
}
```

### 3.2 异步通信 (Event-Driven)

```java
// Kafka 事件发布
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderEventPublisher {
    
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    @Async
    public void publish(OrderEvent event) {
        String key = event.getOrderId().toString();
        
        kafkaTemplate.send("order-events", key, event)
            .addCallback(
                result -> log.info("Event sent: {}", event.getEventId()),
                error -> log.error("Failed to send event", error)
            );
    }
}

// Kafka 事件消费
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderEventConsumer {
    
    private final InventoryService inventoryService;
    
    @KafkaListener(
        topics = "order-events",
        groupId = "inventory-service",
        containerFactory = "kafkaListenerContainerFactory"
    )
    @Transactional
    public void handleOrderEvent(OrderEvent event) {
        log.info("Received order event: {}", event.getEventId());
        
        switch (event.getEventType()) {
            case ORDER_CREATED -> inventoryService.reserveStock(event.getPayload());
            case ORDER_CANCELLED -> inventoryService.releaseStock(event.getPayload());
            default -> log.warn("Unknown event type: {}", event.getEventType());
        }
    }
}
```

---

## 4. 弹性设计模式

### 4.1 Circuit Breaker 配置

```yaml
# application.yml
resilience4j:
  circuitbreaker:
    instances:
      payment-service:
        registerHealthIndicator: true
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
        waitDurationInOpenState: 5s
        failureRateThreshold: 50
        eventConsumerBufferSize: 10
        recordExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
        ignoreExceptions:
          - com.example.BusinessException
  
  retry:
    instances:
      payment-service:
        maxAttempts: 3
        waitDuration: 500ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.io.IOException
  
  timelimiter:
    instances:
      payment-service:
        timeoutDuration: 3s
        cancelRunningFuture: true
  
  bulkhead:
    instances:
      payment-service:
        maxConcurrentCalls: 25
        maxWaitDuration: 0
```

### 4.2 Saga Pattern 实现

```java
// Saga Orchestrator
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderSagaOrchestrator {
    
    private final OrderService orderService;
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    private final NotificationService notificationService;
    
    @Transactional
    public OrderResult processOrder(CreateOrderCommand command) {
        Order order = null;
        Payment payment = null;
        
        try {
            // Step 1: Create Order
            order = orderService.createOrder(command);
            
            // Step 2: Reserve Inventory
            inventoryService.reserveStock(order.getId(), order.getItems());
            
            // Step 3: Process Payment
            payment = paymentService.processPayment(order.getId(), command.getPaymentInfo());
            
            // Step 4: Confirm Order
            orderService.confirmOrder(order.getId());
            
            // Step 5: Send Notification
            notificationService.sendOrderConfirmation(order);
            
            return OrderResult.success(order);
            
        } catch (InventoryException e) {
            // Compensate: Cancel Order
            if (order != null) {
                orderService.cancelOrder(order.getId(), "Inventory unavailable");
            }
            throw e;
            
        } catch (PaymentException e) {
            // Compensate: Release Inventory, Cancel Order
            if (order != null) {
                inventoryService.releaseStock(order.getId());
                orderService.cancelOrder(order.getId(), "Payment failed");
            }
            throw e;
        }
    }
}
```

---

## 5. AI 辅助架构设计规则

### 5.1 Cursor/Kiro Rules 配置

```markdown
# Microservice Architecture Design Rules

## Context
You are designing enterprise Java microservices architecture.

## Architecture Principles
- Follow Clean Architecture / Hexagonal Architecture
- Apply Domain-Driven Design (DDD) principles
- Design for failure (Circuit Breaker, Retry, Timeout)
- Implement event-driven communication where appropriate
- Use CQRS for complex query requirements

## Spring Boot Best Practices
- Use constructor injection (not field injection)
- Implement proper exception handling with @ControllerAdvice
- Use DTOs for API layer, never expose domain entities
- Apply validation at API boundary
- Use Spring Profiles for environment configuration

## Code Generation Guidelines
When generating microservice code:
1. Follow the standard project structure
2. Include proper logging with correlation IDs
3. Add OpenAPI documentation annotations
4. Implement health checks and metrics
5. Include unit and integration tests

## Patterns to Apply
- Repository Pattern for data access
- Factory Pattern for complex object creation
- Strategy Pattern for interchangeable algorithms
- Observer Pattern for event handling
- Builder Pattern for complex object construction

## Anti-Patterns to Avoid
- Distributed Monolith
- Shared Database between services
- Synchronous communication chains
- Hardcoded configuration
- Missing circuit breakers
```

### 5.2 架构决策记录 (ADR) 模板

```markdown
# ADR-[编号]: [决策标题]

## 状态
[Proposed | Accepted | Deprecated | Superseded]

## 上下文
[描述导致此决策的背景和问题]

## 决策
[描述做出的决策]

## 后果
### 正面影响
- [影响1]
- [影响2]

### 负面影响
- [影响1]
- [影响2]

### 风险
- [风险1]
- [风险2]

## 替代方案
### 方案A: [名称]
- 优点: ...
- 缺点: ...

### 方案B: [名称]
- 优点: ...
- 缺点: ...

## 参考
- [相关文档链接]
```

---

## 6. 架构评审检查清单

```markdown
## Architecture Review Checklist

### 服务设计
- [ ] 服务边界清晰，职责单一
- [ ] 服务间依赖关系合理
- [ ] 数据所有权明确
- [ ] API 版本策略已定义

### 通信设计
- [ ] 同步/异步通信选择合理
- [ ] 服务发现机制已配置
- [ ] 负载均衡策略已定义
- [ ] 超时和重试策略已配置

### 弹性设计
- [ ] Circuit Breaker 已配置
- [ ] Fallback 策略已实现
- [ ] Bulkhead 隔离已考虑
- [ ] 优雅降级方案已设计

### 数据设计
- [ ] 数据库选型合理
- [ ] 数据一致性策略已定义
- [ ] 缓存策略已设计
- [ ] 数据迁移方案已准备

### 安全设计
- [ ] 认证机制已设计
- [ ] 授权策略已定义
- [ ] 服务间通信已加密
- [ ] 敏感数据已保护

### 可观测性
- [ ] 日志策略已定义
- [ ] 分布式追踪已配置
- [ ] 指标收集已设计
- [ ] 告警规则已定义
```
