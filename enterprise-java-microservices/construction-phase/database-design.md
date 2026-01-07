# Database Design Standards

企业级微服务数据库设计规范

---

## 1. 数据库选型指南

### 1.1 选型矩阵

| 场景 | 推荐数据库 | 理由 |
|------|-----------|------|
| 事务性业务数据 | PostgreSQL | ACID 支持，丰富的数据类型 |
| 高并发读写 | MySQL 8.0+ | 成熟稳定，读写分离支持好 |
| 文档型数据 | MongoDB | 灵活 Schema，水平扩展 |
| 缓存/会话 | Redis | 高性能，丰富的数据结构 |
| 搜索/日志 | Elasticsearch | 全文搜索，日志分析 |
| 时序数据 | TimescaleDB/InfluxDB | 时间序列优化 |
| 图数据 | Neo4j | 关系查询优化 |

### 1.2 Database per Service 原则

```markdown
## 数据库隔离策略

### 物理隔离 (推荐)
- 每个服务独立数据库实例
- 完全隔离，互不影响
- 适合大型企业应用

### 逻辑隔离
- 共享数据库实例，独立 Schema
- 成本较低
- 适合中小型应用

### 禁止事项
- ❌ 跨服务直接访问数据库
- ❌ 共享数据表
- ❌ 跨服务 JOIN 查询
- ❌ 分布式事务 (除非必要)
```

---

## 2. 表设计规范

### 2.1 命名规范

```sql
-- 表命名: 小写，下划线分隔，复数形式
CREATE TABLE orders (
    -- 主键命名: id
    id BIGSERIAL PRIMARY KEY,
    
    -- 外键命名: 关联表名_id
    customer_id BIGINT NOT NULL,
    
    -- 普通字段: 小写，下划线分隔
    order_number VARCHAR(50) NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL,
    
    -- 枚举字段: 使用 VARCHAR 存储
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    
    -- 审计字段: 统一命名
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100),
    updated_by VARCHAR(100),
    
    -- 软删除字段
    deleted BOOLEAN NOT NULL DEFAULT FALSE,
    deleted_at TIMESTAMP,
    
    -- 乐观锁版本
    version BIGINT NOT NULL DEFAULT 0
);

-- 索引命名: idx_表名_字段名
CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);

-- 唯一约束命名: uk_表名_字段名
CREATE UNIQUE INDEX uk_orders_order_number ON orders(order_number);

-- 外键约束命名: fk_表名_关联表名
ALTER TABLE orders 
ADD CONSTRAINT fk_orders_customers 
FOREIGN KEY (customer_id) REFERENCES customers(id);
```

### 2.2 通用字段模板

```sql
-- 基础审计字段 (所有表必须包含)
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
created_by VARCHAR(100),
updated_by VARCHAR(100),

-- 软删除字段 (按需添加)
deleted BOOLEAN NOT NULL DEFAULT FALSE,
deleted_at TIMESTAMP,

-- 乐观锁字段 (并发更新场景)
version BIGINT NOT NULL DEFAULT 0,

-- 租户字段 (多租户场景)
tenant_id VARCHAR(50) NOT NULL
```

### 2.3 JPA 实体映射

```java
// 基础实体类
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
@Getter
@Setter
public abstract class BaseEntity {
    
    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;
    
    @CreatedBy
    @Column(name = "created_by", length = 100)
    private String createdBy;
    
    @LastModifiedBy
    @Column(name = "updated_by", length = 100)
    private String updatedBy;
    
    @Version
    @Column(name = "version", nullable = false)
    private Long version = 0L;
}

// 软删除实体类
@MappedSuperclass
@Where(clause = "deleted = false")
@SQLDelete(sql = "UPDATE #{#entityName} SET deleted = true, deleted_at = CURRENT_TIMESTAMP WHERE id = ?")
@Getter
@Setter
public abstract class SoftDeleteEntity extends BaseEntity {
    
    @Column(name = "deleted", nullable = false)
    private Boolean deleted = false;
    
    @Column(name = "deleted_at")
    private LocalDateTime deletedAt;
}

// 订单实体示例
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer_id", columnList = "customer_id"),
    @Index(name = "idx_orders_status", columnList = "status"),
    @Index(name = "idx_orders_created_at", columnList = "created_at")
})
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Order extends SoftDeleteEntity {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "customer_id", nullable = false)
    private Long customerId;
    
    @Column(name = "order_number", nullable = false, unique = true, length = 50)
    private String orderNumber;
    
    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 20)
    private OrderStatus status = OrderStatus.PENDING;
    
    @Column(name = "total_amount", nullable = false, precision = 10, scale = 2)
    private BigDecimal totalAmount;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
}
```

