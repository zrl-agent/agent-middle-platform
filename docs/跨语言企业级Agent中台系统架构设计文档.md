# 跨语言企业级 Agent 中台（agent-middle-platform）系统架构设计文档

| 文档属性 | 说明 |
| ----- | ----- |
| **项目名称** | `agent-middle-platform`（跨语言企业级 Agent 接入与治理中台） |
| **文档版本** | v1.1（已合并 Skill 架构） |
| **架构定位** | Java 模块化单体管控面 + Python 无状态执行引擎 + Spring Boot Starter 接入 SDK |
| **适用范围** | 面向存量 Java 业务系统，提供多租户 RAG 知识库问答、Skill 技能编排及带业务工具回调的自主 Agent 能力 |

## 1. 架构设计原则

* **职责严格分离（Java 管治理与状态，Python 管推理与编排）**
  * **Java 管控面**承接所有企业级治理职责：多租户隔离、API Key 鉴权、限流配额、Tool 与 Skill 注册治理、反向回调防重、SSE 流式代理及 Token 审计计费。
  * **Python 执行引擎**保持严格无状态，仅对 Java 网关开放内部调度接口，专注执行 LangGraph 多步规划、Skill 动态加载与执行、复杂文档解析、向量检索重排与多模型路由。
* **克制的模块化单体**
  * Java 侧采用单一进程内的清晰分包与领域边界隔离，不拆分繁杂微服务，降低研发与联调成本；各领域模块通过接口解耦，保留未来按瓶颈独立拆分的演进空间。
* **契约优先与防呆兜底**
  * 外部企业不直接接触 Python 服务，统一通过标准化 HTTP/SSE 契约或 `agent-spring-boot-starter` 接入。
  * 默认下游大模型存在超时/报错风险、上游存在超时重试风险，全链路强制落地限流、熔断、幂等防重与断连级联中止。

## 2. 系统总体分层架构

```text
+-------------------------------------------------------------------------+
|  1. 业务接入层（外部独立部署）                                            |
|  +-------------------------------------------------------------------+  |
|  |  企业 Java 业务系统（如 demo-business-java）                        |  |
|  |  ├── 业务 Controller / Service（本地方法标注 @AgentTool）           |  |
|  |  ├── resources/agent-skills/*.md（可选：企业自定义业务 Skill）       |  |
|  |  └── [依赖] agent-spring-boot-starter                             |  |
|  |        ├── AutoConfiguration（读取 yml 网关地址 & API Key）         |  |
|  |        ├── AgentClient（封装非阻塞 SSE 对话 & TraceId 透传）        |  |
|  |        └── Tool & Skill Scanner（启动自动扫描上报工具与 Skill）     |  |
|  +-------------------------------------------------------------------+  |
+-----------------------------------+-------------------------------------+
                                    |  HTTP / SSE (正向请求 & 反向工具回调)
                                    v
+-------------------------------------------------------------------------+
|  2. Java 管控中台层（agent-gateway-java · 模块化单体服务端）              |
|  +---------------+  +---------------+  +-----------------------------+  |
|  |  api          |  |  tenant       |  |  tool & skill               |  |
|  |  统一对话入口  |  |  API Key 鉴权  |  |  Tool 注册中心 & 回调防重    |  |
|  |  SSE 流式代理 |  |  限流 & 配额   |  |  Skill 注册/版本/工具绑定    |  |
|  +---------------+  +---------------+  +-----------------------------+  |
|  +---------------+  +---------------+  +-----------------------------+  |
|  |  knowledge    |  |  audit        |  |  engine                     |  |
|  |  知识库元数据  |  |  Token 计费   |  |  内部 Python 客户端          |  |
|  |  租户权限控制  |  |  TraceId 追踪 |  |  WebClient + Resilience4j   |  |
|  +---------------+  +---------------+  +-----------------------------+  |
+-----------------------------------+-------------------------------------+
                                    |  内部 HTTP / SSE (仅内网互通)
                                    v
+-------------------------------------------------------------------------+
|  3. Python 执行引擎层（agent-engine-python · 无状态算力服务端）           |
|  +---------------+  +---------------+  +-----------------------------+  |
|  |  api / core   |  |  agents       |  |  skills                     |  |
|  |  内部调度接口  |  |  LangGraph    |  |  loader.py（渐进式加载器）   |  |
|  |  断连中止控制  |  |  多步状态编排  |  |  builtin/（平台内置 Skill）  |  |
|  +---------------+  +---------------+  +-----------------------------+  |
|  +---------------+  +---------------+  +-----------------------------+  |
|  |  rag          |  |  tools        |  |  llm                        |  |
|  |  PyMuPDF 解析 |  |  内置工具 &   |  |  LiteLLM                    |  |
|  |  pgvector 检索|  |  Java 回调器  |  |  多模型统一路由              |  |
|  +---------------+  +---------------+  +-----------------------------+  |
+-----------------------------------+-------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|  4. 数据与基础设施层                                                     |
|  [ PostgreSQL 16 + pgvector ]   [ Redis + Redisson ]   [ 云端/本地 LLM ] |
|  业务/Skill/Tool/向量一库两用     限流 / 分布式锁 / 缓存   多模型统一接入  |
+-------------------------------------------------------------------------+
```

