# agent-middle-platform

跨语言企业级 Agent 接入与治理中台。

## 简介

本项目采用 **Java 管控中台 + Python 执行引擎 + Spring Boot Starter** 的架构，面向存量 Java 业务系统，提供多租户 RAG 知识库问答、Skill 技能编排，以及带业务工具回调的自主 Agent 能力。

核心设计原则：

- **职责分离**：Java 负责多租户隔离、鉴权、限流、Tool/Skill 治理与 Token 审计；Python 专注无状态推理、LangGraph 编排、RAG 与多模型路由。
- **契约优先**：外部业务方通过 `agent-spring-boot-starter` 以“引包 + 配 YAML”方式接入，不直接接触 Python 服务。
- **物理隔离**：中台本体与外部模拟业务方（`demo-business-java`）平级独立，便于真实接入场景联调。

## 核心模块

| 模块 | 说明 |
|------|------|
| `agent-gateway-java` | Java 管控中台：统一入口、多租户、鉴权限流、SSE 代理、Tool/Skill 治理 |
| `agent-engine-python` | Python 执行引擎：LangGraph 编排、Skill 渐进加载、RAG、多模型路由 |
| `agent-spring-boot-starter` | 企业接入 SDK：自动装配、`@AgentTool` 扫描上报、流式对话客户端 |
| `demo-business-java` | 外部模拟业务方（独立仓库/项目），仅依赖 Starter 做端到端联调 |

## 文档

- [系统架构设计文档](docs/architecture.md) — 分层架构、核心链路、技术专题与技术栈选型
- [项目目录结构与联调说明](docs/project-structure.md) — 目录布局、模块职责、本地开发与联调流程

## 快速开始（本地联调）

1. 打包 SDK：在 `agent-spring-boot-starter` 下执行 `mvn clean install`
2. 启动 Python 引擎（如 8000）与 Java 网关（如 8080）
3. 在业务方工程引入 Starter，配置中台地址与 API Key 后启动即可
