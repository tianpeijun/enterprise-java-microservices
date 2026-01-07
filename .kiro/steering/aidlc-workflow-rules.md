---
inclusion: always
---

# AI-DLC 工作流规则

基于 AWS AI-DLC (AI-Driven Development Life Cycle) 方法论，适用于企业级 Java 微服务开发。

参考: https://github.com/awslabs/aidlc-workflows

## 工作流触发

当用户输入以 "Using AI-DLC" 或 "使用 AI-DLC" 开头时，自动激活 AI-DLC 工作流。

## 三阶段自适应工作流

```
┌─────────────────────────────────────────────────────────────────┐
│                    AI-DLC 工作流                                 │
├─────────────────────────────────────────────────────────────────┤
│  🔵 INCEPTION (启动阶段)                                         │
│     ├── Workspace Detection (工作区检测) [必需]                   │
│     ├── Reverse Engineering (逆向工程) [条件: 棕地项目]            │
│     ├── Requirements Analysis (需求分析) [必需]                   │
│     ├── User Stories (用户故事) [条件: 复杂项目]                   │
│     └── Workflow Planning (工作流规划) [必需]                     │
├─────────────────────────────────────────────────────────────────┤
│  🟢 CONSTRUCTION (构建阶段)                                      │
│     ├── Application Design (应用设计) [条件: 复杂项目]             │
│     ├── Units of Work Planning (工作单元规划) [条件]               │
│     ├── Code Generation Planning (代码生成规划) [必需]             │
│     ├── Code Generation (代码生成) [必需]                         │
│     └── Build and Test (构建测试) [必需]                          │
├─────────────────────────────────────────────────────────────────┤
│  🟡 OPERATIONS (运维阶段)                                        │
│     ├── Deployment Planning (部署规划)                            │
│     ├── Monitoring Setup (监控配置)                               │
│     └── Documentation (文档生成)                                  │
└─────────────────────────────────────────────────────────────────┘
```

## 状态管理

### 必需的工作流文件

在项目根目录创建 `aidlc-docs/` 目录，包含：

```
aidlc-docs/
├── aidlc-state.md           # 工作流状态追踪
├── audit.md                 # 审计日志
├── requirements.md          # 需求文档
├── execution-plan.md        # 执行计划
├── {unit}-code-generation-plan.md  # 代码生成计划
└── build-instructions.md    # 构建说明
```

### aidlc-state.md 模板

```markdown
# AI-DLC 工作流状态

## 项目信息
- **项目名称**: {project-name}
- **项目类型**: Greenfield / Brownfield
- **开始时间**: {timestamp}
- **当前阶段**: {current-phase}
- **当前步骤**: {current-stage}

## 阶段状态

### Inception Phase
- [ ] Workspace Detection
- [ ] Reverse Engineering (如适用)
- [ ] Requirements Analysis
- [ ] User Stories (如适用)
- [ ] Workflow Planning

### Construction Phase
- [ ] Application Design (如适用)
- [ ] Units of Work Planning (如适用)
- [ ] Code Generation Planning
- [ ] Code Generation
- [ ] Build and Test

### Operations Phase
- [ ] Deployment Planning
- [ ] Monitoring Setup
- [ ] Documentation

## 待处理问题
{pending-questions}

## 下一步行动
{next-action}
```

### audit.md 模板

```markdown
# AI-DLC 审计日志

## 决策记录

| 时间戳 | 阶段 | 决策 | 用户确认 | 备注 |
|--------|------|------|----------|------|
| {timestamp} | {phase} | {decision} | ✅/❌ | {notes} |

## 变更历史

### {timestamp}
- **操作**: {action}
- **输入**: {input}
- **输出**: {output}
- **用户反馈**: {feedback}
```

## Human-in-the-Loop 规则

### 【强制】每个阶段必须获得用户确认

```markdown
## 检查点模板

在完成每个阶段后，必须：

1. 生成阶段产出物
2. 展示产出物摘要
3. 询问用户确认:
   - "请审查以上内容。如果满意，请输入 'Continue' 继续下一阶段。"
   - "如有修改意见，请直接说明。"
4. 记录用户决策到 audit.md
5. 只有在用户明确确认后才能继续
```

### 【强制】结构化问答格式

当需要收集用户输入时，使用多选题格式：

```markdown
## 问题: {question-title}

请选择以下选项之一:

A) {option-a-description}
B) {option-b-description}
C) {option-c-description}
D) 其他 (请说明)

请在下方输入您的选择:
```

### 【强制】禁止假设

- 不要代替用户做决策
- 遇到不明确的需求时，必须询问澄清问题
- 所有假设必须明确列出并获得用户确认

## 自适应工作流规则

### 项目复杂度评估

```markdown
## 复杂度评估标准

### 简单项目 (跳过可选阶段)
- 单一功能或 Bug 修复
- 无外部依赖
- 无数据库变更
- 预计代码量 < 500 行

### 中等项目 (部分可选阶段)
- 多个相关功能
- 有限的外部依赖
- 简单数据库变更
- 预计代码量 500-2000 行

### 复杂项目 (执行所有阶段)
- 新微服务或重大重构
- 多个外部依赖
- 复杂数据库设计
- 预计代码量 > 2000 行
```

### 阶段跳过规则

```markdown
## 可跳过阶段条件

| 阶段 | 跳过条件 |
|------|----------|
| Reverse Engineering | 绿地项目 |
| User Stories | 简单项目或已有明确需求 |
| Application Design | 简单项目或已有架构 |
| Units of Work Planning | 单一工作单元 |
```

## 与现有规则的集成

### 需求分析阶段

使用 EARS 模式生成需求 (参考 enterprise-java-rules.md):
- Ubiquitous: THE <system> SHALL <response>
- Event-driven: WHEN <trigger>, THE <system> SHALL <response>
- State-driven: WHILE <condition>, THE <system> SHALL <response>
- Unwanted event: IF <condition>, THEN THE <system> SHALL <response>

### 代码生成阶段

遵循以下规则文件:
- `enterprise-java-rules.md` - Java 代码规范
- `api-design-rules.md` - API 设计规范
- `database-rules.md` - 数据库设计规范
- `spring-boot-patterns.md` - Spring Boot 模式

### 构建测试阶段

- 单元测试覆盖率 >= 80%
- 使用 JUnit 5 + Mockito
- 集成测试使用 TestContainers
- API 测试使用 MockMvc

## 错误处理

### 工作流中断恢复

```markdown
## 恢复步骤

1. 读取 aidlc-state.md 获取当前状态
2. 读取 audit.md 获取历史决策
3. 从中断点继续执行
4. 通知用户恢复状态
```

### 冲突解决

当检测到用户输入与之前决策冲突时:
1. 明确指出冲突点
2. 列出之前的决策
3. 询问用户如何解决
4. 更新 audit.md 记录变更

## 版本历史

| 版本 | 日期 | 变更说明 |
|------|------|----------|
| 1.0.0 | 2026-01 | 初始版本，基于 AWS AI-DLC 工作流 |
