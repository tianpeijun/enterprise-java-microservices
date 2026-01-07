# API Design Standards

企业级微服务 API 设计规范

---

## 1. RESTful API 设计原则

### 1.1 URL 设计规范

```markdown
## URL 结构

### 基本格式
https://api.company.com/v1/{resource}/{id}/{sub-resource}

### 命名规则
- 使用名词复数形式: /orders, /users, /products
- 使用连字符分隔多词: /order-items, /user-profiles
- 全部小写
- 避免动词 (除非是特殊操作)

### 示例
✅ 正确:
GET    /api/v1/orders              # 获取订单列表
GET    /api/v1/orders/123          # 获取单个订单
POST   /api/v1/orders              # 创建订单
PUT    /api/v1/orders/123          # 更新订单
DELETE /api/v1/orders/123          # 删除订单
GET    /api/v1/orders/123/items    # 获取订单项
POST   /api/v1/orders/123/cancel   # 取消订单 (特殊操作)

❌ 错误:
GET    /api/v1/getOrders
POST   /api/v1/createOrder
GET    /api/v1/order/123           # 应使用复数
```

### 1.2 HTTP 方法使用

| 方法 | 用途 | 幂等性 | 安全性 |
|------|------|--------|--------|
| GET | 获取资源 | ✅ | ✅ |
| POST | 创建资源 | ❌ | ❌ |
| PUT | 完整更新资源 | ✅ | ❌ |
| PATCH | 部分更新资源 | ❌ | ❌ |
| DELETE | 删除资源 | ✅ | ❌ |

### 1.3 HTTP 状态码规范

```markdown
## 成功响应
- 200 OK: 请求成功
- 201 Created: 资源创建成功
- 202 Accepted: 请求已接受，异步处理
- 204 No Content: 成功但无返回内容

## 客户端错误
- 400 Bad Request: 请求参数错误
- 401 Unauthorized: 未认证
- 403 Forbidden: 无权限
- 404 Not Found: 资源不存在
- 405 Method Not Allowed: 方法不允许
- 409 Conflict: 资源冲突
- 422 Unprocessable Entity: 业务逻辑错误
- 429 Too Many Requests: 请求过多

## 服务端错误
- 500 Internal Server Error: 服务器内部错误
- 502 Bad Gateway: 网关错误
- 503 Service Unavailable: 服务不可用
- 504 Gateway Timeout: 网关超时
```

---

## 2. 请求/响应格式

### 2.1 请求格式

```java
// 创建请求 DTO
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Schema(description = "创建订单请求")
public class CreateOrderRequest {
    
    @NotNull(message = "客户ID不能为空")
    @Schema(description = "客户ID", example = "12345")
    private Long customerId;
    
    @NotEmpty(message = "订单项不能为空")
    @Size(min = 1, max = 100, message = "订单项数量必须在1-100之间")
    @Valid
    @Schema(description = "订单项列表")
    private List<OrderItemRequest> items;
    
    @Schema(description = "收货地址ID")
    private Long shippingAddressId;
    
    @Schema(description = "备注", maxLength = 500)
    @Size(max = 500)
    private String notes;
}

@Data
@Schema(description = "订单项请求")
public class OrderItemRequest {
    
    @NotNull(message = "产品ID不能为空")
    @Schema(description = "产品ID", example = "1001")
    private Long productId;
    
    @NotNull(message = "数量不能为空")
    @Min(value = 1, message = "数量必须大于0")
    @Max(value = 9999, message = "数量不能超过9999")
    @Schema(description = "数量", example = "2")
    private Integer quantity;
}

// 更新请求 DTO (部分更新)
@Data
@Schema(description = "更新订单请求")
public class UpdateOrderRequest {
    
    @Schema(description = "收货地址ID")
    private Long shippingAddressId;
    
    @Size(max = 500)
    @Schema(description = "备注")
    private String notes;
}
```

### 2.2 响应格式

