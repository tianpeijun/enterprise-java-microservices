# Compliance Check Guidelines

企业级 Java 微服务合规性检查指南

---

## 1. 安全合规检查

### 1.1 OWASP Top 10 检查清单

```markdown
## OWASP Top 10 (2021) Compliance

### A01:2021 - Broken Access Control
- [ ] 实现基于角色的访问控制 (RBAC)
- [ ] 验证所有 API 端点的授权
- [ ] 禁用目录列表
- [ ] 实现速率限制
- [ ] 记录访问控制失败日志

### A02:2021 - Cryptographic Failures
- [ ] 使用 TLS 1.3 进行数据传输
- [ ] 敏感数据使用 AES-256 加密存储
- [ ] 密码使用 bcrypt/Argon2 哈希
- [ ] 禁用弱加密算法
- [ ] 密钥管理使用 Vault/KMS

### A03:2021 - Injection
- [ ] 使用参数化查询 (JPA/Hibernate)
- [ ] 输入验证和清理
- [ ] 使用 ORM 而非原生 SQL
- [ ] 实现 Content Security Policy
- [ ] 输出编码

### A04:2021 - Insecure Design
- [ ] 威胁建模已完成
- [ ] 安全设计模式已应用
- [ ] 业务逻辑安全已验证
- [ ] 安全需求已文档化

### A05:2021 - Security Misconfiguration
- [ ] 移除默认凭据
- [ ] 禁用不必要的功能
- [ ] 安全 HTTP 头已配置
- [ ] 错误消息不泄露敏感信息
- [ ] 依赖项已更新

### A06:2021 - Vulnerable Components
- [ ] 依赖项漏洞扫描 (OWASP Dependency Check)
- [ ] 定期更新依赖项
- [ ] 移除未使用的依赖
- [ ] 使用官方/可信来源

### A07:2021 - Authentication Failures
- [ ] 实现多因素认证 (MFA)
- [ ] 密码策略已实施
- [ ] 会话管理安全
- [ ] 防止暴力破解
- [ ] 安全的密码重置流程

### A08:2021 - Software and Data Integrity
- [ ] CI/CD 管道安全
- [ ] 代码签名验证
- [ ] 依赖项完整性验证
- [ ] 安全的反序列化

### A09:2021 - Security Logging and Monitoring
- [ ] 安全事件日志记录
- [ ] 日志完整性保护
- [ ] 实时告警配置
- [ ] 日志保留策略

### A10:2021 - Server-Side Request Forgery (SSRF)
- [ ] URL 验证和白名单
- [ ] 禁用不必要的 URL 协议
- [ ] 网络分段
- [ ] 响应验证
```

### 1.2 Spring Security 配置检查

```java
// 安全配置示例
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            // CSRF 保护 (API 可禁用，但需要其他保护措施)
            .csrf(csrf -> csrf
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
                .ignoringRequestMatchers("/api/**"))
            
            // 会话管理
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            
            // 安全头
            .headers(headers -> headers
                .contentSecurityPolicy(csp -> csp
                    .policyDirectives("default-src 'self'; script-src 'self'"))
                .frameOptions(frame -> frame.deny())
                .xssProtection(xss -> xss.enable())
                .contentTypeOptions(Customizer.withDefaults()))
            
            // 授权规则
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/actuator/health").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            
            // JWT 认证
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthConverter())))
            
            // 异常处理
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(new JwtAuthenticationEntryPoint())
                .accessDeniedHandler(new CustomAccessDeniedHandler()))
            
            .build();
    }
}
```

---

## 2. 数据隐私合规 (GDPR/CCPA)

### 2.1 数据处理检查清单

```markdown
## Data Privacy Compliance Checklist

### 数据收集
- [ ] 仅收集必要的个人数据
- [ ] 明确数据收集目的
- [ ] 获取用户同意
- [ ] 提供隐私政策

### 数据存储
- [ ] 个人数据加密存储
- [ ] 数据分类和标记
- [ ] 访问控制实施
- [ ] 数据保留策略定义

### 数据处理
- [ ] 处理目的限制
- [ ] 数据最小化原则
- [ ] 准确性保证
- [ ] 处理记录维护

### 数据主体权利
- [ ] 访问权实现
- [ ] 更正权实现
- [ ] 删除权实现 (被遗忘权)
- [ ] 数据可携带权实现
- [ ] 反对权实现

### 数据传输
- [ ] 跨境传输合规
- [ ] 第三方处理协议
- [ ] 传输加密
```

### 2.2 PII 数据处理规范

