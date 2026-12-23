# 舆情分析多智能体平台（sentiment-agents）

基于 FastAPI + LangGraph 的舆情分析多智能体后端。系统围绕研究主题组织多个智能体协同工作，完成资料检索、证据分析、讨论归纳与研报生成，并通过 SSE 向前端实时推送研究进度。

## 核心能力

- **多智能体协作**：`HostAgent`（主持人）、`InsightAgent`（深度分析/证据检索）、`MediaAgent`（媒体与联网搜索）由 `OrchestratorResearchAgent` 协同编排。
- **研究任务处理**：支持提交研究任务、查询研究结果、查看讨论区发言记录。
- **证据检索**：InsightAgent 支持数据库与向量检索工具；可通过配置启用 Milvus 向量检索与章节语义路由。
- **报告生成**：报告引擎支持生成、持久化并下载 Markdown / HTML 格式的研报。
- **实时进度**：提供 `/api/events/stream` SSE 事件流，推送研究/报告生成进度。
- **配置接口**：支持查询系统配置信息。

## 技术栈

- Python 3.11+
- FastAPI、Uvicorn、SSE（sse-starlette）
- LangGraph、LangChain、OpenAI 兼容模型接口
- SQLAlchemy、aiomysql、PyMySQL（MySQL 舆情库）
- Milvus / pymilvus（可选向量检索）
- pydantic-settings、python-dotenv、loguru
- mistune（Markdown 渲染）、jieba（中文分词）
- 可选本地模型扩展：PyTorch、Transformers、sentence-transformers、FlagEmbedding

## 目录结构

```text
sentiment-agents/
├── fest/
│   ├── main.py                      # 启动入口
│   ├── app/
│   │   ├── app.py                   # FastAPI 应用与路由注册
│   │   ├── dependencies.py          # 生命周期与依赖
│   │   ├── exceptions/              # 异常处理
│   │   ├── routers/
│   │   │   ├── rest/                # /api/research、/api/host、/api/report、/api/config
│   │   │   └── sse/                 # /api/events/stream 实时事件流
│   │   ├── schemas/                 # 请求/响应模型
│   │   └── services/                # 研究、报告、主持人、生命周期等服务
│   └── engines/
│       ├── contract/                # 配置、状态、事件、证据等契约
│       ├── orchestrator/            # 研究任务多智能体编排
│       ├── host_agent/              # 主持人 Agent
│       ├── insight_agent/           # 洞察 Agent（tools/db、tools/vector）
│       ├── media_agent/             # 媒体 Agent（web_search）
│       ├── report_engine/           # 报告生成与渲染
│       ├── common/                  # LLM、重试、任务、报告持久化等公共能力
│       └── prompts/                 # 各类提示词
├── pyproject.toml
└── uv.lock
```

## 配置说明

服务在项目根目录读取 `.env` 文件（由 `fest/engines/contract/settings.py` 中的 `Settings` 加载）。常用环境变量包括：

- **服务监听**：`HOST`（默认 `0.0.0.0`）、`PORT`（默认 `5000`）
- **数据库**：`DB_HOST`、`DB_PORT`、`DB_USER`、`DB_PASSWORD`、`DB_NAME`（默认 `media_crawler`）
- **模型配置**（按角色分别配置）：
  - `HOST_AGENT_API_KEY` / `HOST_AGENT_BASE_URL` / `HOST_AGENT_MODEL_NAME` / `HOST_AGENT_MODEL_PROVIDER`
  - `INSIGHT_AGENT_API_KEY` / `INSIGHT_AGENT_BASE_URL` / `INSIGHT_AGENT_MODEL_NAME` / `INSIGHT_AGENT_MODEL_PROVIDER`
  - `MEDIA_AGENT_API_KEY` / `MEDIA_AGENT_BASE_URL` / `MEDIA_AGENT_MODEL_NAME` / `MEDIA_AGENT_MODEL_PROVIDER`
  - `REPORT_ENGINE_API_KEY` / `REPORT_ENGINE_BASE_URL` / `REPORT_ENGINE_MODEL_NAME` / `REPORT_ENGINE_MODEL_PROVIDER`
- **联网搜索**：`ANSPIRE_API_KEY`、`ANSPIRE_BASE_URL`
- **向量检索（可选）**：`INSIGHT_VECTOR_ENABLED`、`MILVUS_URI`、`MILVUS_DB_NAME`、`MILVUS_INSIGHT_COLLECTION`、`INSIGHT_EMBEDDING_MODEL`、`INSIGHT_EMBEDDING_DEVICE`、`INSIGHT_DENSE_DIM`
- **运行目录**：`RUNTIME_DIR`、`LOG_DIR`（默认位于项目 `var/` 下）

## 启动方式

### 1. 环境准备

- Python 3.11+ 与 `uv`
- 准备 MySQL 数据库及对应库表（默认库名 `media_crawler`，可通过 `DB_NAME` 调整）
- 如需本地向量化/重排，可安装 `ml` 扩展依赖
- 在项目根目录创建 `.env` 并填写数据库与各角色模型 API Key 等配置

### 2. 安装依赖并启动

```bash
# 基础依赖
uv sync

# 如需本地 Embedding / Rerank 等 ML 依赖
# uv sync --extra ml

# 启动服务（默认 http://localhost:5000）
uv run uvicorn fest.app.app:app --host 0.0.0.0 --port 5000
```

### 3. 主要接口

- `POST /api/research`：开始研究任务
- `GET /api/research/results`：获取研究结果
- `GET /api/host/discussion`：获取讨论区发言记录
- `POST /api/report/generate`：生成报告
- `GET /api/report/status`、`/api/report/result/{generation_id}`、`/api/report/download/{generation_id}/{file_type}`：报告状态、结果与下载
- `GET /api/events/stream`：SSE 实时进度流
- `GET /api/config`、`POST /api/config`：系统配置读取/更新
