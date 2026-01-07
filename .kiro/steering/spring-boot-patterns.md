---
inclusion: fileMatch
fileMatchPattern: "**/*.java"
---

# Spring Boot 开发模式规则

当编写 Java 代码时，遵循以下模式：

## Controller 模板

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
            .fromCurrentRequest().path("/{id}")
            .buildAndExpand(response.getId()).toUri();
        return ResponseEntity.created(location).body(response);
    }
}
```

## Service 模板

```java
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
@Slf4j
public class {Resource}Service {
    
    private final {Resource}Repository repository;
    private final {Resource}Mapper mapper;
    
    public Page<{Resource}Response> findAll(Pageable pageable) {
        return repository.findAll(pageable).map(mapper::toResponse);
    }
    
    @Transactional
    public {Resource}Response create(Create{Resource}Request request) {
        log.info("Creating {resource}: {}", request);
        {Resource} entity = mapper.toEntity(request);
        entity = repository.save(entity);
        return mapper.toResponse(entity);
    }
}
```

## Entity 模板

```java
@Entity
@Table(name = "{resources}")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class {Resource} {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;
    
    @Version
    private Long version = 0L;
}
```

## 异常处理

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        log.warn("Resource not found: {}", ex.getMessage());
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ErrorResponse.of("NOT_FOUND", ex.getMessage()));
    }
    
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<String> errors = ex.getBindingResult().getFieldErrors().stream()
            .map(e -> e.getField() + ": " + e.getDefaultMessage())
            .toList();
        return ResponseEntity.badRequest()
            .body(ErrorResponse.of("VALIDATION_ERROR", "Validation failed", errors));
    }
}
```

## 禁止事项 (阿里巴巴 P3C 规范)

- ❌ 禁止使用 @Autowired 字段注入，必须使用构造器注入
- ❌ 禁止在 Controller 中写业务逻辑
- ❌ 禁止直接返回 Entity，必须使用 DTO
- ❌ 禁止在日志中打印敏感信息
- ❌ 禁止使用 SELECT * 查询
- ❌ 禁止使用 Executors 创建线程池，必须使用 ThreadPoolExecutor
- ❌ 禁止在 foreach 循环里进行元素的 remove/add 操作
- ❌ 禁止使用过时的类或方法 (@Deprecated)
- ❌ 禁止覆写方法不加 @Override 注解
- ❌ 禁止使用 == 比较包装类对象，必须使用 equals
- ❌ 禁止 switch 语句缺少 default 分支
- ❌ 禁止 if/else/for/while 语句不使用大括号
