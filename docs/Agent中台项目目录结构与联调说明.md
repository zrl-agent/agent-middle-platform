# Agent 中台项目目录结构与联调说明

## 1. 整体架构形态

采用"中台本体 + 平级外部业务方"的物理隔离方案：

* **agent-middle-platform（中台本体仓库）**：包含独立运行的 Java 管控中台服务端、Python 执行引擎服务端，以及打包为 Maven JAR 供外部引入的轻量级客户端 SDK（Starter）。
* **demo-business-java（外部模拟企业）**：与中台平级的独立项目，仅通过 `pom.xml` 引入 `agent-spring-boot-starter`，不依赖任何中台源码，用于模拟真实企业接入与端到端联调。

## 2. 项目文件夹分布

```text
workspace/
├── agent-middle-platform/                 # 【中台本体仓库】
│   ├── pom.xml                            # Maven 父工程（统一管理 gateway 和 starter 的依赖版本）
│   │
│   ├── agent-gateway-java/                # 【服务端：Java 管控中台】独立启动运行
│   │   ├── src/main/java/com/xxx/agent/
│   │   │   ├── api/                       # 对外统一对话 API & SSE 流式代理
│   │   │   ├── tenant/                    # 多租户隔离、API Key 鉴权、限流与配额
│   │   │   ├── tool/                      # 业务工具注册中心 & 反向回调鉴权/防重
│   │   │   ├── skill/                     # Skill 注册中心、版本管理、多租户授权与 Tool 绑定
│   │   │   ├── knowledge/                 # 知识库元数据管理与租户权限控制
│   │   │   ├── audit/                     # Token 计费审计、TraceId 全链路追踪
│   │   │   └── engine/                    # 调用 Python 引擎的内部客户端（含熔断）
│   │   └── pom.xml
│   │
│   ├── agent-engine-python/               # 【服务端：Python 执行引擎】独立启动，仅对 gateway 开放
│   │   ├── app/
│   │   │   ├── api/                       # 内部调度接口
│   │   │   ├── agents/                    # LangGraph 多步编排与记忆管理
│   │   │   ├── skills/                    # Skill 执行层（loader.py 渐进式加载器 & builtin/ 平台内置 Skill）
│   │   │   ├── rag/                       # 文档解析、切片、pgvector 检索与重排
│   │   │   ├── tools/                     # 内置工具 & 回调 Java 中台的执行器
│   │   │   ├── llm/                       # LiteLLM 多模型统一适配层
│   │   │   └── core/                      # 配置、TraceId 中间件、SSE 断连中止控制
│   │   └── pyproject.toml
│   │
│   └── agent-spring-boot-starter/         # 【客户端 SDK】打包成 Maven JAR 供外部引入
│       ├── src/main/java/com/xxx/agent/sdk/
│       │   ├── autoconfigure/             # 自动装配类（读取 yml 中的中台地址与 api-key）
│       │   ├── client/                    # AgentClient（封装流式对话与异常处理）
│       │   ├── annotation/                # @AgentTool 注解及启动自动上报逻辑
│       │   └── skill/                     # （可选）扫描企业本地 agent-skills/*.md 并自动同步上报
│       ├── src/main/resources/META-INF/spring/
│       │   └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
│       └── pom.xml
│
└── demo-business-java/                    # 【外部模拟企业】平级独立项目
    ├── src/main/java/com/xxx/demo/
    │   ├── controller/                    # 模拟企业前端触发对话的入口
    │   └── service/                       # 加上 @AgentTool 注解的本地业务方法（如查订单、查库存）
    ├── src/main/resources/
    │   ├── agent-skills/                  # （可选）企业自定义业务 Skill 的 Markdown SOP 定义
    │   └── application.yml                # 仅需配置中台网关地址和分配到的 api-key
    └── pom.xml                            # 只引入 agent-spring-boot-starter，不依赖任何中台源码
```

## 3. 核心模块职责划分

| 模块名称 | 定位 | 核心职责 |
| ----- | ----- | ----- |
| **agent-gateway-java** | 服务端（Java 管控中台） | 对外统一入口，负责多租户隔离、鉴权限流、SSE 非阻塞流式代理、Tool 注册与反向回调防重、Skill 注册/版本与工具绑定治理、Token 审计。 |
| **agent-engine-python** | 服务端（Python 执行引擎） | 无状态 AI 算力层，仅接受 gateway 内部调度，负责 LangGraph 编排、Skill 渐进式加载与内置 Skill 执行、文档解析与 RAG 检索、多模型路由与工具回调执行。 |
| **agent-spring-boot-starter** | 客户端 SDK（Maven 依赖） | 封装 HTTP/SSE 通信、鉴权、TraceId 透传、`@AgentTool` 自动扫描注册及可选的企业自定义 Skill 自动同步上报，让企业业务方“引包 + 配 YAML 即可接入”。 |
| **demo-business-java** | 外部模拟业务方 | 独立部署的模拟企业项目，仅依赖 Starter，用于验证接入体验、模拟多租户差异化需求与端到端联调演示。 |

## 4. 本地开发与联调流程

* **打包 SDK**：在 `agent-spring-boot-starter` 目录执行 `mvn clean install`，将其安装到本地 Maven 仓库。
* **启动中台服务端**：分别启动 `agent-engine-python`（如 8000 端口）和 `agent-gateway-java`（如 8080 端口）。
* **启动业务方工程**：在 `demo-business-java` 的 `pom.xml` 中引入该 Starter，在 `application.yml` 中配置中台地址与 `api-key`，启动后即可自动注册工具并调通流式对话。
