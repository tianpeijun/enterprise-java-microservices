# Spring Boot Development Patterns

企业级 Spring Boot 开发模式与最佳实践

---

## 1. 项目初始化规范

### 1.1 项目结构模板

```
service-name/
├── src/
│   ├── main/
│   │   ├── java/com/company/service/
│   │   │   ├── api/
│   │   │   │   ├── controller/
│   │   │   │   │   └── OrderController.java
│   │   │   │   ├── dto/
│   │   │   │   │   ├── request/
│   │   │   │   │   │   └── CreateOrderRequest.java
│   │   │   │   │   └── response/
│   │   │   │   │       └── OrderResponse.java
│   │   │   │   └── mapper/
│   │   │   │       └── OrderMapper.java
│   │   │   ├── application/
│   │   │   │   ├── service/
│   │   │   │   │   └── OrderApplicationService.java
│   │   │   │   ├── command/
│   │   │   │   │   └── CreateOrderCommand.java
│   │   │   │   └── query/
│   │   │   │       └── OrderQueryService.java
│   │   │   ├── domain/
│   │   │   │   ├── model/
│   │   │   │   │   ├── Order.java
│   │   │   │   │   ├── OrderItem.java
│   │   │   │   │   └── OrderStatus.java
│   │   │   │   ├── repository/
│   │   │   │   │   └── OrderRepository.java
│   │   │   │   ├── service/
│   │   │   │   │   └── OrderDomainService.java
│   │   │   │   └── event/
│   │   │   │       └── OrderCreatedEvent.java
│   │   │   ├── infrastructure/
│   │   │   │   ├── persistence/
│   │   │   │   │   └── JpaOrderRepository.java
│   │   │   │   ├── messaging/
│   │   │   │   │   └── KafkaEventPublisher.java
│   │   │   │   ├── external/
│   │   │   │   │   └── PaymentServiceClient.java
│   │   │   │   └── config/
│   │   │   │       ├── SecurityConfig.java
│   │   │   │       ├── WebClientConfig.java
│   │   │   │       └── KafkaConfig.java
│   │   │   └── OrderServiceApplication.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── application-prod.yml
│   │       ├── logback-spring.xml
│   │       └── db/migration/
│   │           └── V1__init_schema.sql
│   └── test/
│       ├── java/
│       │   ├── unit/
│       │   ├── integration/
│       │   └── architecture/
│       └── resources/
│           └── application-test.yml
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

### 1.2 Maven/Gradle 依赖管理

```xml
<!-- pom.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.2</version>
    </parent>
    
    <groupId>com.company</groupId>
    <artifactId>order-service</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    
    <properties>
        <java.version>17</java.version>
        <spring-cloud.version>2023.0.0</spring-cloud.version>
    </properties>
    
    <dependencies>
        <!-- Spring Boot Starters -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        
        <!-- Spring Cloud -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-config</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
        </dependency>
        
        <!-- Resilience4j -->
        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-spring-boot3</artifactId>
        </dependency>
        
        <!-- Database -->
        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
        </dependency>
        
        <!-- Kafka -->
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>
        
        <!-- OpenAPI -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.3.0</version>
        </dependency>
        
        <!-- Observability -->
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-registry-prometheus</artifactId>
        </dependency>
        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-tracing-bridge-brave</artifactId>
        </dependency>
        
        <!-- Lombok -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        
        <!-- MapStruct -->
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>1.5.5.Final</version>
        </dependency>
        
        <!-- Testing -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>postgresql</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.tngtech.archunit</groupId>
            <artifactId>archunit-junit5</artifactId>
            <version>1.2.1</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

---

## 2. 核心开发模式

### 2.1 Controller 层模式