## 3. 核心模块职责与概念边界

### 3.1 Tool 与 Skill 的概念边界

* **Tool（原子工具）**：单一可执行动作（如 `queryOrder` 查订单、`refundOrder` 发起退款），由企业本地业务方法通过 `@AgentTool` 暴露或由平台内置提供。
* **Skill（技能包）**：面向某一类业务任务的完整作业规范，由 **SOP 提示词（Markdown 指令）+ 绑定的 Tool 列表 + 可选专属知识库/辅助脚本** 组成（例如"售后退款 Skill" = 退款审核 SOP + `queryOrder` + `refundOrder`）。

### 3.2 四大核心工程模块

采用"中台本体 + 平级外部业务方"的物理隔离形态：

* **`agent-gateway-java`（Java 管控中台）**：中台唯一对外流量入口。负责多租户隔离、API Key 鉴权、租户级限流与配额控制、SSE 非阻塞流式代理、知识库元数据权限控制、Token 计费审计，以及 **`tool` 与 `skill` 管控中心**（Tool 注册与反向回调防重；Skill 的 CRUD、版本管理、多租户授权及 Skill-Tool 绑定关系持久化）。
* **`agent-engine-python`（Python 执行引擎）**：独立部署的无状态 AI 算力服务，仅接受 `agent-gateway-java` 内部调度。负责 LangGraph 多步编排、文档解析与 RAG 检索重排、LiteLLM 多模型适配、向 Java 网关发起业务工具回调，以及 **`app/skills/` 执行层**（`loader.py` 按需拉取/缓存租户可用 Skill 并动态注入提示词与工具集；`builtin/` 维护平台通用内置 Skill 模板与脚本）。
* **`agent-spring-boot-starter`（企业接入 SDK）**：打包为轻量级 Maven JAR，供外部 Java 工程直接引入。封装 HTTP/SSE 通信、鉴权头注入、TraceId 透传、`@AgentTool` 自动扫描上报，并可选支持自动扫描企业工程 `resources/agent-skills/*.md` 同步上报自定义 Skill。
* **`demo-business-java`（外部模拟业务方）**：与中台平级的独立项目，仅通过 `pom.xml` 引入 Starter（不依赖任何中台服务端源码），用于模拟多租户差异化业务诉求并验证端到端联调。

## 4. 核心业务链路设计

### 4.1 链路一：`@AgentTool` 与企业自定义 Skill 注册链路

