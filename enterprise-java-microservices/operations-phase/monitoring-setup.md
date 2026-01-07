# Monitoring Setup Guide

企业级 Java 微服务监控配置指南

---

## 1. 可观测性三支柱

### 1.1 概述

```markdown
## 可观测性架构

### Metrics (指标)
- 数值型时序数据
- 用于告警和仪表盘
- 工具: Prometheus + Grafana

### Logs (日志)
- 事件记录
- 用于调试和审计
- 工具: ELK Stack / Loki

### Traces (追踪)
- 请求链路追踪
- 用于性能分析和问题定位
- 工具: Jaeger / Zipkin / Tempo
```

---

## 2. Metrics 配置

### 2.1 Spring Boot Actuator 配置

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
      base-path: /actuator
  endpoint:
    health:
      show-details: when_authorized
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState,db,redis,kafka
    prometheus:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}
      environment: ${spring.profiles.active}
    distribution:
      percentiles-histogram:
        http.server.requests: true
      percentiles:
        http.server.requests: 0.5, 0.95, 0.99
      slo:
        http.server.requests: 100ms, 500ms, 1s
  tracing:
    sampling:
      probability: 1.0
```

### 2.2 自定义指标

```java
@Configuration
public class MetricsConfig {
    
    @Bean
    public MeterRegistryCustomizer<MeterRegistry> metricsCommonTags() {
        return registry -> registry.config()
            .commonTags("service", "order-service")
            .commonTags("team", "platform");
    }
}

@Service
@RequiredArgsConstructor
@Slf4j
public class OrderService {
    
    private final MeterRegistry meterRegistry;
    private final Counter orderCreatedCounter;
    private final Timer orderProcessingTimer;
    
    public OrderService(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        
        // 计数器
        this.orderCreatedCounter = Counter.builder("orders.created")
            .description("Number of orders created")
            .tag("type", "new")
            .register(meterRegistry);
        
        // 计时器
        this.orderProcessingTimer = Timer.builder("orders.processing.time")
            .description("Time to process an order")
            .publishPercentiles(0.5, 0.95, 0.99)
            .register(meterRegistry);
    }
    
    public OrderDTO createOrder(CreateOrderRequest request) {
        return orderProcessingTimer.record(() -> {
            // 业务逻辑
            OrderDTO order = processOrder(request);
            
            // 增加计数
            orderCreatedCounter.increment();
            
            // 记录订单金额分布
            meterRegistry.summary("orders.amount")
                .record(order.getTotalAmount().doubleValue());
            
            return order;
        });
    }
    
    // 使用 @Timed 注解
    @Timed(value = "orders.find.time", description = "Time to find orders")
    public List<OrderDTO> findOrders(OrderSearchCriteria criteria) {
        // 实现
    }
}

// 自定义健康检查
@Component
public class ExternalServiceHealthIndicator implements HealthIndicator {
    
    private final WebClient webClient;
    
    @Override
    public Health health() {
        try {
            String response = webClient.get()
                .uri("/health")
                .retrieve()
                .bodyToMono(String.class)
                .block(Duration.ofSeconds(5));
            
            return Health.up()
                .withDetail("status", "External service is healthy")
                .build();
        } catch (Exception e) {
            return Health.down()
                .withDetail("error", e.getMessage())
                .build();
        }
    }
}
```

### 2.3 Prometheus 配置

```yaml
# prometheus/prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093