```java
// 统一响应包装 (可选)
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Schema(description = "API 响应")
public class ApiResponse<T> {
    
    @Schema(description = "是否成功")
    private boolean success;
    
    @Schema(description = "响应数据")
    private T data;
    
    @Schema(description = "错误信息")
    private ErrorInfo error;
    
    @Schema(description = "元数据")
    private MetaInfo meta;
    
    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
            .success(true)
            .data(data)
            .build();
    }
    
    public static <T> ApiResponse<T> error(String code, String message) {
        return ApiResponse.<T>builder()
            .success(false)
            .error(new ErrorInfo(code, message))
            .build();
    }
}

// 响应 DTO
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Schema(description = "订单响应")
public class OrderResponse {
    
    @Schema(description = "订单ID", example = "12345")
    private Long id;
    
    @Schema(description = "订单编号", example = "ORD-2024-001")
    private String orderNumber;
    
    @Schema(description = "客户ID", example = "1001")
    private Long customerId;
    
    @Schema(description = "订单状态", example = "PENDING")
    private OrderStatus status;
    
    @Schema(description = "订单总金额", example = "199.99")
    private BigDecimal totalAmount;
    
    @Schema(description = "订单项列表")
    private List<OrderItemResponse> items;
    
    @Schema(description = "创建时间")
    private LocalDateTime createdAt;
    
    @Schema(description = "更新时间")
    private LocalDateTime updatedAt;
}

// 分页响应
@Data
@Builder
@Schema(description = "分页响应")
public class PageResponse<T> {
    
    @Schema(description = "数据列表")
    private List<T> content;
    
    @Schema(description = "当前页码", example = "0")
    private int page;
    
    @Schema(description = "每页大小", example = "20")
    private int size;
    
    @Schema(description = "总元素数", example = "100")
    private long totalElements;
    
    @Schema(description = "总页数", example = "5")
    private int totalPages;
    
    @Schema(description = "是否有下一页")
    private boolean hasNext;
    
    @Schema(description = "是否有上一页")
    private boolean hasPrevious;
    
    public static <T> PageResponse<T> from(Page<T> page) {
        return PageResponse.<T>builder()
            .content(page.getContent())
            .page(page.getNumber())
            .size(page.getSize())
            .totalElements(page.getTotalElements())
            .totalPages(page.getTotalPages())
            .hasNext(page.hasNext())
            .hasPrevious(page.hasPrevious())
            .build();
    }
}

// 错误响应
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Schema(description = "错误响应")
public class ErrorResponse {
    
    @Schema(description = "时间戳")
    private LocalDateTime timestamp;
    
    @Schema(description = "HTTP 状态码", example = "400")
    private int status;
    
    @Schema(description = "错误类型", example = "Bad Request")
    private String error;
    
    @Schema(description = "错误代码", example = "VALIDATION_ERROR")
    private String code;
    
    @Schema(description = "错误消息", example = "输入验证失败")
    private String message;
    
    @Schema(description = "详细错误信息")
    private List<FieldError> details;
    
    @Schema(description = "请求路径", example = "/api/v1/orders")
    private String path;
    
    @Schema(description = "追踪ID", example = "abc123")
    private String traceId;
}
```

---

## 3. API 版本管理

### 3.1 版本策略

```markdown
## 版本管理策略

### URI 版本 (推荐)
/api/v1/orders
/api/v2/orders

### Header 版本
Accept: application/vnd.company.v1+json

### Query 参数版本
/api/orders?version=1

## 版本升级规则

### 向后兼容的变更 (不需要新版本)
- 添加新的可选字段
- 添加新的端点
- 添加新的可选查询参数
- 扩展枚举值

### 不兼容的变更 (需要新版本)
- 删除字段或端点
- 重命名字段或端点
- 更改字段类型
- 更改必填/可选状态
- 更改 URL 结构

## 弃用策略
1. 新版本发布时，旧版本标记为 deprecated
2. 弃用通知期: 6 个月
3. 弃用期间返回 Deprecation 头
4. 弃用期结束后返回 410 Gone
```

### 3.2 版本实现

```java
// 版本控制 Controller
@RestController
@RequestMapping("/api/v1/orders")
public class OrderControllerV1 {
    // V1 实现
}

@RestController
@RequestMapping("/api/v2/orders")
public class OrderControllerV2 {
    // V2 实现
}

// 弃用标记
@Deprecated(since = "2024-01-01", forRemoval = true)
@RestController
@RequestMapping("/api/v1/legacy-orders")
public class LegacyOrderController {
    
    @GetMapping
    public ResponseEntity<List<OrderResponse>> getOrders() {
        return ResponseEntity.ok()
            .header("Deprecation", "true")
            .header("Sunset", "Sat, 01 Jul 2024 00:00:00 GMT")
            .header("Link", "</api/v2/orders>; rel=\"successor-version\"")
            .body(orderService.findAll());
    }
}
```