1. 企业在本地业务方法上添加 `@AgentTool(name, description)` 注解；如需通过代码仓库管理业务 SOP，可在 `resources/agent-skills/` 下编写对应的 Markdown 格式 Skill 文件。
2. 企业应用启动时，Starter 中的扫描器自动解析 `@AgentTool` 的方法签名与入参 JSON Schema，并读取本地自定义 Skill 定义。
3. Starter 自动暴露受保护的本地回调端点（如 `/internal/agent/tool/invoke`），携带 `API Key` 将工具元数据、回调地址及自定义 Skill 一并上报至 `agent-gateway-java`。
4. Java 网关校验租户身份后，持久化至 PostgreSQL（同时支持运维人员直接在 Java 管控层动态编辑 Skill SOP 与 Tool 绑定关系），并刷新 Redis 缓存。

### 4.2 链路二：正向多租户 RAG / SSE 流式对话与 Skill 渐进加载链路

1. 业务方通过 `AgentClient` 发起对话请求，传入 `userId`、`sessionId`、用户问题及业务透传上下文。
2. `agent-gateway-java` 执行前置拦截链：
   * 校验 `API Key` 并解析 `tenantId`；
   * 基于 Redis 令牌桶校验租户级 QPS 限流与剩余 Token 配额；
   * 生成或延续全局 `TraceId`。
3. 网关通过非阻塞 `WebClient` 向 `agent-engine-python` 发起流式请求，透传 `tenantId`、`TraceId` 及该租户已启用 Skill 的**轻量级目录（仅含名称与一句话触发描述）**。
4. Python 引擎在 LangGraph 路由节点完成意图识别：
   * 若命中特定 Skill，通过 `app/skills/loader.py` 按需加载该 Skill 的完整 SOP 指令，并仅挂载其绑定的 Tool 子集；
   * 按需执行 `pgvector` 向量检索（强制附带 `WHERE tenant_id = ?` 过滤），拼装上下文后通过 LiteLLM 调用目标大模型。
5. Python 引擎通过 FastAPI `StreamingResponse` 逐块输出 SSE 事件；Java 网关实时透传给业务方，并在流结束或异常终止时，异步记录输入/输出 Token 数与耗时至审计表。

### 4.3 链路三：反向业务工具回调链路（权限透传与防重）

1. 在 Skill SOP 指导下的多步推理中，Python 引擎判定需要调用某企业业务工具（如 `queryOrder`），生成带唯一 `callId` 的工具调用请求，发回 `agent-gateway-java` 内部回调接口。
2. `agent-gateway-java` 执行安全与防呆校验：
   * **权限校验**：验证该工具是否归属于当前 `tenantId` 且在当前会话授权范围内，防止跨租户越权调用；
   * **幂等防重**：使用 Redisson 对 `tool_lock:{tenantId}:{callId}` 加分布式锁，拦截大模型重试或网络抖动导致的重复执行（对写操作尤为关键）。
3. 校验通过后，Java 网关携带签名、当前 `userId` 上下文及 `TraceId`，回调企业业务方的 Starter 托管端点。
4. Starter 验签后反射调用本地对应的 `@AgentTool` 方法，将结果返回给 Java 网关 → 回传至 Python 引擎 → LangGraph 将工具结果纳入下一轮推理并继续流式输出最终答案。

## 5. 关键技术专题设计

### 5.1 Skill 两段式渐进加载与热更新机制

* **避免上下文膨胀**：不在首轮请求中将租户全部 Skill 的完整 SOP 塞入 System Prompt，而是仅透传轻量级目录（名称 + 触发描述）；仅当意图命中时才展开对应 Skill 全文并挂载其绑定工具，大幅降低 Token 消耗并提升模型指令遵循度。
* **配置热更新**：Skill 的 SOP 文本、版本与工具绑定关系由 Java 管控层统一持久化并缓存在 Redis 中。业务规则变更时，直接更新 Java 侧配置并失效缓存即可生效，**无需重启 Python 引擎，也无需企业业务方重新发版**。

### 5.2 SSE 非阻塞流式代理与断连中止

* **防线程打满**：Java 侧采用 Spring WebFlux `WebClient` 响应式流对接 Python 引擎，避免传统阻塞式 HTTP 客户端在高并发长连接场景下耗尽 Tomcat 工作线程。
* **断连级联中止**：当上游业务方或前端主动关闭 SSE 连接时，Java 网关通过响应式 `doOnCancel` 回调立即取消对 Python 引擎的订阅；Python 侧通过 FastAPI `request.is_disconnected()` 检测到断连后，立刻中断大模型流式生成，避免无效 Token 扣费。

