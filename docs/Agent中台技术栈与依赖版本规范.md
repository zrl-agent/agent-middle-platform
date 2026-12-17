# Agent 中台技术栈与依赖版本规范

| 文档属性 | 说明 |
| --- | --- |
| **项目名称** | `agent-middle-platform`（跨语言企业级 Agent 接入与治理中台） |
| **文档版本** | v1.0 |
| **核验基准日期** | 2026-12-17 |
| **适用范围** | `agent-gateway-java`、`agent-spring-boot-starter`、`agent-engine-python` 及本地/容器基础设施环境 |
| **关联文档** | [跨语言企业级 Agent 中台系统架构设计文档](./跨语言企业级Agent中台系统架构设计文档.md)、[Agent 中台项目目录结构与联调说明](./Agent中台项目目录结构与联调说明.md) |

---

## 1. 全局基线与构建规范

以下为核心锁定基线，所有子模块与第三方依赖版本均围绕本表做兼容性对齐：

| 类别 | 配置项 | 锁定版本 / 约定值 | 约束方式 |
| --- | --- | --- | --- |
| **项目标识** | Maven `groupId` | `com.zrl.agent` | 根 `pom.xml` 及所有 Java 子模块 |
| | Java 基础包名 | `com.zrl.agent`（Gateway） / `com.zrl.agent.sdk`（Starter） | 正式初始化代码时将占位目录 `com/xxx/agent` 迁至 `com/zrl/agent` |
| | 项目初始版本 | `0.1.0-SNAPSHOT`（Java） / `0.1.0`（Python） | 语义化版本管理 |
| **Java 侧基线** | JDK | `17` | `java.version=17`、`maven.compiler.release=17` |
| | Maven | `3.9.9` | `maven-enforcer-plugin` 校验 + `.mvn/wrapper/maven-wrapper.properties` 锁定 |
| | Spring Boot | `3.5.9` | 根 `pom.xml` 继承 `spring-boot-starter-parent:3.5.9` |
| **Python 侧基线** | Python | `3.13.12` | `.python-version` 锁定 `3.13.12`；`pyproject.toml` 声明 `requires-python = ">=3.13,<3.14"` |
| | Python 包管理 | `uv`（兼容 `pip`） | PEP 621 `pyproject.toml` + `uv.lock` 锁精确传递依赖 |
| **基础设施基线** | PostgreSQL | `16`（含 `pgvector` 扩展） | 业务/Skill/Tool 元数据与向量检索一库两用 |
| | Redis | `8.0` | 租户限流、Redisson 回调幂等锁、Skill 元数据缓存 |

---

## 2. Java 侧依赖版本清单

### 2.1 父工程统一管理（根 `pom.xml`）

父工程继承 `org.springframework.boot:spring-boot-starter-parent:3.5.9`，在 `<properties>` 与 `<dependencyManagement>` 中统一声明以下非 Boot BOM 托管组件及构建插件版本：

| 组件 / 插件 | Maven 坐标 | 推荐版本 | 适配与稳定性说明 |
| --- | --- | --- | --- |
| **Spring Boot Parent** | `org.springframework.boot:spring-boot-starter-parent` | `3.5.9` | 托管 Spring Web/WebFlux、Data Redis、PostgreSQL JDBC、Flyway、Actuator、Micrometer Tracing、OTel OTLP、Lombok、JUnit 5 等核心版本 |
| **MyBatis-Plus Starter** | `com.baomidou:mybatis-plus-spring-boot3-starter` | `3.5.19` | Spring Boot 3 线最新稳定版，兼容 JDK 17 与 Boot `3.5.9` |
| **MyBatis-Plus JSqlParser** | `com.baomidou:mybatis-plus-jsqlparser` | `3.5.19` | MyBatis-Plus 3.5.9+ 拆分出的独立模块，多租户插件（`TenantLineInnerInterceptor`）与分页插件必需 |
| **Redisson Starter** | `org.redisson:redisson-spring-boot-starter` | `4.9.0` | 最新稳定版，完整适配 **Redis 8.0**；配合 Boot `3.5.9` 须排除默认 `redisson-spring-data-42` |
| **Redisson Spring Data 3.5** | `org.redisson:redisson-spring-data-35` | `4.9.0` | Redisson 官方提供的 Spring Boot 3.5 / Spring Data Redis 3.5 适配模块 |
| **Resilience4j Boot 3** | `io.github.resilience4j:resilience4j-spring-boot3` | `2.4.0` | JDK 17 + Spring Boot 3 线最新稳定版（Resilience4j 3.x 要求 JDK 21） |
| **Resilience4j Reactor** | `io.github.resilience4j:resilience4j-reactor` | `2.4.0` | 与 WebFlux `WebClient` 响应式流集成熔断、超时与降级 |
| **SpringDoc OpenAPI** | `org.springdoc:springdoc-openapi-starter-webmvc-ui` | `2.10.2`（备选 `2.8.17`） | Spring Boot 3.5 线最新稳定版（v3.x 仅支持 Boot 4）；若追求更长社区验证周期可选 `2.8.17` |
| **Maven Enforcer Plugin** | `org.apache.maven.plugins:maven-enforcer-plugin` | `3.7.0` | 构建期校验 JDK `>=17` 与 Maven `>=3.9.9` |