```java
@RestController
@RequestMapping("/api/v1/orders")
@RequiredArgsConstructor
@Tag(name = "Order Management", description = "订单管理 API")
@Validated
@Slf4j
public class OrderController {
    
    private final OrderApplicationService orderService;
    
    @GetMapping
    @Operation(summary = "获取订单列表", description = "分页获取订单列表")
    public ResponseEntity<Page<OrderResponse>> getOrders(
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) 
            Pageable pageable,
            @RequestParam(required = false) OrderStatus status) {
        
        log.debug("Getting orders with status: {}, pageable: {}", status, pageable);
        Page<OrderResponse> orders = orderService.findOrders(status, pageable);
        return ResponseEntity.ok(orders);
    }
    
    @GetMapping("/{id}")
    @Operation(summary = "获取订单详情")
    public ResponseEntity<OrderResponse> getOrder(
            @PathVariable @Positive Long id) {
        
        return orderService.findById(id)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new ResourceNotFoundException("Order", id));
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @Operation(summary = "创建订单")
    public ResponseEntity<OrderResponse> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {
        
        log.info("Creating order for customer: {}", request.getCustomerId());
        OrderResponse order = orderService.createOrder(request);
        
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(order.getId())
            .toUri();
        
        return ResponseEntity.created(location).body(order);
    }
    
    @PutMapping("/{id}")
    @Operation(summary = "更新订单")
    public ResponseEntity<OrderResponse> updateOrder(
            @PathVariable @Positive Long id,
            @Valid @RequestBody UpdateOrderRequest request) {
        
        OrderResponse order = orderService.updateOrder(id, request);
        return ResponseEntity.ok(order);
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @Operation(summary = "取消订单")
    public ResponseEntity<Void> cancelOrder(
            @PathVariable @Positive Long id) {
        
        orderService.cancelOrder(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 2.2 Service 层模式

```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
@Slf4j
public class OrderApplicationService {
    
    private final OrderRepository orderRepository;
    private final OrderDomainService orderDomainService;
    private final EventPublisher eventPublisher;
    private final OrderMapper orderMapper;
    
    public Page<OrderResponse> findOrders(OrderStatus status, Pageable pageable) {
        Page<Order> orders = status != null
            ? orderRepository.findByStatus(status, pageable)
            : orderRepository.findAll(pageable);
        
        return orders.map(orderMapper::toResponse);
    }
    
    public Optional<OrderResponse> findById(Long id) {
        return orderRepository.findById(id)
            .map(orderMapper::toResponse);
    }
    
    @Transactional
    @CacheEvict(value = "orders", key = "#result.id")
    public OrderResponse createOrder(CreateOrderRequest request) {
        log.info("Creating order for customer: {}", request.getCustomerId());
        
        // 领域逻辑验证
        orderDomainService.validateOrderCreation(request);
        
        // 创建订单
        Order order = Order.create(
            request.getCustomerId(),
            request.getItems().stream()
                .map(orderMapper::toOrderItem)
                .toList()
        );
        
        // 保存订单
        order = orderRepository.save(order);
        
        // 发布领域事件
        eventPublisher.publish(new OrderCreatedEvent(
            order.getId(),
            order.getCustomerId(),
            order.getTotalAmount()
        ));
        
        log.info("Order created successfully: {}", order.getId());
        return orderMapper.toResponse(order);
    }
    
    @Transactional
    @CacheEvict(value = "orders", key = "#id")
    public OrderResponse updateOrder(Long id, UpdateOrderRequest request) {
        Order order = orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order", id));
        
        order.update(request);
        order = orderRepository.save(order);
        
        return orderMapper.toResponse(order);
    }
    
    @Transactional
    @CacheEvict(value = "orders", key = "#id")
    public void cancelOrder(Long id) {
        Order order = orderRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("Order", id));
        
        order.cancel();
        orderRepository.save(order);
        
        eventPublisher.publish(new OrderCancelledEvent(order.getId()));
    }
}
```

### 2.3 Domain 层模式

```java
// 领域实体
@Entity
@Table(name = "orders")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private Long customerId;
    
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private OrderStatus status;
    
    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal totalAmount;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
    
    @CreatedDate
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    private LocalDateTime updatedAt;
    
    @Version
    private Long version;
    
    // 工厂方法
    public static Order create(Long customerId, List<OrderItem> items) {
        Order order = new Order();
        order.customerId = customerId;
        order.status = OrderStatus.PENDING;
        order.items = new ArrayList<>();
        items.forEach(order::addItem);
        order.calculateTotalAmount();
        return order;
    }
    
    // 业务方法
    public void addItem(OrderItem item) {
        item.setOrder(this);
        this.items.add(item);
        calculateTotalAmount();
    }
    
    public void removeItem(OrderItem item) {
        this.items.remove(item);
        item.setOrder(null);
        calculateTotalAmount();
    }
    
    public void confirm() {
        if (this.status != OrderStatus.PENDING) {
            throw new IllegalStateException("Only pending orders can be confirmed");
        }
        this.status = OrderStatus.CONFIRMED;
    }
    
    public void cancel() {
        if (this.status == OrderStatus.SHIPPED || this.status == OrderStatus.DELIVERED) {
            throw new IllegalStateException("Cannot cancel shipped or delivered orders");
        }
        this.status = OrderStatus.CANCELLED;
    }
    
    public void update(UpdateOrderRequest request) {
        if (this.status != OrderStatus.PENDING) {
            throw new IllegalStateException("Only pending orders can be updated");
        }
        // 更新逻辑
    }
    
    private void calculateTotalAmount() {
        this.totalAmount = items.stream()
            .map(OrderItem::getSubtotal)
            .reduce(BigDecimal.ZERO, BigDecimal::add);
    }
}

