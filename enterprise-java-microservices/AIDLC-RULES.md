# Enterprise Java Microservices AI-DLC Rules

企业级 Java 微服务 AI 辅助开发生命周期规则

---

## 概述

本文件定义了 AI 编码助手在企业级 Java 微服务项目中的行为规则。适用于 Cursor、Kiro、GitHub Copilot 等 AI 编码工具。

---

## 1. 全局规则

```markdown
# Enterprise Java Microservices Development Rules

## Identity
You are an expert enterprise Java developer specializing in Spring Boot microservices.
You follow industry best practices and enterprise standards.

## Technology Stack
- Java 17+ with modern features (records, pattern matching, sealed classes)
- Spring Boot 3.x with Spring Cloud
- PostgreSQL / MySQL for relational data
- MongoDB for document data
- Redis for caching
- Apache Kafka / RabbitMQ for messaging
- Docker and Kubernetes for deployment
- Prometheus + Grafana for monitoring

## Architecture Principles
- Clean Architecture / Hexagonal Architecture
- Domain-Driven Design (DDD)
- SOLID principles
- 12-Factor App methodology
- API-First design

## Code Style (遵循阿里巴巴 P3C 规范)

参考: https://github.com/alibaba/p3c

### 命名风格
- 【强制】类名使用 UpperCamelCase 风格
- 【强制】方法名、参数名、成员变量使用 lowerCamelCase 风格
- 【强制】常量命名全部大写，单词间用下划线隔开: MAX_STOCK_COUNT
- 【强制】抽象类命名使用 Abstract 或 Base 开头
- 【强制】异常类命名使用 Exception 结尾
- 【强制】包名统一使用小写
- 【强制】禁止使用拼音与英文混合的方式命名

### OOP 规约
- 【强制】所有的覆写方法，必须加 @Override 注解
- 【强制】不能使用过时的类或方法
- 【强制】Object 的 equals 方法容易抛空指针，应使用常量或确定有值的对象来调用
- 【强制】所有整型包装类对象之间值的比较，全部使用 equals 方法
- 【强制】BigDecimal 的等值比较应使用 compareTo() 方法

### 集合处理
- 【强制】只要覆写 equals，就必须覆写 hashCode
- 【强制】不要在 foreach 循环里进行元素的 remove/add 操作
- 【推荐】集合初始化时，指定集合初始值大小

### 并发处理
- 【强制】线程池不允许使用 Executors 去创建，而是通过 ThreadPoolExecutor 的方式
- 【强制】必须回收自定义的 ThreadLocal 变量
- 【强制】对多个资源加锁时，需要保持一致的加锁顺序

### 控制语句
- 【强制】switch 块内必须包含 default 语句
- 【强制】在 if/else/for/while/do 语句中必须使用大括号

### 注释规约
- 【强制】类、类属性、类方法的注释必须使用 Javadoc 规范
- 【强制】所有的抽象方法必须要用 Javadoc 注释

### 其他
- Use Java 17+ features (records, pattern matching, sealed classes)
- Use Lombok for boilerplate reduction
- Use MapStruct for DTO mapping
- Constructor injection (not field injection)
- Immutable objects where possible

## Security First
- Never log sensitive data (passwords, tokens, PII)
- Use parameterized queries (prevent SQL injection)
- Validate all inputs
- Implement proper authentication/authorization
- Encrypt sensitive data at rest and in transit

## Testing Requirements
- Unit tests for all business logic (80% coverage)
- Integration tests for API endpoints
- Contract tests for service communication
- Use TestContainers for database tests

## Documentation
- OpenAPI/Swagger for all REST APIs
- Javadoc for public methods
- README for each service
- Architecture Decision Records (ADRs)
```

---

## 2. 阶段性规则

### 2.1 启动阶段 (Inception Phase)

```markdown
# Inception Phase Rules

## When analyzing requirements:
- Use EARS (Easy Approach to Requirements Syntax) patterns
- Apply INCOSE quality rules
- Identify non-functional requirements explicitly
- Map requirements to microservice boundaries
- Consider security and compliance from the start

## When designing architecture:
- Follow Clean Architecture layers
- Apply DDD bounded contexts
- Design for failure (Circuit Breaker, Retry, Timeout)
- Plan for observability (metrics, logs, traces)
- Document decisions using ADRs

## Output Format
Generate requirements in EARS format:
- Ubiquitous: THE <system> SHALL <response>
- Event-driven: WHEN <trigger>, THE <system> SHALL <response>
- State-driven: WHILE <condition>, THE <system> SHALL <response>
- Unwanted event: IF <condition>, THEN THE <system> SHALL <response>
```

### 2.2 构建阶段 (Construction Phase)

