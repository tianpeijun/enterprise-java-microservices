---
inclusion: manual
---

# AI-DLC 阶段性详细规则

当执行 AI-DLC 工作流的特定阶段时，参考此文件。

## 1. Inception Phase (启动阶段)

### 1.1 Workspace Detection (工作区检测)

```markdown
## 检测步骤

1. 扫描项目目录结构
2. 识别现有代码和配置文件
3. 判断项目类型:
   - Greenfield (绿地): 新项目，无现有代码
   - Brownfield (棕地): 现有项目，需要理解现有代码

## 输出
- 项目类型判断
- 现有技术栈识别 (如适用)
- 建议的下一步骤
```

### 1.2 Reverse Engineering (逆向工程) - 仅棕地项目

```markdown
## 分析内容

1. **代码结构分析**
   - 包结构和模块划分
   - 主要类和接口
   - 依赖关系图

2. **数据模型分析**
   - Entity 类
   - 数据库表结构
   - 关系映射

3. **API 分析**
   - 现有端点
   - 请求/响应格式
   - 认证机制

4. **配置分析**
   - application.yml/properties
   - 环境变量
   - 外部依赖

## 输出
- 系统架构图 (Mermaid)
- 组件清单
- 技术债务识别
```

### 1.3 Requirements Analysis (需求分析)

```markdown
## 需求收集流程

1. **理解高层目标**
   - 业务价值
   - 目标用户
   - 成功标准

2. **功能需求澄清**
   使用结构化问题:
   
   Q1: 核心功能是什么?
   A) {option-a}
   B) {option-b}
   C) 其他 (请说明)
   
   Q2: 用户交互方式?
   A) REST API
   B) Web UI
   C) CLI
   D) 消息队列
   E) 多种方式

3. **非功能需求**
   - 性能要求 (响应时间、吞吐量)
   - 可用性要求 (SLA)
   - 安全要求
   - 可扩展性要求

## 输出格式 (EARS 模式)

### 功能需求
- WHEN {trigger}, THE {system} SHALL {response}
- WHILE {condition}, THE {system} SHALL {response}

### 非功能需求
- THE {system} SHALL {performance-requirement}
- IF {error-condition}, THEN THE {system} SHALL {error-handling}

## 需求验证问题模板

将问题写入 `aidlc-docs/requirement-verification-questions.md`:

```
## 需求验证问题

### Q1: [问题标题]
[问题描述]

选项:
A) [选项A]
B) [选项B]
C) [选项C]
D) 其他 (请在下方说明)

您的选择: ___

---
```
```

### 1.4 Workflow Planning (工作流规划)

```markdown
## 规划内容

1. **复杂度评估**
   - 代码量估算
   - 依赖复杂度
   - 集成点数量

2. **阶段选择**
   根据复杂度决定执行哪些阶段

3. **时间估算**
   - 每个阶段预计时间
   - 总体时间线

## 输出: execution-plan.md

```markdown
# 执行计划

## 项目概述
- 项目名称: {name}
- 复杂度: 简单/中等/复杂
- 预计总时间: {estimate}

## 阶段计划

### 将执行的阶段
- [x] Requirements Analysis
- [x] Code Generation Planning
- [x] Code Generation
- [x] Build and Test

### 将跳过的阶段
- [ ] User Stories (原因: 需求已明确)
- [ ] Application Design (原因: 简单项目)

## 工作流图

```mermaid
graph LR
    A[Requirements] --> B[Code Gen Planning]
    B --> C[Code Generation]
    C --> D[Build & Test]
```
```
```

## 2. Construction Phase (构建阶段)

### 2.1 Application Design (应用设计) - 复杂项目

```markdown
## 设计内容

1. **架构设计**
   - 系统边界
   - 组件划分
   - 通信模式

2. **数据设计**
   - 数据模型
   - 数据库选择
   - 缓存策略

3. **API 设计**
   - 端点定义
   - 请求/响应格式
   - 错误处理

4. **安全设计**
   - 认证方式
   - 授权模型
   - 数据保护

## 输出: design.md

包含:
- 架构图 (Mermaid)
- 组件描述
- 接口定义
- 数据模型
```

