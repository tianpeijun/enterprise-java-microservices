---
inclusion: fileMatch
fileMatchPattern: "**/controller/**/*.java,**/api/**/*.java,**/*Controller.java"
---

# API 设计规则

当编写 REST API 时，遵循以下规范：

## URL 设计

### 正确示例
```
GET    /api/v1/orders              # 获取订单列表
GET    /api/v1/orders/123          # 获取单个订单
POST   /api/v1/orders              # 创建订单
PUT    /api/v1/orders/123          # 更新订单
DELETE /api/v1/orders/123          # 删除订单
GET    /api/v1/orders/123/items    # 获取订单项
POST   /api/v1/orders/123/cancel   # 特殊操作
```

### 错误示例
```
❌ GET  /api/v1/getOrders
❌ POST /api/v1/createOrder
❌ GET  /api/v1/order/123  (应使用复数)
```

## HTTP 状态码

| 状态码 | 用途 |
|--------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 204 | 删除成功 |
| 400 | 请求参数错误 |
| 401 | 未认证 |
| 403 | 无权限 |
| 404 | 资源不存在 |
| 422 | 业务逻辑错误 |
| 500 | 服务器错误 |

## 请求 DTO 规范

```java
@Data
@Schema(description = "创建订单请求")
public class CreateOrderRequest {
    
    @NotNull(message = "客户ID不能为空")
    @Schema(description = "客户ID", example = "12345")
    private Long customerId;
    
    @NotEmpty(message = "订单项不能为空")
    @Size(min = 1, max = 100)
    @Valid
    private List<OrderItemRequest> items;
}
```

## 响应 DTO 规范

```java
@Data
@Builder
@Schema(description = "订单响应")
public class OrderResponse {
    
    @Schema(description = "订单ID", example = "12345")
    private Long id;
    
    @Schema(description = "订单编号", example = "ORD-2024-001")
    private String orderNumber;
    
    @Schema(description = "订单状态", example = "PENDING")
    private OrderStatus status;
}
```

## 错误响应格式

```java
@Data
@Builder
public class ErrorResponse {
    private LocalDateTime timestamp;
    private int status;
    private String error;
    private String code;
    private String message;
    private List<String> details;
    private String path;
    private String traceId;
}
```

## 分页响应格式

```java
@Data
@Builder
public class PageResponse<T> {
    private List<T> content;
    private int page;
    private int size;
    private long totalElements;
    private int totalPages;
    private boolean hasNext;
    private boolean hasPrevious;
}
```

## OpenAPI 文档要求

每个 API 必须包含：
- `@Tag` - 接口分组
- `@Operation` - 接口描述
- `@ApiResponse` - 响应说明
- `@Schema` - 字段说明

## 禁止事项

- ❌ 禁止在 URL 中使用动词
- ❌ 禁止返回裸数据 (必须包装)
- ❌ 禁止缺少输入验证
- ❌ 禁止缺少 OpenAPI 文档
- ❌ 禁止在响应中暴露敏感信息