---

## 4. 查询参数规范

### 4.1 分页参数

```java
@GetMapping
@Operation(summary = "获取订单列表")
public ResponseEntity<PageResponse<OrderResponse>> getOrders(
        @RequestParam(defaultValue = "0") @Min(0) int page,
        @RequestParam(defaultValue = "20") @Min(1) @Max(100) int size,
        @RequestParam(defaultValue = "createdAt,desc") String sort) {
    
    Pageable pageable = PageRequest.of(page, size, parseSort(sort));
    Page<OrderResponse> orders = orderService.findAll(pageable);
    return ResponseEntity.ok(PageResponse.from(orders));
}

// 或使用 Spring Data 的 Pageable
@GetMapping
public ResponseEntity<Page<OrderResponse>> getOrders(
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) 
        Pageable pageable) {
    return ResponseEntity.ok(orderService.findAll(pageable));
}
```

### 4.2 过滤参数

```java
@GetMapping
@Operation(summary = "搜索订单")
public ResponseEntity<PageResponse<OrderResponse>> searchOrders(
        @RequestParam(required = false) Long customerId,
        @RequestParam(required = false) OrderStatus status,
        @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate startDate,
        @RequestParam(required = false) @DateTimeFormat(iso = DateTimeFormat.ISO.DATE) LocalDate endDate,
        @RequestParam(required = false) BigDecimal minAmount,
        @RequestParam(required = false) BigDecimal maxAmount,
        @PageableDefault(size = 20) Pageable pageable) {
    
    OrderSearchCriteria criteria = OrderSearchCriteria.builder()
        .customerId(customerId)
        .status(status)
        .startDate(startDate)
        .endDate(endDate)
        .minAmount(minAmount)
        .maxAmount(maxAmount)
        .build();
    
    Page<OrderResponse> orders = orderService.search(criteria, pageable);
    return ResponseEntity.ok(PageResponse.from(orders));
}
```

### 4.3 字段选择 (Sparse Fieldsets)

```java
@GetMapping("/{id}")
@Operation(summary = "获取订单详情")
public ResponseEntity<OrderResponse> getOrder(
        @PathVariable Long id,
        @RequestParam(required = false) Set<String> fields) {
    
    OrderResponse order = orderService.findById(id);
    
    if (fields != null && !fields.isEmpty()) {
        order = filterFields(order, fields);
    }
    
    return ResponseEntity.ok(order);
}

// 使用示例: GET /api/v1/orders/123?fields=id,orderNumber,status
```

---

## 5. OpenAPI 文档规范

### 5.1 OpenAPI 配置

```java
@Configuration
public class OpenApiConfig {
    
    @Bean
    public OpenAPI customOpenAPI() {
        return new OpenAPI()
            .info(new Info()
                .title("Order Service API")
                .version("1.0.0")
                .description("订单服务 API 文档")
                .contact(new Contact()
                    .name("API Support")
                    .email("api-support@company.com"))
                .license(new License()
                    .name("Proprietary")))
            .externalDocs(new ExternalDocumentation()
                .description("API 使用指南")
                .url("https://docs.company.com/api"))
            .addSecurityItem(new SecurityRequirement().addList("bearerAuth"))
            .components(new Components()
                .addSecuritySchemes("bearerAuth", new SecurityScheme()
                    .type(SecurityScheme.Type.HTTP)
                    .scheme("bearer")
                    .bearerFormat("JWT")
                    .description("JWT 认证")));
    }
}
```

### 5.2 Controller 文档注解