### 2.2 Code Generation Planning (代码生成规划)

```markdown
## 规划步骤

1. **文件清单**
   列出所有需要创建的文件

2. **依赖顺序**
   确定文件创建顺序

3. **代码模板选择**
   - Controller 模板
   - Service 模板
   - Entity 模板
   - DTO 模板

## 输出: {unit}-code-generation-plan.md

```markdown
# 代码生成计划: {unit-name}

## 文件清单

- [ ] 1. 创建项目结构
- [ ] 2. 创建 Entity 类
- [ ] 3. 创建 Repository 接口
- [ ] 4. 创建 DTO 类
- [ ] 5. 创建 Mapper 接口
- [ ] 6. 创建 Service 类
- [ ] 7. 创建 Controller 类
- [ ] 8. 创建异常处理
- [ ] 9. 创建配置文件
- [ ] 10. 创建测试类

## 依赖关系

Entity → Repository → Service → Controller
DTO → Mapper
```
```

### 2.3 Code Generation (代码生成)

```markdown
## 生成规则

1. **遵循代码规范**
   - 阿里巴巴 P3C 规范
   - 项目命名约定
   - 注释要求

2. **使用模板**
   参考 spring-boot-patterns.md

3. **增量生成**
   - 按计划顺序生成
   - 每步完成后标记 ✅
   - 遇到问题暂停并询问

4. **代码审查点**
   每生成 3-5 个文件后，展示摘要并确认

## 进度追踪

在 code-generation-plan.md 中更新:
- [x] 已完成步骤
- [ ] 待完成步骤
```

### 2.4 Build and Test (构建测试)

```markdown
## 构建步骤

1. **依赖检查**
   - Maven/Gradle 依赖解析
   - 版本兼容性

2. **编译**
   - 语法检查
   - 类型检查

3. **测试执行**
   - 单元测试
   - 集成测试

## 测试要求

### 单元测试
- 覆盖率 >= 80%
- 使用 JUnit 5 + Mockito
- 测试命名: {MethodName}_Should{ExpectedBehavior}_When{Condition}

### 集成测试
- 使用 TestContainers
- 测试真实数据库交互
- 测试 API 端点

## 输出: build-instructions.md

```markdown
# 构建说明

## 环境要求
- Java 17+
- Maven 3.9+ / Gradle 8+
- Docker (用于测试)

## 构建命令
```bash
# 编译
mvn clean compile

# 测试
mvn test

# 打包
mvn package -DskipTests

# 运行
java -jar target/{artifact}.jar
```

## 测试报告
- 单元测试: {pass}/{total}
- 集成测试: {pass}/{total}
- 覆盖率: {coverage}%
```
```

## 3. Operations Phase (运维阶段)

### 3.1 Deployment Planning (部署规划)

```markdown
## 部署配置

1. **Docker 配置**
   - 多阶段构建
   - 非 root 用户
   - 健康检查

2. **Kubernetes 配置**
   - Deployment
   - Service
   - ConfigMap/Secret
   - Ingress

3. **CI/CD 配置**
   - 构建流水线
   - 测试阶段
   - 部署阶段
```

### 3.2 Monitoring Setup (监控配置)

```markdown
## 监控组件

1. **指标收集**
   - Prometheus 端点
   - 自定义指标

2. **日志配置**
   - 结构化 JSON 日志
   - 日志级别
   - 关联 ID

3. **告警规则**
   - 错误率阈值
   - 延迟阈值
   - 资源使用阈值
```

## 检查点清单

每个阶段完成后，确认以下内容:

```markdown
## 阶段完成检查

- [ ] 所有产出物已生成
- [ ] 用户已审查并确认
- [ ] audit.md 已更新
- [ ] aidlc-state.md 已更新
- [ ] 无待解决问题

用户确认: ___
```