---

## 3. 数据库迁移管理

### 3.1 Flyway 配置

```yaml
# application.yml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
    validate-on-migrate: true
    out-of-order: false
    table: flyway_schema_history
```

### 3.2 迁移脚本规范

```sql
-- V1__create_orders_table.sql
-- 版本命名: V{版本号}__{描述}.sql
-- 版本号格式: 主版本.次版本.修订号 或 时间戳

CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_number VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    total_amount DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100),
    updated_by VARCHAR(100),
    deleted BOOLEAN NOT NULL DEFAULT FALSE,
    deleted_at TIMESTAMP,
    version BIGINT NOT NULL DEFAULT 0,
    CONSTRAINT uk_orders_order_number UNIQUE (order_number)
);

CREATE INDEX idx_orders_customer_id ON orders(customer_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at);

COMMENT ON TABLE orders IS '订单表';
COMMENT ON COLUMN orders.id IS '主键ID';
COMMENT ON COLUMN orders.customer_id IS '客户ID';
COMMENT ON COLUMN orders.order_number IS '订单编号';
COMMENT ON COLUMN orders.status IS '订单状态: PENDING, CONFIRMED, SHIPPED, DELIVERED, CANCELLED';
COMMENT ON COLUMN orders.total_amount IS '订单总金额';

-- V2__create_order_items_table.sql
CREATE TABLE order_items (
    id BIGSERIAL PRIMARY KEY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    quantity INT NOT NULL,
    unit_price DECIMAL(10, 2) NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_order_items_orders FOREIGN KEY (order_id) REFERENCES orders(id)
);

CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- V3__add_shipping_address_to_orders.sql
-- 增量修改示例
ALTER TABLE orders ADD COLUMN shipping_address_id BIGINT;
ALTER TABLE orders ADD CONSTRAINT fk_orders_shipping_addresses 
    FOREIGN KEY (shipping_address_id) REFERENCES addresses(id);
```

### 3.3 回滚脚本 (可选)

```sql
-- U1__create_orders_table.sql (Undo 脚本)
DROP TABLE IF EXISTS order_items;
DROP TABLE IF EXISTS orders;
```

---

## 4. 查询优化规范

### 4.1 Repository 设计

```java
// 基础 Repository
public interface OrderRepository extends JpaRepository<Order, Long>, OrderRepositoryCustom {
    
    // 简单查询使用方法命名
    Optional<Order> findByOrderNumber(String orderNumber);
    
    List<Order> findByCustomerIdAndStatus(Long customerId, OrderStatus status);
    
    // 分页查询
    Page<Order> findByStatus(OrderStatus status, Pageable pageable);
    
    // JPQL 查询
    @Query("SELECT o FROM Order o WHERE o.customerId = :customerId AND o.createdAt >= :startDate")
    List<Order> findRecentOrdersByCustomer(
        @Param("customerId") Long customerId,
        @Param("startDate") LocalDateTime startDate
    );
    
    // 投影查询 (只查询需要的字段)
    @Query("SELECT new com.company.dto.OrderSummary(o.id, o.orderNumber, o.status, o.totalAmount) " +
           "FROM Order o WHERE o.customerId = :customerId")
    List<OrderSummary> findOrderSummariesByCustomer(@Param("customerId") Long customerId);
    
    // 原生 SQL 查询
    @Query(value = "SELECT * FROM orders WHERE status = :status AND created_at >= :date", 
           nativeQuery = true)
    List<Order> findByStatusAndDateNative(
        @Param("status") String status, 
        @Param("date") LocalDateTime date
    );
    
    // 批量更新
    @Modifying
    @Query("UPDATE Order o SET o.status = :status WHERE o.id IN :ids")
    int updateStatusByIds(@Param("ids") List<Long> ids, @Param("status") OrderStatus status);
    
    // 存在性检查
    boolean existsByOrderNumber(String orderNumber);
    
    // 计数查询
    long countByCustomerIdAndStatus(Long customerId, OrderStatus status);
}

// 自定义 Repository 实现 (复杂查询)
public interface OrderRepositoryCustom {
    Page<Order> searchOrders(OrderSearchCriteria criteria, Pageable pageable);
}

@Repository
@RequiredArgsConstructor
public class OrderRepositoryCustomImpl implements OrderRepositoryCustom {
    
    private final EntityManager entityManager;
    
    @Override
    public Page<Order> searchOrders(OrderSearchCriteria criteria, Pageable pageable) {
        CriteriaBuilder cb = entityManager.getCriteriaBuilder();
        CriteriaQuery<Order> query = cb.createQuery(Order.class);
        Root<Order> root = query.from(Order.class);
        
        List<Predicate> predicates = new ArrayList<>();
        
        if (criteria.getCustomerId() != null) {
            predicates.add(cb.equal(root.get("customerId"), criteria.getCustomerId()));
        }
        
        if (criteria.getStatus() != null) {
            predicates.add(cb.equal(root.get("status"), criteria.getStatus()));
        }
        
        if (criteria.getStartDate() != null) {
            predicates.add(cb.greaterThanOrEqualTo(root.get("createdAt"), criteria.getStartDate()));
        }
        
        if (criteria.getEndDate() != null) {
            predicates.add(cb.lessThanOrEqualTo(root.get("createdAt"), criteria.getEndDate()));
        }
        
        query.where(predicates.toArray(new Predicate[0]));
        
        // 排序
        if (pageable.getSort().isSorted()) {
            List<javax.persistence.criteria.Order> orders = pageable.getSort().stream()
                .map(order -> order.isAscending() 
                    ? cb.asc(root.get(order.getProperty()))
                    : cb.desc(root.get(order.getProperty())))
                .toList();
            query.orderBy(orders);
        }
        
        // 分页
        TypedQuery<Order> typedQuery = entityManager.createQuery(query);
        typedQuery.setFirstResult((int) pageable.getOffset());
        typedQuery.setMaxResults(pageable.getPageSize());
        
        List<Order> results = typedQuery.getResultList();
        
        // 总数查询
        CriteriaQuery<Long> countQuery = cb.createQuery(Long.class);
        Root<Order> countRoot = countQuery.from(Order.class);
        countQuery.select(cb.count(countRoot));
        countQuery.where(predicates.toArray(new Predicate[0]));
        Long total = entityManager.createQuery(countQuery).getSingleResult();
        
        return new PageImpl<>(results, pageable, total);
    }
}
```