### 5.3 多租户数据隔离策略

* **逻辑隔离优先**：所有核心业务表（工具表、Skill 定义与绑定表、知识库文档表、Token 审计表）及 `pgvector` 向量表统一包含 `tenant_id` 字段。
* **强制上下文注入**：Java 侧通过 MyBatis-Plus 多租户插件自动拼接 `tenant_id` 条件；Python 侧在检索向量表与拉取 Skill 时强制校验并绑定请求头传入的 `tenant_id`，杜绝租户间数据与技能配置串读。

### 5.4 稳定性与容错治理

* **租户级限流与隔离**：基于 Redis + Lua（或 Redisson `RRateLimiter`）实现按 `tenantId` 维度的令牌桶限流，防止单个高频文档问答租户拖垮交易类核心租户。
* **跨语言熔断与降级**：在 Java 侧调用 Python 引擎的客户端层接入 Resilience4j，配置连接超时、读超时及慢调用比例熔断器；当 Python 引擎异常或超时时，快速返回标准化降级提示，避免雪崩。

### 5.5 跨语言全链路可观测性

* 基于 **Micrometer Tracing + OpenTelemetry** 遵循 W3C Trace Context 规范（`traceparent` 请求头）。
* 一条请求的完整链路（`Starter → Java Gateway → Python Engine → Skill 加载 / LLM / 反向回调 Java Gateway → 企业业务方法`）共享同一个 `TraceId`，并在日志中统一输出，便于定位慢请求发生在 RAG 检索、模型首字延迟（TTFT）还是企业回调环节。

## 6. 核心技术栈选型

| 所属层级 | 核心技术栈 | 选型考量 |
| ----- | ----- | ----- |
| **Java 管控中台** | JDK 17、Spring Boot 3、MyBatis-Plus | 企业级主流基座，模块化单体研发效率高，内置多租户插件支持。 |
| **流式代理与容错** | Spring WebFlux (`WebClient`)、Resilience4j | 非阻塞 SSE 转发防线程阻塞；轻量级超时、熔断与降级能力。 |
| **缓存、限流与锁** | Redis、Redisson | 支撑租户级限流、工具回调幂等分布式锁、热点 Tool/Skill 元数据缓存。 |
| **企业接入 SDK** | Spring Boot AutoConfiguration、自定义注解 | 实现"引包 + 配 YAML 即可接入"与 `@AgentTool`/Skill 自动扫描注册。 |
| **Python 执行引擎** | Python 3.11+、FastAPI、Uvicorn | 异步高并发性能优异，原生支持 SSE 流式输出与 Pydantic 强类型校验。 |
| **Agent 与 RAG** | LangGraph、LiteLLM、PyMuPDF | 可控状态机式多步编排与 Skill 路由；统一适配多模型；高效解析 PDF。 |
| **统一数据存储** | PostgreSQL 16 (`pgvector`) | 一库两用，同时存储关系型业务/Skill 数据与向量索引，省去独立向量库运维成本。 |
| **可观测性** | Micrometer Tracing、OpenTelemetry | 打通 Java 与 Python 跨语言 `TraceId` 透传与指标采集。 |

## 7. 部署拓扑与演进规划

* **开发与联调阶段（无容器轻量化启动）**：本地直接运行 PostgreSQL 16（含 `pgvector`）、Redis，分别以原生进程启动 `agent-engine-python`（如 `8000` 端口）与 `agent-gateway-java`（如 `8080` 端口）；`agent-spring-boot-starter` 通过 `mvn clean install` 安装至本地仓库，由平级的 `demo-business-java` 引入联调。
* **容器化与压测收尾阶段**：待核心业务链路、Skill 渐进加载、SDK 与稳定性治理全部验证通过后，再统一补充 Docker Compose 编排脚本，并对流式代理与限流链路开展压测及故障注入演练。