```java
@RestController
@RequestMapping("/api/v1/orders")
@Tag(name = "Order Management", description = "订单管理相关接口")
@RequiredArgsConstructor
public class OrderController {
    
    @GetMapping
    @Operation(
        summary = "获取订单列表",
        description = "分页获取订单列表，支持按状态、日期等条件过滤",
        responses = {
            @ApiResponse(
                responseCode = "200",
                description = "成功获取订单列表",
                content = @Content(schema = @Schema(implementation = PageResponse.class))
            ),
            @ApiResponse(
                responseCode = "401",
                description = "未认证",
                content = @Content(schema = @Schema(implementation = ErrorResponse.class))
            )
        }
    )
    public ResponseEntity<PageResponse<OrderResponse>> getOrders(
            @Parameter(description = "页码", example = "0")
            @RequestParam(defaultValue = "0") int page,
            @Parameter(description = "每页大小", example = "20")
            @RequestParam(defaultValue = "20") int size) {
        // 实现
    }
    
    @PostMapping
    @Operation(
        summary = "创建订单",
        description = "创建新订单，需要提供客户ID和订单项信息"
    )
    @ApiResponses({
        @ApiResponse(responseCode = "201", description = "订单创建成功"),
        @ApiResponse(responseCode = "400", description = "请求参数错误"),
        @ApiResponse(responseCode = "422", description = "业务逻辑错误")
    })
    public ResponseEntity<OrderResponse> createOrder(
            @io.swagger.v3.oas.annotations.parameters.RequestBody(
                description = "创建订单请求",
                required = true,
                content = @Content(schema = @Schema(implementation = CreateOrderRequest.class))
            )
            @Valid @RequestBody CreateOrderRequest request) {
        // 实现
    }
}
```

---

## 6. API 安全规范

### 6.1 认证与授权

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/v3/api-docs/**", "/swagger-ui/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .build();
    }
}

// 方法级别授权
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {
    
    @GetMapping
    @PreAuthorize("hasAnyRole('USER', 'ADMIN')")
    public ResponseEntity<PageResponse<OrderResponse>> getOrders() {
        // 实现
    }
    
    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN') or @orderSecurity.isOwner(#id)")
    public ResponseEntity<Void> deleteOrder(@PathVariable Long id) {
        // 实现
    }
}

// 自定义安全检查
@Component("orderSecurity")
public class OrderSecurityService {
    
    private final OrderRepository orderRepository;
    
    public boolean isOwner(Long orderId) {
        String currentUser = SecurityContextHolder.getContext()
            .getAuthentication().getName();
        return orderRepository.findById(orderId)
            .map(order -> order.getCreatedBy().equals(currentUser))
            .orElse(false);
    }
}
```

### 6.2 速率限制

```java
// 使用 Bucket4j 实现速率限制
@Configuration
public class RateLimitConfig {
    
    @Bean
    public Bucket createBucket() {
        Bandwidth limit = Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1)));
        return Bucket.builder().addLimit(limit).build();
    }
}

@Component
public class RateLimitFilter extends OncePerRequestFilter {
    
    private final Bucket bucket;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                    HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        
        if (bucket.tryConsume(1)) {
            filterChain.doFilter(request, response);
        } else {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.getWriter().write("Rate limit exceeded");
        }
    }
}
```

---

## 7. AI 辅助 API 设计规则

```markdown
# API Design Rules for AI

## Context
You are designing RESTful APIs for enterprise Java microservices.

## URL Design
- Use plural nouns: /orders, /users, /products
- Use hyphens for multi-word: /order-items
- Use lowercase only
- Include version: /api/v1/...
- Nest sub-resources: /orders/{id}/items

## HTTP Methods
- GET: Retrieve resources (safe, idempotent)
- POST: Create resources
- PUT: Full update (idempotent)
- PATCH: Partial update
- DELETE: Remove resources (idempotent)

## Response Codes
- 200: Success
- 201: Created
- 204: No Content
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 422: Business Error
- 500: Server Error

## Request/Response Format
- Use JSON
- Use camelCase for field names
- Include timestamps in ISO 8601 format
- Use pagination for list endpoints
- Include proper validation annotations

## Documentation
- Add OpenAPI annotations to all endpoints
- Include examples in schemas
- Document all error responses
- Describe authentication requirements

## Security
- Require authentication for all non-public endpoints
- Use JWT for stateless authentication
- Implement rate limiting
- Validate all inputs

## Example Output
When generating API endpoints, include:
1. Controller with proper annotations
2. Request/Response DTOs with validation
3. OpenAPI documentation
4. Error handling
5. Security annotations
```