### 4.2 N+1 问题解决

```java
// 使用 @EntityGraph 解决 N+1
@EntityGraph(attributePaths = {"items", "customer"})
@Query("SELECT o FROM Order o WHERE o.id = :id")
Optional<Order> findByIdWithDetails(@Param("id") Long id);

// 使用 JOIN FETCH
@Query("SELECT DISTINCT o FROM Order o " +
       "LEFT JOIN FETCH o.items " +
       "LEFT JOIN FETCH o.customer " +
       "WHERE o.customerId = :customerId")
List<Order> findByCustomerIdWithDetails(@Param("customerId") Long customerId);

// 批量加载配置
@Entity
@BatchSize(size = 20)
public class Order {
    @OneToMany(mappedBy = "order")
    @BatchSize(size = 20)
    private List<OrderItem> items;
}
```

---

## 5. 缓存策略

### 5.1 Redis 缓存配置

```java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory connectionFactory) {
        RedisCacheConfiguration defaultConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(60))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()))
            .disableCachingNullValues();
        
        Map<String, RedisCacheConfiguration> cacheConfigurations = new HashMap<>();
        cacheConfigurations.put("orders", defaultConfig.entryTtl(Duration.ofMinutes(30)));
        cacheConfigurations.put("products", defaultConfig.entryTtl(Duration.ofHours(2)));
        cacheConfigurations.put("users", defaultConfig.entryTtl(Duration.ofMinutes(15)));
        
        return RedisCacheManager.builder(connectionFactory)
            .cacheDefaults(defaultConfig)
            .withInitialCacheConfigurations(cacheConfigurations)
            .build();
    }
}

// 缓存使用示例
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final OrderRepository orderRepository;
    
    @Cacheable(value = "orders", key = "#id", unless = "#result == null")
    public Optional<OrderDTO> findById(Long id) {
        return orderRepository.findById(id)
            .map(OrderMapper::toDTO);
    }
    
    @CachePut(value = "orders", key = "#result.id")
    public OrderDTO createOrder(CreateOrderRequest request) {
        // 创建订单逻辑
    }
    
    @CacheEvict(value = "orders", key = "#id")
    public void updateOrder(Long id, UpdateOrderRequest request) {
        // 更新订单逻辑
    }
    
    @CacheEvict(value = "orders", allEntries = true)
    public void clearOrderCache() {
        // 清除所有订单缓存
    }
}
```

### 5.2 缓存策略选择