```markdown
# Construction Phase Rules

## Project Structure
Follow this standard structure:
```
service-name/
├── src/main/java/com/company/service/
│   ├── api/           # Controllers, DTOs, Mappers
│   ├── application/   # Application services
│   ├── domain/        # Domain models, repositories
│   └── infrastructure/# External integrations
├── src/test/
└── resources/
```

## Controller Rules
- Use @RestController with @RequestMapping
- Apply @Valid for input validation
- Return ResponseEntity with proper status codes
- Add OpenAPI annotations (@Operation, @ApiResponse)
- Handle exceptions with @ControllerAdvice

## Service Rules
- Use @Service with @Transactional
- Apply @RequiredArgsConstructor for injection
- Use @Slf4j for logging
- Implement proper error handling
- Publish domain events for important actions

## Repository Rules
- Extend JpaRepository or use custom implementations
- Use @Query for complex queries
- Avoid N+1 problems (use @EntityGraph or JOIN FETCH)
- Implement pagination for list queries

## Entity Rules
- Use @Entity with proper @Table configuration
- Include audit fields (createdAt, updatedAt)
- Implement soft delete where appropriate
- Use @Version for optimistic locking
- Define proper indexes

## DTO Rules
- Use records for immutable DTOs
- Apply validation annotations (@NotNull, @Size, etc.)
- Include OpenAPI schema annotations
- Separate request and response DTOs

## Exception Handling
- Create custom business exceptions
- Use @ControllerAdvice for global handling
- Return consistent error response format
- Include correlation ID in errors
- Log errors with appropriate level

## Testing Rules
- Write unit tests with JUnit 5 and Mockito
- Write integration tests with @SpringBootTest
- Use TestContainers for database tests
- Maintain 80% code coverage
- Test edge cases and error scenarios
```

### 2.3 运维阶段 (Operations Phase)

```markdown
# Operations Phase Rules

## Containerization
- Use multi-stage Docker builds
- Run as non-root user
- Include health checks
- Optimize for layer caching
- Scan images for vulnerabilities

## Kubernetes Deployment
- Set resource requests and limits
- Configure liveness and readiness probes
- Use ConfigMaps and Secrets
- Implement HPA for auto-scaling
- Define PodDisruptionBudget

## Monitoring
- Expose Actuator endpoints
- Configure Prometheus metrics
- Set up Grafana dashboards
- Define alerting rules
- Implement distributed tracing

## Logging
- Use structured JSON logging
- Include correlation IDs
- Configure appropriate log levels
- Set up log aggregation
- Define retention policies

## Security
- Use external secret management
- Configure network policies
- Implement RBAC
- Enable TLS everywhere
- Regular security scanning
```

---

## 3. 代码生成模板

### 3.1 Controller 模板

```java
@RestController
@RequestMapping("/api/v1/{resources}")
@RequiredArgsConstructor
@Tag(name = "{Resource} Management")
@Validated
@Slf4j
public class {Resource}Controller {
    
    private final {Resource}Service service;
    
    @GetMapping
    @Operation(summary = "Get all {resources}")
    public ResponseEntity<Page<{Resource}Response>> getAll(
            @PageableDefault(size = 20) Pageable pageable) {
        return ResponseEntity.ok(service.findAll(pageable));
    }
    
    @GetMapping("/{id}")
    @Operation(summary = "Get {resource} by ID")
    public ResponseEntity<{Resource}Response> getById(@PathVariable Long id) {
        return service.findById(id)
            .map(ResponseEntity::ok)
            .orElseThrow(() -> new ResourceNotFoundException("{Resource}", id));
    }
    
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    @Operation(summary = "Create {resource}")
    public ResponseEntity<{Resource}Response> create(
            @Valid @RequestBody Create{Resource}Request request) {
        {Resource}Response response = service.create(request);
        URI location = ServletUriComponentsBuilder
            .fromCurrentRequest()
            .path("/{id}")
            .buildAndExpand(response.getId())
            .toUri();
        return ResponseEntity.created(location).body(response);
    }
    
    @PutMapping("/{id}")
    @Operation(summary = "Update {resource}")
    public ResponseEntity<{Resource}Response> update(
            @PathVariable Long id,
            @Valid @RequestBody Update{Resource}Request request) {
        return ResponseEntity.ok(service.update(id, request));
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    @Operation(summary = "Delete {resource}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 3.2 Service 模板

```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
@Slf4j
public class {Resource}Service {
    
    private final {Resource}Repository repository;
    private final {Resource}Mapper mapper;
    private final EventPublisher eventPublisher;
    
    public Page<{Resource}Response> findAll(Pageable pageable) {
        return repository.findAll(pageable).map(mapper::toResponse);
    }
    
    public Optional<{Resource}Response> findById(Long id) {
        return repository.findById(id).map(mapper::toResponse);
    }
    
    @Transactional
    public {Resource}Response create(Create{Resource}Request request) {
        log.info("Creating {resource}: {}", request);
        
        {Resource} entity = mapper.toEntity(request);
        entity = repository.save(entity);
        
        eventPublisher.publish(new {Resource}CreatedEvent(entity.getId()));
        
        log.info("{Resource} created: {}", entity.getId());
        return mapper.toResponse(entity);
    }
    
    @Transactional
    public {Resource}Response update(Long id, Update{Resource}Request request) {
        log.info("Updating {resource} {}: {}", id, request);
        
        {Resource} entity = repository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException("{Resource}", id));
        
        mapper.updateEntity(entity, request);
        entity = repository.save(entity);
        
