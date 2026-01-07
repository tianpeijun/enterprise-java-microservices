# Enterprise Java Microservices AI-DLC Framework

基于 AI-DLC (AI Development Lifecycle) 方法论的企业级 Java 微服务开发规范框架。

## 概述

本框架为企业级 Java 微服务项目提供完整的 AI 辅助开发生命周期指导，涵盖从需求分析到运维监控的全流程。

## 框架结构

```
enterprise-java-microservices/
├── inception-phase/              # 启动阶段
│   ├── enterprise-requirements.md    # 企业级需求规范
│   ├── microservice-design.md        # 微服务架构设计
│   └── compliance-check.md           # 合规性检查清单
├── construction-phase/           # 构建阶段
│   ├── spring-boot-patterns.md       # Spring Boot 开发模式
│   ├── database-design.md            # 数据库设计规范
│   └── api-design.md                 # API 设计标准
└── operations-phase/             # 运维阶段
    ├── kubernetes-deployment.md      # Kubernetes 部署指南
    └── monitoring-setup.md           # 监控配置指南
```

## 参考资源

- [Developer Toolkit - Custom Rules Templates](https://developertoolkit.ai/en/cursor-ide/advanced-techniques/custom-rules-templates/)
- [Developer Toolkit - Java Patterns](https://developertoolkit.ai/en/cookbook/backend-recipes/java-patterns/)
- [Developer Toolkit - Microservices Architecture](https://developertoolkit.ai/en/cursor-ide/lessons/microservices/)
- [OpenAI Skills](https://github.com/openai/skills)
- [Anthropic Skills](https://github.com/anthropics/skills)

## 技术栈

- **后端**: Java 17+, Spring Boot 3.x, Spring Cloud
- **前端**: React/Vue.js + TypeScript
- **数据库**: PostgreSQL, MongoDB, Redis
- **消息队列**: Apache Kafka, RabbitMQ
- **容器化**: Docker, Kubernetes
- **监控**: Prometheus, Grafana, ELK Stack

## 使用方式

1. 将此框架复制到项目的 `.kiro/steering/` 或 `.cursor/rules/` 目录
2. 根据项目需求调整各阶段的规范文件
3. 在 AI 辅助开发时引用相关规范文件

## 版本

- v1.0.0 - 初始版本 (2026-01)