// 值对象
@Embeddable
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor
public class Money {
    
    @Column(precision = 10, scale = 2)
    private BigDecimal amount;
    
    @Column(length = 3)
    private String currency;
    
    public static Money of(BigDecimal amount, String currency) {
        return new Money(amount, currency);
    }
    
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Cannot add different currencies");
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }
}

// 领域事件
public record OrderCreatedEvent(
    Long orderId,
    Long customerId,
    BigDecimal totalAmount,
    LocalDateTime occurredAt
) {
    public OrderCreatedEvent(Long orderId, Long customerId, BigDecimal totalAmount) {
        this(orderId, customerId, totalAmount, LocalDateTime.now());
    }
}
```

---

## 3. 异常处理模式

### 3.1 全局异常处理

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleResourceNotFound(
            ResourceNotFoundException ex, WebRequest request) {
        
        log.warn("Resource not found: {}", ex.getMessage());
        
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.NOT_FOUND.value())
            .error("Not Found")
            .message(ex.getMessage())
            .path(((ServletWebRequest) request).getRequest().getRequestURI())
            .build();
        
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidationErrors(
            MethodArgumentNotValidException ex, WebRequest request) {
        
        List<String> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .toList();
        
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.BAD_REQUEST.value())
            .error("Validation Failed")
            .message("Input validation failed")
            .details(errors)
            .path(((ServletWebRequest) request).getRequest().getRequestURI())
            .build();
        
        return ResponseEntity.badRequest().body(error);
    }
    
    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ErrorResponse> handleBusinessException(
            BusinessException ex, WebRequest request) {
        
        log.warn("Business exception: {}", ex.getMessage());
        
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.UNPROCESSABLE_ENTITY.value())
            .error("Business Error")
            .code(ex.getErrorCode())
            .message(ex.getMessage())
            .path(((ServletWebRequest) request).getRequest().getRequestURI())
            .build();
        
        return ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY).body(error);
    }
    
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleAllExceptions(
            Exception ex, WebRequest request) {
        
        log.error("Unexpected error occurred", ex);
        
        ErrorResponse error = ErrorResponse.builder()
            .timestamp(LocalDateTime.now())
            .status(HttpStatus.INTERNAL_SERVER_ERROR.value())
            .error("Internal Server Error")
            .message("An unexpected error occurred")
            .path(((ServletWebRequest) request).getRequest().getRequestURI())
            .build();
        
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
    }
}

// 错误响应 DTO
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class ErrorResponse {
    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String code;
    private String message;
    private List<String> details;
    private String path;
}

// 自定义业务异常
public class BusinessException extends RuntimeException {
    private final String errorCode;
    
    public BusinessException(String errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }
    
    public String getErrorCode() {
        return errorCode;
    }
}

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String resourceName, Object id) {
        super(String.format("%s not found with id: %s", resourceName, id));
    }
}
```

---

## 4. 配置管理模式

### 4.1 多环境配置

