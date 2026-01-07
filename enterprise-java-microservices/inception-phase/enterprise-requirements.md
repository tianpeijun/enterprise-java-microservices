# Enterprise Requirements Specification

企业级 Java 微服务项目需求规范模板

---

## 1. 需求收集规范

### 1.1 业务需求模板

```markdown
## 业务需求: [需求编号]

### 背景
[描述业务背景和驱动因素]

### 目标
[明确的业务目标，使用 SMART 原则]

### 用户故事
作为 [角色]，
我希望 [功能]，
以便 [业务价值]

### 验收标准 (EARS 模式)
1. WHEN [事件], THE [系统] SHALL [响应]
2. WHILE [状态], THE [系统] SHALL [行为]
3. IF [异常条件], THEN THE [系统] SHALL [处理方式]

### 优先级
- [ ] P0 - 必须实现
- [ ] P1 - 应该实现
- [ ] P2 - 可以实现
- [ ] P3 - 未来考虑

### 依赖关系
[列出依赖的其他需求或系统]
```

### 1.2 非功能性需求 (NFR)

#### 性能要求
```yaml
performance:
  response_time:
    p50: 100ms
    p95: 500ms
    p99: 1000ms
  throughput:
    target: 10000 TPS
    peak: 50000 TPS
  concurrent_users:
    normal: 10000
    peak: 100000
```

#### 可用性要求
```yaml
availability:
  sla: 99.9%
  rto: 15 minutes  # Recovery Time Objective
  rpo: 1 minute    # Recovery Point Objective
  mttr: 30 minutes # Mean Time To Recovery
```

#### 安全要求
```yaml
security:
  authentication:
    - OAuth 2.0 / OIDC
    - JWT Token
    - MFA (Multi-Factor Authentication)
  authorization:
    - RBAC (Role-Based Access Control)
    - ABAC (Attribute-Based Access Control)
  data_protection:
    - TLS 1.3 for transit
    - AES-256 for rest
    - PII data masking
  compliance:
    - GDPR
    - SOC 2
    - PCI-DSS (if applicable)
```

---

## 2. 微服务边界定义

### 2.1 领域驱动设计 (DDD) 分析

```markdown
## 限界上下文: [Context Name]

### 核心域 (Core Domain)
[业务核心竞争力相关的领域]

### 支撑域 (Supporting Domain)
[支持核心业务但非核心竞争力的领域]

### 通用域 (Generic Domain)
[可使用现成解决方案的领域]

### 上下文映射
- [Context A] <-> [Context B]: [关系类型]
  - Partnership (合作关系)
  - Shared Kernel (共享内核)
  - Customer-Supplier (客户-供应商)
  - Conformist (跟随者)
  - Anti-corruption Layer (防腐层)
  - Open Host Service (开放主机服务)
  - Published Language (发布语言)
```

### 2.2 服务拆分原则

```markdown
## 服务拆分检查清单

### 业务能力
- [ ] 服务对应单一业务能力
- [ ] 服务边界与组织结构对齐
- [ ] 服务可独立部署和扩展

### 数据所有权
- [ ] 每个服务拥有自己的数据存储
- [ ] 避免跨服务数据库访问
- [ ] 数据一致性策略已定义

### 团队自治
- [ ] 服务可由单个团队维护
- [ ] 团队具备端到端交付能力
- [ ] 服务间依赖最小化

### 技术考量
- [ ] 服务粒度适中 (不过大也不过小)
- [ ] 通信模式已确定 (同步/异步)
- [ ] 故障隔离策略已定义
```

---

## 3. AI 辅助需求分析规则

### 3.1 Cursor/Kiro Rules 配置

```markdown
# Enterprise Requirements Analysis Rules

## Context
You are analyzing requirements for an enterprise Java microservices project.

## Requirements
- Follow EARS (Easy Approach to Requirements Syntax) patterns
- Apply INCOSE quality rules for requirements
- Identify non-functional requirements explicitly
- Map requirements to microservice boundaries
- Consider security and compliance from the start

## EARS Patterns to Use
1. Ubiquitous: THE <system> SHALL <response>
2. Event-driven: WHEN <trigger>, THE <system> SHALL <response>
3. State-driven: WHILE <condition>, THE <system> SHALL <response>
4. Unwanted event: IF <condition>, THEN THE <system> SHALL <response>
5. Optional feature: WHERE <option>, THE <system> SHALL <response>

## Quality Checks
- No vague terms (quickly, adequate, reasonable)
- No pronouns (it, them, they)
- Measurable acceptance criteria
- One requirement per statement
- Positive statements preferred

## Output Format
Generate requirements in the following structure:
1. Requirement ID
2. User Story
3. Acceptance Criteria (EARS format)
4. NFR considerations
5. Service mapping
```

### 3.2 需求验证 Prompt 模板

```markdown
## Requirement Validation Prompt

请验证以下需求是否符合企业级标准:

### 输入需求
[粘贴需求内容]

### 验证维度
1. **完整性**: 是否包含所有必要信息?
2. **一致性**: 是否与其他需求冲突?
3. **可测试性**: 验收标准是否可测试?
4. **可追溯性**: 是否可追溯到业务目标?
5. **可行性**: 技术上是否可实现?

### 期望输出
- 验证结果 (通过/不通过)
- 问题列表
- 改进建议
- 修改后的需求 (如需要)
```

---

## 4. 需求文档模板

### 4.1 产品需求文档 (PRD) 结构

```markdown
# [项目名称] 产品需求文档

## 文档信息
- 版本: x.x.x
- 作者: [作者]
- 审核人: [审核人]
- 最后更新: [日期]

## 1. 概述
### 1.1 项目背景
### 1.2 项目目标
### 1.3 成功指标

## 2. 用户与角色
### 2.1 用户画像
### 2.2 角色权限矩阵

## 3. 功能需求
### 3.1 核心功能
### 3.2 辅助功能
### 3.3 管理功能

## 4. 非功能需求
### 4.1 性能需求
### 4.2 安全需求
### 4.3 可用性需求
### 4.4 可维护性需求

## 5. 系统约束
### 5.1 技术约束
### 5.2 业务约束
### 5.3 合规约束

## 6. 依赖与集成
### 6.1 外部系统集成
### 6.2 第三方服务依赖

## 7. 里程碑与交付计划
### 7.1 阶段划分
### 7.2 交付物清单

## 附录
### A. 术语表
### B. 参考文档
### C. 变更历史
```

---

## 5. 企业级需求检查清单

```markdown
## Pre-Development Checklist

### 业务需求
- [ ] 业务目标明确且可衡量
- [ ] 用户故事完整且有验收标准
- [ ] 优先级已确定
- [ ] 依赖关系已识别

### 技术需求
- [ ] 性能指标已定义
- [ ] 安全要求已明确
- [ ] 集成点已识别
- [ ] 数据模型初步设计

### 合规需求
- [ ] 数据隐私要求已确认
- [ ] 行业合规要求已识别
- [ ] 审计日志需求已定义
- [ ] 数据保留策略已确定

### 运维需求
- [ ] SLA 目标已定义
- [ ] 监控指标已确定
- [ ] 告警策略已规划
- [ ] 灾备方案已考虑

### 团队准备
- [ ] 技术栈已确定
- [ ] 团队技能匹配
- [ ] 开发环境已准备
- [ ] CI/CD 流程已规划
```
