---
inclusion: fileMatch
fileMatchPattern: "**/*.sql,**/migration/**,**/entity/**/*.java"
---

# 数据库设计规则

当编写数据库相关代码时，遵循以下规范：

## 命名规范

### 表命名
- 小写，下划线分隔，复数形式
- 示例: `orders`, `order_items`, `user_profiles`

### 列命名
- 小写，下划线分隔
- 主键: `id`
- 外键: `{关联表名}_id` (如 `customer_id`)
- 时间戳: `created_at`, `updated_at`, `deleted_at`

### 索引命名
- 普通索引: `idx_{表名}_{列名}`
- 唯一索引: `uk_{表名}_{列名}`
- 外键约束: `fk_{表名}_{关联表名}`

## 必需字段

每个表必须包含：

```sql
id BIGSERIAL PRIMARY KEY,
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
version BIGINT NOT NULL DEFAULT 0
```

## SQL 迁移脚本模板

```sql
-- V{版本号}__{描述}.sql
-- 示例: V1__create_orders_table.sql

CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_number VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    total_amount DECIMAL(10, 2) NOT NULL,
    
    -- 审计字段
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100),
    updated_by VARCHAR(100),
    
    -- 软删除
    deleted BOOLEAN NOT NULL DEFAULT FALSE,
    deleted_at TIMESTAMP,
    
    -- 乐观锁
    version BIGINT NOT NULL DEFAULT 0,
    
    -- 约束
    CONSTRAINT uk_orders_order_number UNIQUE (order_number)
);

-- 索引
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);

-- 注释
COMMENT ON TABLE orders IS '订单表';
COMMENT ON COLUMN orders.id IS '主键ID';
COMMENT ON COLUMN orders.customer_id IS '客户ID';
```

## JPA Entity 规范

```java
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer_id", columnList = "customer_id"),
    @Index(name = "idx_orders_status", columnList = "status")
})
@Where(clause = "deleted = false")  // 软删除
@SQLDelete(sql = "UPDATE orders SET deleted = true WHERE id = ?")
public class Order extends BaseEntity {
    // ...
}
```

## 禁止事项

- ❌ 禁止跨服务直接访问数据库
- ❌ 禁止使用 SELECT *
- ❌ 禁止在外键列上缺少索引
- ❌ 禁止使用 FLOAT 存储金额 (使用 DECIMAL)
- ❌ 禁止缺少 NOT NULL 约束