### 2.2 `agent-gateway-java` 模块依赖清单

* **Artifact 坐标**：`com.zrl.agent:agent-gateway-java:0.1.0-SNAPSHOT`

| 功能域 | 依赖坐标 | 版本来源 | 用途 |
| --- | --- | --- | --- |
| **Web 与 SSE 流式代理** | `org.springframework.boot:spring-boot-starter-web` | Boot BOM | 对外统一 HTTP API 与传统阻塞组件兼容（Tomcat） |
| | `org.springframework.boot:spring-boot-starter-webflux` | Boot BOM | 提供非阻塞 `WebClient` 对接 Python 引擎 SSE 流式输出及断连取消 |
| | `org.springframework.boot:spring-boot-starter-validation` | Boot BOM | 请求入参 Bean Validation 校验 |
| | `org.springframework.boot:spring-boot-starter-aop` | Boot BOM | 支撑 Resilience4j 注解与切面治理 |
| **数据持久层与迁移** | `com.baomidou:mybatis-plus-spring-boot3-starter` | 父 POM (`3.5.19`) | ORM 与多租户自动条件注入 |
| | `com.baomidou:mybatis-plus-jsqlparser` | 父 POM (`3.5.19`) | 多租户 / 分页 SQL 解析器 |
| | `org.postgresql:postgresql` | Boot BOM | PostgreSQL 16 JDBC 驱动 |
| | `org.flywaydb:flyway-core` | Boot BOM | 数据库 Schema 版本化迁移 |
| | `org.flywaydb:flyway-database-postgresql` | Boot BOM | Flyway PostgreSQL 数据库插件 |
| **缓存、限流与分布式锁** | `org.springframework.boot:spring-boot-starter-data-redis` | Boot BOM | Spring Redis 模板与基础缓存支持 |
| | `org.redisson:redisson-spring-boot-starter`（排除 `redisson-spring-data-42`） | 父 POM (`4.9.0`) | 租户级限流、反向回调幂等分布式锁、热点缓存 |
| | `org.redisson:redisson-spring-data-35` | 父 POM (`4.9.0`) | 显式对齐 Spring Boot `3.5.9` |
| **容错与熔断** | `io.github.resilience4j:resilience4j-spring-boot3` | 父 POM (`2.4.0`) | 跨语言调用超时、熔断与降级配置 |
| | `io.github.resilience4j:resilience4j-reactor` | 父 POM (`2.4.0`) | 响应式 `Mono`/`Flux` 熔断装饰器 |
| **可观测性与健康检查** | `org.springframework.boot:spring-boot-starter-actuator` | Boot BOM | 健康检查、指标与熔断器状态暴露 |
| | `io.micrometer:micrometer-tracing-bridge-otel` | Boot BOM | W3C `traceparent` 跨语言 TraceId 透传 |
| | `io.opentelemetry:opentelemetry-exporter-otlp` | Boot BOM | OTLP 链路数据导出 |
| **接口文档** | `org.springdoc:springdoc-openapi-starter-webmvc-ui` | 父 POM (`2.10.2`) | OpenAPI 3 / Swagger UI 调试文档 |
| **编译与测试** | `org.projectlombok:lombok`（`optional=true`） | Boot BOM | 精简样板代码 |
| | `org.springframework.boot:spring-boot-starter-test`（`scope=test`） | Boot BOM | 单元测试与集成测试 |

### 2.3 `agent-spring-boot-starter` 模块依赖清单

* **Artifact 坐标**：`com.zrl.agent:agent-spring-boot-starter:0.1.0-SNAPSHOT`
* **依赖设计原则**：保持极简与低侵入，尽量通过 `optional=true` 声明外部容器或能力依赖，避免污染接入方（如 `demo-business-java`）的依赖树。