rule_files:
  - /etc/prometheus/rules/*.yml

scrape_configs:
  # Kubernetes 服务发现
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
      - source_labels: [__meta_kubernetes_namespace]
        action: replace
        target_label: kubernetes_namespace
      - source_labels: [__meta_kubernetes_pod_name]
        action: replace
        target_label: kubernetes_pod_name
      - source_labels: [__meta_kubernetes_pod_label_app]
        action: replace
        target_label: app
```

### 2.4 告警规则

```yaml
# prometheus/rules/order-service-alerts.yml
groups:
  - name: order-service-alerts
    rules:
      # 高错误率告警
      - alert: HighErrorRate
        expr: |
          sum(rate(http_server_requests_seconds_count{status=~"5..",app="order-service"}[5m])) 
          / 
          sum(rate(http_server_requests_seconds_count{app="order-service"}[5m])) 
          > 0.05
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }} for order-service"
      
      # 高延迟告警
      - alert: HighLatency
        expr: |
          histogram_quantile(0.95, 
            sum(rate(http_server_requests_seconds_bucket{app="order-service"}[5m])) by (le)
          ) > 1
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High latency detected"
          description: "P95 latency is {{ $value | humanizeDuration }} for order-service"
      
      # Pod 重启告警
      - alert: PodRestarting
        expr: |
          increase(kube_pod_container_status_restarts_total{pod=~"order-service.*"}[1h]) > 3
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Pod restarting frequently"
          description: "Pod {{ $labels.pod }} has restarted {{ $value }} times in the last hour"
      
      # 内存使用告警
      - alert: HighMemoryUsage
        expr: |
          container_memory_usage_bytes{pod=~"order-service.*"} 
          / 
          container_spec_memory_limit_bytes{pod=~"order-service.*"} 
          > 0.9
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "High memory usage"
          description: "Memory usage is {{ $value | humanizePercentage }} for {{ $labels.pod }}"
      
      # 数据库连接池告警
      - alert: DatabaseConnectionPoolExhausted
        expr: |
          hikaricp_connections_active{app="order-service"} 
          / 
          hikaricp_connections_max{app="order-service"} 
          > 0.9
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Database connection pool nearly exhausted"
          description: "Connection pool usage is {{ $value | humanizePercentage }}"
```

---

## 3. Logging 配置

### 3.1 Logback 配置

```xml
<!-- logback-spring.xml -->
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    
    <!-- 属性定义 -->
    <springProperty scope="context" name="appName" source="spring.application.name"/>
    <springProperty scope="context" name="env" source="spring.profiles.active"/>
    
    <!-- JSON 格式 (生产环境) -->
    <springProfile name="prod,staging">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>traceId</includeMdcKeyName>
                <includeMdcKeyName>spanId</includeMdcKeyName>
                <includeMdcKeyName>userId</includeMdcKeyName>
                <customFields>{"app":"${appName}","env":"${env}"}</customFields>
            </encoder>
        </appender>
    </springProfile>
    
    <!-- 可读格式 (开发环境) -->
    <springProfile name="dev,local">
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [%X{traceId:-}] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
    </springProfile>
    
    <!-- 文件输出 -->
    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>/app/logs/application.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
            <fileNamePattern>/app/logs/application.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <timeBasedFileNamingAndTriggeringPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedFNATP">
                <maxFileSize>100MB</maxFileSize>
            </timeBasedFileNamingAndTriggeringPolicy>
            <maxHistory>30</maxHistory>
            <totalSizeCap>3GB</totalSizeCap>
        </rollingPolicy>
        <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
    </appender>
    
    <!-- 异步输出 -->
    <appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="FILE"/>
        <queueSize>512</queueSize>
        <discardingThreshold>0</discardingThreshold>
    </appender>
    
    <!-- 日志级别配置 -->
    <logger name="com.company" level="INFO"/>
    <logger name="org.springframework" level="WARN"/>
    <logger name="org.hibernate.SQL" level="DEBUG"/>
    <logger name="org.hibernate.type.descriptor.sql" level="TRACE"/>
    
    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
        <appender-ref ref="ASYNC_FILE"/>
    </root>
</configuration>
```

### 3.2 结构化日志

```java
@Slf4j
@Service
public class OrderService {
    
    public OrderDTO createOrder(CreateOrderRequest request) {
        // 结构化日志
        log.info("Creating order", 
            kv("customerId", request.getCustomerId()),
            kv("itemCount", request.getItems().size()),
            kv("totalAmount", calculateTotal(request)));
        
        try {
            OrderDTO order = processOrder(request);
            
            log.info("Order created successfully",
                kv("orderId", order.getId()),
                kv("orderNumber", order.getOrderNumber()),
                kv("status", order.getStatus()));
            
            return order;
            
        } catch (Exception e) {
            log.error("Failed to create order",
                kv("customerId", request.getCustomerId()),
                kv("error", e.getMessage()),
                e);
            throw e;
        }
    }
    
    // 使用 MDC 添加上下文
    public void processWithContext(Long orderId) {
        try (MDC.MDCCloseable ignored = MDC.putCloseable("orderId", orderId.toString())) {
            log.info("Processing order");
            // 所有后续日志都会包含 orderId
        }
    }
}

// MDC 过滤器
@Component
public class MdcFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                    HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        try {
            MDC.put("requestId", UUID.randomUUID().toString());
            MDC.put("clientIp", request.getRemoteAddr());
            MDC.put("userAgent", request.getHeader("User-Agent"));
            
            // 从 JWT 获取用户信息
            Authentication auth = SecurityContextHolder.getContext().getAuthentication();
            if (auth != null && auth.isAuthenticated()) {
                MDC.put("userId", auth.getName());
            }
            
            filterChain.doFilter(request, response);
        } finally {
            MDC.clear();
        }
    }
}
```

### 3.3 ELK Stack 配置

```yaml
# filebeat.yml
filebeat.inputs:
  - type: container
    paths:
      - /var/log/containers/*order-service*.log
    processors:
      - add_kubernetes_metadata:
          host: ${NODE_NAME}
          matchers:
            - logs_path:
                logs_path: "/var/log/containers/"

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "order-service-%{+yyyy.MM.dd}"

setup.kibana:
  host: "kibana:5601"

setup.ilm.enabled: true
setup.ilm.rollover_alias: "order-service"
setup.ilm.pattern: "{now/d}-000001"
```

---

## 4. Distributed Tracing 配置

### 4.1 Micrometer Tracing 配置

```yaml
# application.yml
management:
  tracing:
    sampling:
      probability: 1.0
    propagation:
      type: b3_multi

spring:
  application:
    name: order-service
```

```java
// 追踪配置
@Configuration
public class TracingConfig {
    
    @Bean
    public ObservationRegistry observationRegistry() {
        return ObservationRegistry.create();
    }
    
    @Bean
    public RestTemplate restTemplate(RestTemplateBuilder builder) {
        return builder
            .additionalInterceptors(new TracingClientHttpRequestInterceptor())
            .build();
    }
}

// 自定义 Span
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final Tracer tracer;
    
    public OrderDTO createOrder(CreateOrderRequest request) {
        Span span = tracer.nextSpan().name("createOrder").start();
        
        try (Tracer.SpanInScope ws = tracer.withSpan(span)) {
            span.tag("customerId", request.getCustomerId().toString());
            span.tag("itemCount", String.valueOf(request.getItems().size()));
            
            // 业务逻辑
            OrderDTO order = processOrder(request);
            
            span.tag("orderId", order.getId().toString());
            span.event("order.created");
            
            return order;
            
        } catch (Exception e) {
            span.error(e);
            throw e;
        } finally {
            span.end();
        }
    }
}
```

### 4.2 Jaeger 配置

```yaml
# k8s/jaeger.yaml
apiVersion: jaegertracing.io/v1
kind: Jaeger
metadata:
  name: jaeger
  namespace: observability
spec:
  strategy: production
  storage:
    type: elasticsearch
    options:
      es:
        server-urls: http://elasticsearch:9200
  collector:
    maxReplicas: 5
    resources:
      limits:
        cpu: 500m
        memory: 512Mi
  query:
    replicas: 2
```

---

## 5. Grafana 仪表盘

### 5.1 服务概览仪表盘

```json
{
  "dashboard": {
    "title": "Order Service Overview",
    "panels": [
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(http_server_requests_seconds_count{app=\"order-service\"}[5m])) by (uri)",
            "legendFormat": "{{uri}}"
          }
        ]
      },
      {
        "title": "Error Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "sum(rate(http_server_requests_seconds_count{app=\"order-service\",status=~\"5..\"}[5m])) / sum(rate(http_server_requests_seconds_count{app=\"order-service\"}[5m]))",
            "legendFormat": "Error Rate"
          }
        ]
      },
      {
        "title": "Response Time (P95)",
        "type": "graph",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket{app=\"order-service\"}[5m])) by (le, uri))",
            "legendFormat": "{{uri}}"
          }
        ]
      },
      {
        "title": "JVM Memory",
        "type": "graph",
        "targets": [
          {
            "expr": "jvm_memory_used_bytes{app=\"order-service\"}",
            "legendFormat": "{{area}} - {{id}}"
          }
        ]
      },
      {
        "title": "Database Connection Pool",
        "type": "gauge",
        "targets": [
          {
            "expr": "hikaricp_connections_active{app=\"order-service\"} / hikaricp_connections_max{app=\"order-service\"}",
            "legendFormat": "Pool Usage"
          }
        ]
      }
    ]
  }
}
```

---

## 6. 监控检查清单

```markdown
## Monitoring Checklist

### Metrics
- [ ] Actuator 端点已暴露
- [ ] Prometheus 指标已配置
- [ ] 自定义业务指标已添加
- [ ] 告警规则已定义
- [ ] Grafana 仪表盘已创建

### Logging
- [ ] 结构化日志已配置
- [ ] 日志级别已正确设置
- [ ] MDC 上下文已添加
- [ ] 日志收集已配置
- [ ] 日志保留策略已定义

### Tracing
- [ ] 分布式追踪已启用
- [ ] 采样率已配置
- [ ] 自定义 Span 已添加
- [ ] 追踪数据已收集

### Alerting
- [ ] 关键指标告警已配置
- [ ] 告警通知渠道已设置
- [ ] 告警升级策略已定义
- [ ] 告警静默规则已配置

### Health Checks
- [ ] 存活探针已配置
- [ ] 就绪探针已配置
- [ ] 自定义健康检查已添加
- [ ] 依赖服务健康检查已配置
```

---

## 7. AI 辅助监控配置规则

```markdown
# Monitoring Configuration Rules for AI

## Context
You are configuring monitoring for enterprise Java microservices.

## Metrics Requirements
- Expose Actuator endpoints: health, info, metrics, prometheus
- Add custom business metrics using Micrometer
- Configure percentile histograms for latency
- Tag metrics with service name and environment

## Logging Requirements
- Use structured JSON logging in production
- Include trace ID in all logs
- Use appropriate log levels
- Add MDC context for request tracking

## Tracing Requirements
- Enable distributed tracing with Micrometer
- Configure appropriate sampling rate
- Add custom spans for important operations
- Propagate trace context across services

## Alerting Requirements
- Alert on high error rate (>5%)
- Alert on high latency (P95 > 1s)
- Alert on resource exhaustion (>90%)
- Alert on pod restarts

## Best Practices
- Use async logging to avoid blocking
- Configure log rotation and retention
- Use structured logging for easy parsing
- Include correlation IDs in all logs
- Monitor JVM metrics (memory, GC, threads)
- Monitor database connection pool
- Monitor external service health
```
