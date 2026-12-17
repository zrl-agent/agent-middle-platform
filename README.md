# agent-middle-platform

跨语言企业级 Agent 接入与治理中台，面向存量 Java 业务系统提供**多租户 RAG 知识库问答**、**Skill 技能编排**及**带业务工具回调的自主 Agent 能力**。

## 架构概览

项目采用 **「Java 模块化单体管控面 + Python 无状态执行引擎 + Spring Boot Starter 接入 SDK」** 的跨语言分层架构，并采用「中台本体 + 平级外部业务方」的物理隔离形态：

| 模块 | 定位 | 核心职责 |
| --- | --- | --- |
| `agent-gateway-java` | Java 管控中台（服务端） | 对外统一入口，负责多租户隔离、API Key 鉴权、限流配额、SSE 非阻塞流式代理、Tool/Skill 注册治理、反向回调防重与 Token 审计。 |
| `agent-engine-python` | Python 执行引擎（服务端） | 无状态 AI 算力层，仅接受网关内部调度，负责 LangGraph 多步编排、Skill 渐进式加载与执行、文档解析与 `pgvector` RAG 检索、LiteLLM 多模型路由及工具回调。 |
| `agent-spring-boot-starter` | 企业接入 SDK（Maven 依赖） | 封装 HTTP/SSE 通信、鉴权、TraceId 透传、`@AgentTool` 与自定义 Skill 自动扫描上报，实现“引包 + 配 YAML 即可接入”。 |
| `demo-business-java` | 外部模拟业务方（独立项目） | 平级独立工程，仅引入 Starter（不依赖中台源码），用于验证接入体验与端到端联调演示。 |

## 核心特性

* **职责严格分离**：Java 专注企业级治理与状态管理，Python 专注推理、编排与 RAG 检索。
* **Skill 两段式渐进加载与热更新**：首轮仅透传轻量级 Skill 目录，命中后再按需加载完整 SOP 与绑定工具；配置经 Java 管控层与 Redis 热更新，无需重启引擎或业务方发版。
* **高可靠流式与容错**：基于 WebFlux `WebClient` 实现非阻塞 SSE 代理与断连级联中止，结合 Redis 租户级限流、Redisson 回调幂等锁、Resilience4j 熔断降级及 OpenTelemetry 跨语言全链路追踪。

## 本地联调简述

1. **安装 SDK**：在 `agent-spring-boot-starter` 目录执行 `mvn clean install` 安装到本地 Maven 仓库。
2. **启动中台**：准备 PostgreSQL 16（含 `pgvector`）与 Redis 后，分别启动 `agent-engine-python`（如 `8000` 端口）和 `agent-gateway-java`（如 `8080` 端口）。
3. **业务接入**：在外部业务工程（如 `demo-business-java`）中引入 Starter，配置中台地址与 `api-key`，启动后即可自动注册 `@AgentTool` 并调通流式对话。

## 设计文档

* [跨语言企业级 Agent 中台系统架构设计文档](./docs/跨语言企业级Agent中台系统架构设计文档.md)
* [Agent 中台项目目录结构与联调说明](./docs/Agent中台项目目录结构与联调说明.md)
* [Agent 中台技术栈与依赖版本规范](./docs/Agent中台技术栈与依赖版本规范.md)