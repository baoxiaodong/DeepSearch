# DeepSearch · 多智能体深度研究助手

基于 LangGraph + 通义千问（Qwen）构建的多智能体研究系统。支持「直答」与「深度研究」两种模式，集成 Web 检索、本地知识库（Milvus RAG）、长短期记忆，并提供 FastAPI 后端与 Vue 3 前端的端到端对话体验。

## 功能特性

- **意图路由**：自动判断用户问题走「快速直答」还是「多智能体深度研究」链路。
- **多智能体协作**：规划 → Web 检索 / 本地 RAG 检索 → 证据评估 → 分析 → 反思 → 撰写，分工明确。
- **检索增强（RAG）**：基于 DashScope Embeddings + Milvus 的本地知识库检索。
- **记忆系统**：短期记忆（会话）与长期记忆（语义 / 情节），支持 Redis、PostgreSQL，并在不可用时自动降级。
- **流式输出**：后端通过 SSE 推送每个节点的执行进度，前端实时渲染。

## 技术栈

- **编排**：LangGraph、LangChain
- **大模型**：通义千问（Qwen，DashScope）
- **后端**：FastAPI、Uvicorn
- **向量库**：Milvus（langchain-milvus）
- **存储**：PostgreSQL、Redis、SQLite（降级兜底）
- **前端**：Vue 3、Vite、TypeScript

## 目录结构

```text
deep_research/
├── main.py                  # CLI 入口，引导 sys.path 并调用 mult_agents 主流程
├── config.json              # 全局配置（密钥留空，运行时由 .env 覆盖）
├── .env.example             # 环境变量模板
├── requirements.txt         # Python 依赖
├── app/
│   ├── app_main.py          # FastAPI 应用入口（create_app）
│   ├── backend/             # Web 后端：路由、服务、模型、配置
│   │   ├── router/          # health / research 路由
│   │   ├── service/         # 工作流服务（单例）
│   │   ├── schemas/         # 请求/响应模型
│   │   └── config/          # 后端运行配置
│   └── mult_agents/         # 多智能体内核
│       ├── graph.py         # LangGraph 工作流编排
│       ├── nodes.py         # 各节点实现
│       ├── tools.py         # 工具集（检索、抽取等）
│       ├── prompts.py       # 各智能体提示词
│       ├── state.py         # 工作流状态定义
│       ├── config.py        # AppConfig 配置加载
│       ├── memory/          # 长短期记忆管理
│       └── rag/             # Milvus RAG（core.py + ingest.py）
└── front/agent_front/       # Vue 3 + Vite 前端单页对话
```

## 工作流链路

```text
START
  └─ intent（意图路由）
        ├─ direct  → direct_answer → END         快速直答
        └─ plan    → web_search / local_rag       深度研究
                        └─ deep_dive（证据评估）
                              └─ analyze（分析）
                                    ├─ reflect → 回到检索   证据不足时反思补检
                                    └─ write → END          产出研究报告
```

## 快速开始

### 1. 准备环境变量

复制模板并填入真实密钥（`.env` 已被 `.gitignore` 排除，不会提交）：

```bash
cp .env.example .env
```

在 `.env` 中至少填写：

```text
DASHSCOPE_API_KEY=你的-DashScope-API-Key
MODEL=qwen-plus
```

> 说明：模型需选择 DashScope **Generation 接口**支持的型号（如 `qwen-plus`、`qwen-turbo`、`qwen-max`）。若要使用走 Responses API 的新模型，需要将 LLM 接入改为 DashScope 的 OpenAI 兼容接口。

### 2. 安装后端依赖

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows
pip install -r requirements.txt
```

### 3. 导入本地知识库（可选）

```bash
python .\app\mult_agents\rag\ingest.py
```

### 4. 启动后端

```bash
python .\app\app_main.py
# 默认监听 http://0.0.0.0:8000
```

### 5. 启动前端

```bash
cd front/agent_front
npm install
npm run dev
```

## 接口说明

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/health` | 健康检查 |
| POST | `/api/v1/research/run` | 同步执行研究，返回最终结果 |
| POST | `/api/v1/research/stream` | SSE 流式执行，逐节点推送进度 |

## 依赖服务说明

- **Milvus**：本地知识库检索；不可用时检索环节降级。
- **PostgreSQL / Redis**：记忆与 checkpointer 存储；不可用时自动降级到内存 / SQLite。

以上服务均为可选增强项，缺失时系统仍可运行核心问答链路。

## 安全提示

- 真实密钥只写在本地 `.env`，切勿提交到仓库。
- `config.json` 与 `.env.example` 中的密钥字段保持为空，仅作模板。