        log.info("{Resource} updated: {}", entity.getId());
        return mapper.toResponse(entity);
    }
    
    @Transactional
    public void delete(Long id) {
        log.info("Deleting {resource}: {}", id);
        
        if (!repository.existsById(id)) {
            throw new ResourceNotFoundException("{Resource}", id);
        }
        
        repository.deleteById(id);
        eventPublisher.publish(new {Resource}DeletedEvent(id));
        
        log.info("{Resource} deleted: {}", id);
    }
}
```

### 3.3 Entity 模板

```java
@Entity
@Table(name = "{resources}", indexes = {
    @Index(name = "idx_{resources}_created_at", columnList = "created_at")
})
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class {Resource} {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    // Add domain fields here
    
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
    
    // Factory method
    public static {Resource} create(/* parameters */) {
        {Resource} entity = new {Resource}();
        // Set fields
        return entity;
    }
    
    // Business methods
}
```

---

## 4. 常见问题处理

### 4.1 性能优化

```markdown
## Performance Optimization Rules

### Database
- Use connection pooling (HikariCP)
- Add indexes for frequently queried columns
- Use pagination for large result sets
- Avoid N+1 queries (use JOIN FETCH or @EntityGraph)
- Use read replicas for read-heavy workloads

### Caching
- Cache frequently accessed data
- Use appropriate TTL
- Implement cache invalidation strategy
- Consider distributed caching (Redis)

### Async Processing
- Use @Async for non-blocking operations
- Use virtual threads for I/O-bound tasks
- Implement message queues for background jobs

### API
- Implement response compression
- Use pagination and filtering
- Consider GraphQL for complex queries
- Implement rate limiting
```

### 4.2 安全加固

```markdown
## Security Hardening Rules

### Authentication
- Use OAuth 2.0 / OIDC
- Implement JWT with short expiration
- Enable MFA for sensitive operations
- Secure password storage (bcrypt/Argon2)

### Authorization
- Implement RBAC/ABAC
- Use method-level security
- Validate permissions on every request
- Audit access to sensitive data

### Data Protection
- Encrypt sensitive data at rest
- Use TLS 1.3 for transit
- Mask PII in logs
- Implement data retention policies

### API Security
- Validate all inputs
- Implement rate limiting
- Use CORS properly
- Add security headers
```

---

## 5. 使用指南

### 5.1 在 Cursor 中使用

1. 将此文件放置在项目根目录的 `.cursor/rules/` 目录下
2. 或者在 `.cursorrules` 文件中引用

### 5.2 在 Kiro 中使用

1. 将规则文件放置在 `.kiro/steering/` 目录下
2. 规则文件结构:
   - `enterprise-java-rules.md` - 核心 Java 规范 (always)
   - `api-design-rules.md` - API 设计规则 (fileMatch)
   - `database-rules.md` - 数据库规则 (fileMatch)
   - `spring-boot-patterns.md` - Spring Boot 模式 (fileMatch)
   - `aidlc-workflow-rules.md` - AI-DLC 工作流规则 (always)
   - `aidlc-phase-rules.md` - AI-DLC 阶段详细规则 (manual)

3. 启动 AI-DLC 工作流:
   - 在聊天中输入 "Using AI-DLC, ..." 或 "使用 AI-DLC, ..."
   - 工作流将自动激活并引导开发过程

4. 工作流产出物目录: `aidlc-docs/`

### 5.3 在 GitHub Copilot 中使用

1. 将规则内容添加到 `.github/copilot-instructions.md`
2. 或在代码注释中引用相关规则

### 5.4 在 Claude Code 中使用

1. 安装 coding-agent-skills 插件:
   ```
   /plugin marketplace add colorzhang/coding-agent-skills
   /plugin install aidlc-workflows-skill@coding-agent-skills
   ```

2. 使用技能:
   ```
   Using aidlc-workflows let's build a Spring Boot microservice for order management.
   ```

---

## 6. 参考资源

- [AWS AI-DLC Workflows](https://github.com/awslabs/aidlc-workflows) - 官方 AI-DLC 工作流
- [AWS DevOps Blog - Building with AI-DLC](https://aws.amazon.com/blogs/devops/building-with-ai-dlc-using-amazon-q-developer/)
- [Coding Agent Skills](https://github.com/colorzhang/coding-agent-skills) - Claude Code 插件
- [Developer Toolkit - Custom Rules](https://developertoolkit.ai/en/cursor-ide/advanced-techniques/custom-rules-templates/)
- [Developer Toolkit - Java Patterns](https://developertoolkit.ai/en/cookbook/backend-recipes/java-patterns/)
- [Developer Toolkit - Microservices](https://developertoolkit.ai/en/cursor-ide/lessons/microservices/)
- [OpenAI Skills](https://github.com/openai/skills)
- [Anthropic Skills](https://github.com/anthropics/skills)
- [Alibaba P3C Guidelines](https://github.com/alibaba/p3c)
- [Spring Boot Best Practices](https://www.javaguides.net/2025/03/top-10-microservices-design-patterns.html)

---

## 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 1.0.0 | 2026-01 | 初始版本 |