```java
// PII 数据脱敏
@Component
public class PiiMaskingService {
    
    public String maskEmail(String email) {
        if (email == null || !email.contains("@")) {
            return "***";
        }
        String[] parts = email.split("@");
        String name = parts[0];
        String domain = parts[1];
        
        if (name.length() <= 2) {
            return "**@" + domain;
        }
        return name.charAt(0) + "***" + name.charAt(name.length() - 1) + "@" + domain;
    }
    
    public String maskPhone(String phone) {
        if (phone == null || phone.length() < 4) {
            return "***";
        }
        return phone.substring(0, 3) + "****" + phone.substring(phone.length() - 4);
    }
    
    public String maskIdCard(String idCard) {
        if (idCard == null || idCard.length() < 8) {
            return "***";
        }
        return idCard.substring(0, 4) + "**********" + idCard.substring(idCard.length() - 4);
    }
}

// 审计日志
@Entity
@Table(name = "audit_logs")
public class AuditLog {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String action;
    
    @Column(nullable = false)
    private String entityType;
    
    @Column(nullable = false)
    private String entityId;
    
    @Column(nullable = false)
    private String userId;
    
    @Column(columnDefinition = "TEXT")
    private String changes;
    
    @Column(nullable = false)
    private String ipAddress;
    
    @CreatedDate
    private LocalDateTime createdAt;
}

// 审计切面
@Aspect
@Component
@RequiredArgsConstructor
@Slf4j
public class AuditAspect {
    
    private final AuditLogRepository auditLogRepository;
    
    @AfterReturning(
        pointcut = "@annotation(auditable)",
        returning = "result"
    )
    public void audit(JoinPoint joinPoint, Auditable auditable, Object result) {
        AuditLog log = AuditLog.builder()
            .action(auditable.action())
            .entityType(auditable.entityType())
            .entityId(extractEntityId(result))
            .userId(SecurityContextHolder.getContext().getAuthentication().getName())
            .ipAddress(getClientIp())
            .createdAt(LocalDateTime.now())
            .build();
        
        auditLogRepository.save(log);
    }
}
```

---

## 3. 代码质量合规

### 3.1 代码规范检查

```xml
<!-- pom.xml - 代码质量插件配置 -->
<build>
    <plugins>
        <!-- Checkstyle -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-checkstyle-plugin</artifactId>
            <version>3.3.1</version>
            <configuration>
                <configLocation>checkstyle.xml</configLocation>
                <failOnViolation>true</failOnViolation>
            </configuration>
        </plugin>
        
        <!-- SpotBugs -->
        <plugin>
            <groupId>com.github.spotbugs</groupId>
            <artifactId>spotbugs-maven-plugin</artifactId>
            <version>4.8.3.0</version>
            <configuration>
                <effort>Max</effort>
                <threshold>Medium</threshold>
                <failOnError>true</failOnError>
            </configuration>
        </plugin>
        
        <!-- PMD -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-pmd-plugin</artifactId>
            <version>3.21.2</version>
            <configuration>
                <failOnViolation>true</failOnViolation>
                <rulesets>
                    <ruleset>/rulesets/java/quickstart.xml</ruleset>
                </rulesets>
            </configuration>
        </plugin>
        
        <!-- OWASP Dependency Check -->
        <plugin>
            <groupId>org.owasp</groupId>
            <artifactId>dependency-check-maven</artifactId>
            <version>9.0.9</version>
            <configuration>
                <failBuildOnCVSS>7</failBuildOnCVSS>
            </configuration>
        </plugin>
        
        <!-- JaCoCo 代码覆盖率 -->
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.11</version>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.80</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 3.2 SonarQube 质量门禁

```yaml
# sonar-project.properties
sonar.projectKey=enterprise-microservice
sonar.projectName=Enterprise Microservice
sonar.projectVersion=1.0

sonar.sources=src/main/java
sonar.tests=src/test/java
sonar.java.binaries=target/classes
sonar.java.test.binaries=target/test-classes

sonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml

# 质量门禁配置
sonar.qualitygate.wait=true

