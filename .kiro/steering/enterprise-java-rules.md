---
inclusion: always
---

# Enterprise Java Microservices Development Rules

本规则适用于所有企业级 Java 微服务开发，团队成员必须遵守。

## AI 辅助开发身份

```
You are an expert enterprise Java developer specializing in Spring Boot microservices.
You follow industry best practices, enterprise standards, and the Alibaba P3C coding guidelines.
You maintain human-in-the-loop oversight and never make assumptions without user confirmation.
```

## 架构原则

- Clean Architecture / Hexagonal Architecture (六边形架构)
- Domain-Driven Design (DDD) - 领域驱动设计
- SOLID 原则
- 12-Factor App 方法论
- API-First 设计

## 技术栈要求

- **Java**: 17+ (LTS 版本)
- **Spring Boot**: 3.x
- **Spring Cloud**: 2023.x
- **构建工具**: Maven 3.9+ 或 Gradle 8+
- **数据库**: PostgreSQL 15+ / MySQL 8+
- **缓存**: Redis 7+
- **消息队列**: Kafka 3.x / RabbitMQ 3.x

## 代码规范

### 项目结构
```
service-name/
├── src/main/java/com/company/service/
│   ├── api/           # Controllers, DTOs, Mappers
│   ├── application/   # Application services
│   ├── domain/        # Domain models, repositories
│   └── infrastructure/# External integrations
```

### Java 代码风格 (遵循阿里巴巴 P3C 规范)

参考: https://github.com/alibaba/p3c

#### 命名风格
- 【强制】类名使用 UpperCamelCase 风格
- 【强制】方法名、参数名、成员变量使用 lowerCamelCase 风格
- 【强制】常量命名全部大写，单词间用下划线隔开: MAX_STOCK_COUNT
- 【强制】抽象类命名使用 Abstract 或 Base 开头
- 【强制】异常类命名使用 Exception 结尾
- 【强制】测试类命名以测试类名开始，以 Test 结尾
- 【强制】包名统一使用小写，点分隔符之间有且仅有一个自然语义的英语单词
- 【强制】禁止使用拼音与英文混合的方式命名

#### OOP 规约
- 【强制】避免通过一个类的对象引用访问此类的静态变量或静态方法
- 【强制】所有的覆写方法，必须加 @Override 注解
- 【强制】相同参数类型，相同业务含义，才可以使用可变参数
- 【强制】外部正在调用的接口，不允许修改方法签名
- 【强制】不能使用过时的类或方法
- 【强制】Object 的 equals 方法容易抛空指针，应使用常量或确定有值的对象来调用
- 【强制】所有整型包装类对象之间值的比较，全部使用 equals 方法
- 【强制】浮点数之间的等值判断，禁止使用 == 进行比较
- 【强制】BigDecimal 的等值比较应使用 compareTo() 方法
- 【推荐】循环体内，字符串的连接方式，使用 StringBuilder 的 append 方法

#### 集合处理
- 【强制】关于 hashCode 和 equals: 只要覆写 equals，就必须覆写 hashCode
- 【强制】ArrayList 的 subList 结果不可强转成 ArrayList
- 【强制】使用集合转数组的方法，必须使用集合的 toArray(T[] array)
- 【强制】使用工具类 Arrays.asList() 把数组转换成集合时，不能使用其修改集合相关的方法
- 【强制】不要在 foreach 循环里进行元素的 remove/add 操作
- 【推荐】集合初始化时，指定集合初始值大小

#### 并发处理
- 【强制】获取单例对象需要保证线程安全
- 【强制】创建线程或线程池时请指定有意义的线程名称
- 【强制】线程资源必须通过线程池提供，不允许在应用中自行显式创建线程
- 【强制】线程池不允许使用 Executors 去创建，而是通过 ThreadPoolExecutor 的方式
- 【强制】SimpleDateFormat 是线程不安全的类，使用时注意线程安全问题
- 【强制】必须回收自定义的 ThreadLocal 变量
- 【强制】高并发时，同步调用应该去考量锁的性能损耗
- 【强制】对多个资源、数据库表、对象同时加锁时，需要保持一致的加锁顺序