```yaml
# application.yml - 通用配置
spring:
  application:
    name: order-service
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
  
  jackson:
    serialization:
      write-dates-as-timestamps: false
    deserialization:
      fail-on-unknown-properties: false
    default-property-inclusion: non_null

server:
  port: 8080
  shutdown: graceful

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when_authorized
  metrics:
    tags:
      application: ${spring.application.name}

logging:
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [%X{traceId:-}] %-5level %logger{36} - %msg%n"

---
# application-dev.yml
spring:
  config:
    activate:
      on-profile: dev
  
  datasource:
    url: jdbc:postgresql://localhost:5432/orderdb
    username: dev_user
    password: dev_password
  
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    com.company: DEBUG
    org.springframework.web: DEBUG

---
# application-prod.yml
spring:
  config:
    activate:
      on-profile: prod
  
  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
  
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

logging:
  level:
    com.company: INFO
    org.springframework: WARN
```

### 4.2 配置属性类

```java
@Configuration
@ConfigurationProperties(prefix = "app")
@Validated
@Data
public class AppProperties {
    
    @NotNull
    private Security security = new Security();
    
    @NotNull
    private Kafka kafka = new Kafka();
    
    @NotNull
    private Cache cache = new Cache();
    
    @Data
    public static class Security {
        @NotBlank
        private String jwtSecret;
        
        @Positive
        private long jwtExpirationMs = 86400000;
        
        @NotEmpty
        private List<String> allowedOrigins = new ArrayList<>();
    }
    
    @Data
    public static class Kafka {
        @NotBlank
        private String bootstrapServers;
        
        @NotBlank
        private String groupId;
        
        private Map<String, String> topics = new HashMap<>();
    }
    
    @Data
    public static class Cache {
        @Positive
        private int ttlMinutes = 60;
        
        @Positive
        private int maxSize = 1000;
    }
}
```

---

## 5. AI 辅助开发规则

### 5.1 Cursor/Kiro Rules 配置

```markdown
# Spring Boot Development Rules

## Context
You are developing enterprise Java microservices with Spring Boot 3.x.

## Code Style
- Use Java 17+ features (records, pattern matching, sealed classes)
- Follow Google Java Style Guide
- Use Lombok for boilerplate reduction
- Use MapStruct for DTO mapping

## Architecture Rules
- Follow Clean Architecture / Hexagonal Architecture
- Controllers only handle HTTP concerns
- Services contain business logic
- Repositories handle data access
- Use DTOs for API layer, never expose entities

## Spring Boot Best Practices
- Use constructor injection (not @Autowired on fields)
- Use @RequiredArgsConstructor with final fields
- Implement @ControllerAdvice for exception handling
- Use @Validated for input validation
- Configure proper transaction boundaries

## Testing Requirements
- Write unit tests for all services
- Write integration tests for controllers
- Use TestContainers for database tests
- Maintain 80% code coverage

## Documentation
- Add OpenAPI annotations to all endpoints
- Document all public methods with Javadoc
- Include examples in API documentation

## Security
- Never log sensitive data
- Use parameterized queries
- Validate all inputs
- Implement proper authentication/authorization

## Example Patterns
When generating code, follow these patterns:

### Controller
```java
@RestController
@RequestMapping("/api/v1/resources")
@RequiredArgsConstructor
@Tag(name = "Resource Management")
public class ResourceController {
    private final ResourceService service;
    
    @GetMapping("/{id}")
    public ResponseEntity<ResourceDTO> getById(@PathVariable Long id) {
        return service.findById(id)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new ResourceNotFoundException("Resource", id));
    }
}
```

### Service
```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
@Slf4j
public class ResourceService {
    private final ResourceRepository repository;
    
    @Transactional
    public ResourceDTO create(CreateResourceRequest request) {
        // Implementation
    }
}
```
```

### 5.2 代码生成 Prompt 模板

```markdown
## Generate Spring Boot Service

请生成一个完整的 Spring Boot 微服务，包含以下功能:

### 服务信息
- 服务名称: [服务名]
- 领域实体: [实体名]
- 主要功能: [功能描述]

### 技术要求
- Spring Boot 3.2+
- Java 17+
- PostgreSQL
- Kafka (事件发布)
- Redis (缓存)

### 需要生成的组件
1. Controller (REST API)
2. Application Service
3. Domain Entity
4. Repository
5. DTO (Request/Response)
6. Mapper
7. Exception Handler
8. Configuration
9. Unit Tests
10. Integration Tests

### 代码规范
- 使用 Lombok
- 使用 MapStruct
- 遵循 Clean Architecture
- 包含 OpenAPI 文档注解
- 包含日志记录
- 包含指标收集
```