| 依赖坐标 | 版本来源 | Scope / 标记 | 用途 |
| --- | --- | --- | --- |
| `org.springframework.boot:spring-boot-starter` | Boot BOM | `compile` | 基础自动装配与日志门面 |
| `org.springframework.boot:spring-boot-autoconfigure` | Boot BOM | `compile` | `AutoConfiguration.imports` 自动装配支持 |
| `org.springframework.boot:spring-boot-configuration-processor` | Boot BOM | `optional=true` | 生成 `spring-configuration-metadata.json`，提供 YAML 提示 |
| `org.springframework.boot:spring-boot-starter-webflux` | Boot BOM | `optional=true` | `AgentClient` 非阻塞 SSE 流式调用（按需启用） |
| `org.springframework.boot:spring-boot-starter-web` | Boot BOM | `optional=true` | 暴露受保护本地回调端点 `/internal/agent/tool/invoke` |
| `io.micrometer:micrometer-tracing` | Boot BOM | `optional=true` | 业务侧向中台透传 W3C `traceparent` |
| `org.projectlombok:lombok` | Boot BOM | `optional=true` | 编译期样板代码生成 |
| `org.springframework.boot:spring-boot-starter-test` | Boot BOM | `test` | Starter 自动装配单元测试 |

### 2.4 Java 侧兼容性与避坑备忘

1. **Redisson `4.9.0` 搭配 Spring Boot `3.5.9`**：
   * `redisson-spring-boot-starter:4.9.0` 默认传递引入面向 Spring Boot 4.2 的 `redisson-spring-data-42`，必须在 `pom.xml` 中排除 `redisson-spring-data-42` 并显式声明 `org.redisson:redisson-spring-data-35:4.9.0`。
   * Redisson 4.x 编译期依赖 Netty 4.2，而 Spring Boot `3.5.9` BOM 锁定 Netty 4.1；在默认 NIO / epoll / kqueue 传输模式下完全兼容，**请勿开启 `TransportMode.IO_URING`**（`io_uring` 传输模式依赖 Netty 4.2 API）。
2. **MyBatis-Plus 多租户插件依赖**：
   * 自 3.5.9 起默认不再内置 `jsqlparser`，必须在 `agent-gateway-java` 显式引入同版本的 `com.baomidou:mybatis-plus-jsqlparser:3.5.19`，否则启用 `TenantLineInnerInterceptor` 时会出现类缺失异常。
3. **Resilience4j 大版本边界**：
   * Resilience4j `3.x` 要求 JDK 21，本项目基线为 JDK 17，因此锁定 `2.4.0`（2.x 线最新稳定版）。
4. **SpringDoc OpenAPI 版本线**：
   * `3.x` 仅支持 Spring Boot 4；Spring Boot `3.5.9` 须使用 `2.x`（推荐 `2.10.2`，若遇个别组件冲突可无缝回退至 `2.8.17`）。

---

## 3. Python 侧依赖版本清单（`agent-engine-python`）

### 3.1 运行时与包管理约定

* **目标 Python 版本**：`3.13.12`（`agent-engine-python/.python-version`）
* **`pyproject.toml` 声明**：`requires-python = ">=3.13,<3.14"`
* **版本锁定策略**：`pyproject.toml` 使用语义化下限 + 主版本上限约束，配合 `uv lock` 生成 `uv.lock` 锁定精确传递依赖版本，兼顾升级灵活性与多机环境一致性。

### 3.2 核心运行依赖（`[project.dependencies]`）

| 分类 | PyPI 包名 | 推荐版本约束 | 核验最新稳定版 | 用途与 Python 3.13 适配说明 |
| --- | --- | --- | --- | --- |
| **Web 与 ASGI** | `fastapi` | `>=0.168.1,<1.0.0` | `0.168.1` | 内部调度 API 与 SSE `StreamingResponse` |
| | `uvicorn[standard]` | `>=0.58.0,<1.0.0` | `0.58.0` | 高性能 ASGI 服务器（含 `uvloop` / `httptools`） |
| | `httpx` | `>=0.29.0,<1.0.0` | `0.29.0` | 异步 HTTP 客户端，用于向 Java 网关发起工具反向回调 |
| **校验与配置** | `pydantic` | `>=2.14.4,<3.0.0` | `2.14.4` | 强类型请求/响应契约校验（完整支持 Python 3.13–3.15） |
| | `pydantic-settings` | `>=2.16.4,<3.0.0` | `2.16.4` | 环境变量与配置文件加载 |
| **Agent 与多模型** | `langgraph` | `>=1.2.25,<2.0.0` | `1.2.25` | 多步状态机式 Agent 编排与 Skill 路由（1.1+ 原生支持 Python 3.13） |
| | `litellm` | `>=1.114.0,<2.0.0` | `1.114.0` | 多模型统一路由（支持 Python 3.13，且已规避历史供应链安全版本） |
| **RAG / 文档 / 存储** | `pymupdf` | `>=2.2,<3.0` | `2.2` | 高性能 PDF 文档解析（支持 Python 3.11–3.15，已修复 1.27.x 内存泄漏与安全漏洞） |
| | `pgvector` | `>=0.5.1,<1.0.0` | `0.5.1` | PostgreSQL `pgvector` 向量类型 Python 适配 |
| | `psycopg[binary,pool]` | `>=3.3.9,<4.0.0` | `3.3.9` | Psycopg 3 原生异步 PostgreSQL 驱动 + 连接池（支持 Python 3.10–3.15） |
| | `redis` | `>=8.2.0,<9.0.0` | `8.2.0` | `redis-py` 8.x，原生支持 **Redis 8.0**（用于读取 Java 管控层下发的 Skill 热更新缓存） |
| **可观测性** | `opentelemetry-api` | `>=1.46.2,<2.0.0` | `1.46.2` | OpenTelemetry Python API |
| | `opentelemetry-sdk` | `>=1.46.2,<2.0.0` | `1.46.2` | OpenTelemetry Python SDK |
| | `opentelemetry-exporter-otlp` | `>=1.46.2,<2.0.0` | `1.46.2` | OTLP 链路导出器 |
| | `opentelemetry-instrumentation-fastapi` | `>=0.67b2,<1.0` | `0.67b2` | FastAPI 自动埋点与上游 `traceparent` 提取 |
| | `opentelemetry-instrumentation-httpx` | `>=0.67b2,<1.0` | `0.67b2` | `httpx` 反向回调请求自动注入 `traceparent` |