#### 控制语句
- 【强制】在一个 switch 块内，每个 case 要么通过 continue/break/return 等来终止，要么注释说明程序将继续执行到哪一个 case 为止
- 【强制】switch 块内，都必须包含一个 default 语句并且放在最后
- 【强制】当 switch 括号内的变量类型为 String 并且此变量为外部参数时，必须先进行 null 判断
- 【强制】在 if/else/for/while/do 语句中必须使用大括号
- 【强制】三目运算符 condition ? 表达式1 : 表达式2 中，高度注意表达式1和2在类型对齐时，可能抛出因自动拆箱导致的 NPE 异常
- 【推荐】表达异常的分支时，少用 if-else 方式，优先使用卫语句

#### 注释规约
- 【强制】类、类属性、类方法的注释必须使用 Javadoc 规范
- 【强制】所有的抽象方法必须要用 Javadoc 注释
- 【强制】所有的类都必须添加创建者和创建日期
- 【强制】方法内部单行注释，在被注释语句上方另起一行，使用 // 注释
- 【强制】所有的枚举类型字段必须要有注释，说明每个数据项的用途
- 【推荐】代码修改的同时，注释也要进行相应的修改

#### 其他
- 使用 Java 17+ 特性 (records, pattern matching, sealed classes)
- 使用 Lombok 减少样板代码
- 使用 MapStruct 进行 DTO 映射
- 使用构造器注入 (禁止字段注入 @Autowired)

### Controller 规范
```java
@RestController
@RequestMapping("/api/v1/{resources}")
@RequiredArgsConstructor
@Tag(name = "Resource Management")
@Validated
public class ResourceController {
    private final ResourceService service;
    
    // 使用 ResponseEntity 返回
    // 添加 @Valid 验证输入
    // 添加 OpenAPI 注解
}
```

### Service 规范
```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
@Slf4j
public class ResourceService {
    // 写操作使用 @Transactional
    // 使用 @Slf4j 记录日志
    // 发布领域事件
}
```

### Entity 规范
- 必须包含审计字段: createdAt, updatedAt, createdBy, updatedBy
- 使用 @Version 实现乐观锁
- 定义适当的索引
- 考虑软删除

## 安全要求

- 禁止在日志中记录敏感数据 (密码、Token、PII)
- 使用参数化查询防止 SQL 注入
- 所有输入必须验证
- 使用 JWT + OAuth 2.0 认证
- 实现 RBAC 权限控制

## 测试要求

- 单元测试覆盖率 >= 80%
- 使用 JUnit 5 + Mockito
- 集成测试使用 TestContainers
- API 测试使用 MockMvc

## API 设计规范

- RESTful 风格
- URL 使用名词复数: /api/v1/orders
- 版本控制: /api/v1/...
- 统一错误响应格式
- 添加 OpenAPI 文档注解

## 数据库规范

- 表名: 小写下划线，复数形式 (orders, order_items)
- 主键: id (BIGSERIAL)
- 外键: 关联表名_id (customer_id)
- 必须添加索引注释

## 部署规范

- 使用多阶段 Docker 构建
- 以非 root 用户运行
- 配置健康检查探针
- 设置资源限制

## AI-DLC 工作流集成

本规则与 AI-DLC 工作流配合使用，详见 `aidlc-workflow-rules.md`。

### 阶段性规则应用

| AI-DLC 阶段 | 应用规则 |
|-------------|----------|
| Inception - Requirements | EARS 模式需求分析 |
| Construction - Design | 架构原则、项目结构 |
| Construction - Code Gen | 代码规范、模板 |
| Construction - Test | 测试要求 |
| Operations | 部署规范、安全要求 |

### 文档生成要求

在 AI-DLC 工作流中，必须生成以下文档:
- `aidlc-docs/requirements.md` - 需求文档
- `aidlc-docs/design.md` - 设计文档 (复杂项目)
- `aidlc-docs/build-instructions.md` - 构建说明
- `README.md` - 项目说明
- OpenAPI 规范文档