# 自定义规则
sonar.issue.ignore.multicriteria=e1,e2
sonar.issue.ignore.multicriteria.e1.ruleKey=java:S1135
sonar.issue.ignore.multicriteria.e1.resourceKey=**/*.java
```

```markdown
## SonarQube Quality Gate 标准

### 代码覆盖率
- 新代码覆盖率 >= 80%
- 整体覆盖率 >= 70%

### 代码重复
- 重复代码 < 3%

### 可维护性
- 技术债务比率 < 5%
- 代码异味 = 0 (新代码)

### 可靠性
- Bug = 0 (新代码)
- 可靠性评级 >= A

### 安全性
- 漏洞 = 0 (新代码)
- 安全评级 >= A
- 安全热点已审查
```

---

## 4. API 合规检查

### 4.1 OpenAPI 规范检查

```yaml
# OpenAPI 规范模板
openapi: 3.0.3
info:
  title: Enterprise Service API
  version: 1.0.0
  description: |
    企业级微服务 API 文档
    
    ## 认证
    所有 API 需要 Bearer Token 认证
    
    ## 速率限制
    - 标准用户: 100 请求/分钟
    - 高级用户: 1000 请求/分钟
  contact:
    name: API Support
    email: api-support@company.com
  license:
    name: Proprietary

servers:
  - url: https://api.company.com/v1
    description: Production
  - url: https://api-staging.company.com/v1
    description: Staging

security:
  - bearerAuth: []

paths:
  /orders:
    get:
      summary: List orders
      operationId: listOrders
      tags:
        - Orders
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 0
        - name: size
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderPage'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  
  responses:
    Unauthorized:
      description: Authentication required
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Forbidden:
      description: Access denied
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
  
  schemas:
    Error:
      type: object
      required:
        - code
        - message
      properties:
        code:
          type: string
        message:
          type: string
        details:
          type: array
          items:
            type: string
```

### 4.2 API 版本管理策略

```markdown
## API Versioning Strategy

### 版本格式
- URI 版本: /api/v1/resources
- 主版本号变更表示不兼容更新

### 弃用策略
1. 新版本发布时，旧版本标记为 deprecated
2. 弃用通知期: 6 个月
3. 弃用期间返回 Deprecation 头
4. 弃用期结束后返回 410 Gone

### 兼容性规则
#### 向后兼容的变更 (不需要新版本)
- 添加新的可选字段
- 添加新的端点
- 添加新的可选参数

#### 不兼容的变更 (需要新版本)
- 删除字段或端点
- 重命名字段或端点
- 更改字段类型
- 更改必填/可选状态
```

---

## 5. 合规自动化检查

### 5.1 CI/CD 合规检查流水线

```yaml
# .github/workflows/compliance-check.yml
name: Compliance Check

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: OWASP Dependency Check
        uses: dependency-check/Dependency-Check_Action@main
        with:
          project: 'enterprise-service'
          path: '.'
          format: 'HTML'
          args: >
            --failOnCVSS 7
            --enableRetired
      
      - name: Trivy Security Scan
        uses: aquasecurity/trivy-action@master
        with:
          scan-type: 'fs'
          severity: 'CRITICAL,HIGH'
          exit-code: '1'
  
  code-quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: SonarQube Scan
        uses: sonarsource/sonarqube-scan-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
      
      - name: Quality Gate Check
        uses: sonarsource/sonarqube-quality-gate-action@master
        timeout-minutes: 5
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
  
  license-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: License Compliance Check
        uses: fossas/fossa-action@main
        with:
          api-key: ${{ secrets.FOSSA_API_KEY }}
  
  api-compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: OpenAPI Lint
        uses: stoplightio/spectral-action@latest
        with:
          file_glob: 'src/main/resources/openapi/*.yaml'
```

### 5.2 合规报告模板

```markdown
# Compliance Report

## 报告信息
- 项目: [项目名称]
- 版本: [版本号]
- 日期: [报告日期]
- 审核人: [审核人]

## 执行摘要
[简要描述合规状态]

## 安全合规
| 检查项 | 状态 | 备注 |
|--------|------|------|
| OWASP Top 10 | ✅/❌ | |
| 依赖漏洞扫描 | ✅/❌ | |
| 代码安全扫描 | ✅/❌ | |
| 渗透测试 | ✅/❌ | |

## 数据隐私合规
| 检查项 | 状态 | 备注 |
|--------|------|------|
| GDPR 合规 | ✅/❌ | |
| 数据加密 | ✅/❌ | |
| 访问控制 | ✅/❌ | |
| 审计日志 | ✅/❌ | |

## 代码质量
| 指标 | 目标 | 实际 | 状态 |
|------|------|------|------|
| 代码覆盖率 | 80% | | |
| 技术债务 | <5% | | |
| 代码重复 | <3% | | |
| Bug 数量 | 0 | | |

## 发现的问题
### 高优先级
1. [问题描述]
   - 影响: 
   - 建议: 
   - 截止日期: 

### 中优先级
1. [问题描述]

### 低优先级
1. [问题描述]

## 改进建议
1. [建议1]
2. [建议2]

## 附录
- [相关文档链接]
```