### 3.3 开发与测试依赖（`[dependency-groups] dev`）

| PyPI 包名 | 推荐版本约束 | 核验最新稳定版 | 用途 |
| --- | --- | --- | --- |
| `pytest` | `>=9.2.0,<10.0.0` | `9.2.0` | 单元测试框架 |
| `pytest-asyncio` | `>=1.5.0,<2.0.0` | `1.5.0` | 异步测试支持（避开 `2.0.0a1` 预发布版） |
| `ruff` | `>=0.17.7,<1.0.0` | `0.17.7` | 极速 Python Lint 与代码格式化 |

### 3.4 Python 侧安全与兼容备忘

1. **LiteLLM 版本安全基线**：严禁回退至历史上存在供应链/安全事件的 `1.82.7`、`1.82.8` 及 `1.107.0`，统一使用 `>=1.114.0` 洁净版本。
2. **PyMuPDF 2.x 导入规范**：代码编写时统一使用 `import pymupdf`，不再使用已弃用的 `import fitz`。
3. **OpenTelemetry 版本配套**：Python 侧 `opentelemetry-sdk`（`1.46.x`）与 `opentelemetry-instrumentation-*`（`0.67b*`）为成套发布关系，升级时需同步升级，避免依赖解析冲突。

---

## 4. 基础设施与本地联调版本规范

| 中间件 / 服务 | 推荐版本 | 推荐容器镜像（后续容器化阶段） | 本地联调默认端口 | 用途说明 |
| --- | --- | --- | --- | --- |
| **PostgreSQL + pgvector** | PostgreSQL `16` + `pgvector` `0.8.x`（或 `1.0.0`） | `pgvector/pgvector:pg16` | `5432` | 业务表、Tool/Skill 配置、Token 审计与向量索引一库两用 |
| **Redis** | Redis `8.0` | `redis:8.0` | `6379` | 租户限流、Redisson 回调幂等锁、Skill 热更新缓存 |
| **agent-gateway-java** | `0.1.0-SNAPSHOT` | —（开发期原生进程启动） | `8080` | Java 管控中台服务端 |
| **agent-engine-python** | `0.1.0` | —（开发期原生进程启动） | `8000` | Python 无状态执行引擎服务端（仅内网对 Gateway 开放） |

---

## 5. 后续正式配置与验收清单（Checklist）

开始正式初始化工程配置时，按本规范依次落地并执行验证：

1. **Java 工程配置**
   * 新增根 `pom.xml`、`.mvn/wrapper/maven-wrapper.properties`（锁 Maven `3.9.9`）与根 `.gitignore`。
   * 新增 `agent-gateway-java/pom.xml`、`agent-spring-boot-starter/pom.xml`。
   * 将 Java 骨架包目录从 `com/xxx/agent` 调整为 `com/zrl/agent`。
   * **验收命令**：
     * `mvn dependency:tree -Dincludes=org.redisson`（确认无 `redisson-spring-data-42` 残留，仅解析 `redisson-spring-data-35:4.9.0`）
     * `mvn test-compile`（确认 JDK 17 目标编译与全部依赖树解析通过）
2. **Python 工程配置**
   * 新增 `agent-engine-python/pyproject.toml` 与 `agent-engine-python/.python-version`（`3.13.12`）。
   * **验收命令**：
     * `uv lock`（确认在 Python `3.13.12` 下所有直接与传递依赖零冲突解析并生成锁文件）
     * `uv sync --dev`（确认全部运行与开发依赖可正常安装并导入）