```markdown
## 缓存策略指南

### Cache-Aside (旁路缓存) - 推荐
- 读: 先查缓存，未命中则查数据库并写入缓存
- 写: 先更新数据库，再删除缓存
- 适用: 读多写少场景

### Read-Through
- 读: 缓存层负责从数据库加载数据
- 适用: 需要统一缓存管理

### Write-Through
- 写: 同时写入缓存和数据库
- 适用: 数据一致性要求高

### Write-Behind (Write-Back)
- 写: 先写缓存，异步写数据库
- 适用: 写入性能要求高，可接受短暂不一致

### 缓存失效策略
- TTL (Time To Live): 设置过期时间
- LRU (Least Recently Used): 淘汰最近最少使用
- LFU (Least Frequently Used): 淘汰使用频率最低
```

---

## 6. 数据一致性

### 6.1 分布式事务处理

```java
// Saga 模式实现
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderSagaService {
    
    private final OrderRepository orderRepository;
    private final InventoryClient inventoryClient;
    private final PaymentClient paymentClient;
    
    @Transactional
    public OrderResult createOrder(CreateOrderCommand command) {
        Order order = null;
        boolean inventoryReserved = false;
        boolean paymentProcessed = false;
        
        try {
            // Step 1: 创建订单
            order = orderRepository.save(Order.create(command));
            
            // Step 2: 预留库存
            inventoryClient.reserveStock(order.getId(), command.getItems());
            inventoryReserved = true;
            
            // Step 3: 处理支付
            paymentClient.processPayment(order.getId(), command.getPaymentInfo());
            paymentProcessed = true;
            
            // Step 4: 确认订单
            order.confirm();
            orderRepository.save(order);
            
            return OrderResult.success(order);
            
        } catch (InventoryException e) {
            log.error("Inventory reservation failed", e);
            compensateOrder(order);
            throw e;
            
        } catch (PaymentException e) {
            log.error("Payment processing failed", e);
            if (inventoryReserved) {
                inventoryClient.releaseStock(order.getId());
            }
            compensateOrder(order);
            throw e;
            
        } catch (Exception e) {
            log.error("Order creation failed", e);
            if (paymentProcessed) {
                paymentClient.refund(order.getId());
            }
            if (inventoryReserved) {
                inventoryClient.releaseStock(order.getId());
            }
            compensateOrder(order);
            throw e;
        }
    }
    
    private void compensateOrder(Order order) {
        if (order != null && order.getId() != null) {
            order.cancel();
            orderRepository.save(order);
        }
    }
}
```

### 6.2 最终一致性 (Event Sourcing)

```java
// 事件存储
@Entity
@Table(name = "event_store")
public class StoredEvent {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String aggregateId;
    
    @Column(nullable = false)
    private String aggregateType;
    
    @Column(nullable = false)
    private String eventType;
    
    @Column(columnDefinition = "TEXT", nullable = false)
    private String payload;
    
    @Column(nullable = false)
    private Long version;
    
    @Column(nullable = false)
    private LocalDateTime occurredAt;
}

// 事件发布
@Component
@RequiredArgsConstructor
public class DomainEventPublisher {
    
    private final KafkaTemplate<String, DomainEvent> kafkaTemplate;
    private final StoredEventRepository eventRepository;
    
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void publishEvent(DomainEvent event) {
        // 存储事件
        StoredEvent storedEvent = StoredEvent.from(event);
        eventRepository.save(storedEvent);
        
        // 发布到 Kafka
        kafkaTemplate.send(event.getTopic(), event.getAggregateId(), event);
    }
}
```

---

## 7. AI 辅助数据库设计规则

```markdown
# Database Design Rules for AI

## Context
You are designing database schemas for enterprise Java microservices.

## Naming Conventions
- Tables: lowercase, underscore separated, plural (orders, order_items)
- Columns: lowercase, underscore separated (customer_id, created_at)
- Primary keys: id (BIGSERIAL)
- Foreign keys: referenced_table_id
- Indexes: idx_table_column
- Unique constraints: uk_table_column

## Required Fields
Every table MUST include:
- id: Primary key
- created_at: Creation timestamp
- updated_at: Last update timestamp
- version: Optimistic locking (if applicable)

## Best Practices
- Use appropriate data types (VARCHAR with length, DECIMAL with precision)
- Add indexes for frequently queried columns
- Add foreign key constraints
- Add comments for tables and columns
- Consider soft delete for important entities
- Use ENUM types as VARCHAR for flexibility

## Anti-Patterns to Avoid
- Storing JSON in relational columns (use proper normalization)
- Missing indexes on foreign keys
- Using TEXT for short strings
- Storing monetary values as FLOAT (use DECIMAL)
- Missing NOT NULL constraints where appropriate

## Example Output
When generating database schemas, include:
1. CREATE TABLE statements
2. Index definitions
3. Foreign key constraints
4. Column comments
5. Flyway migration script format
```
