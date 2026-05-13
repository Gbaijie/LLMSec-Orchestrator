# LogiSec · 智能安全运营分析平台
LogiSec 是一款面向现代安全运维团队（SOC）的**多智能体协同分析平台**，融合 RAG 检索增强、流式推理与可解释证据链，帮助分析师快速处理海量安全日志、威胁情报和告警事件。

---

## ✨ 核心特性
- **多智能体协同推理** – RAG 检索、联网搜索、综合研判三智能体并行协作，SSE 流式输出推理过程。
- **混合检索与证据链** – 向量检索 + 关键词召回 + 重排序，输出可追溯的证据链和聚合分析结果。
- **多格式日志接入** – 支持 JSONL、XML、YAML、CSV、Excel、Word、纯日志文本等多种数据格式入向量库。
- **开放式模型路由** – 集成 OpenAI API、DeepSeek、硅基流动、Ollama、MiniMax 等多种大模型 Provider，支持本地/远程灵活切换。
- **流式分析终端** – 类 Cursor 的交互体验：会话管理、消息编辑、重新生成、附件上传、过程面板。
- **可视化安全仪表盘** – 基于 ECharts + Three.js 的态势感知看板，支持日志分布、事件趋势下钻。
- **开箱即用** – 提供完整的前后端分离工程，支持 Docker 或裸机快速部署。

---

## 🧠 技术架构
```text
┌─────────────────────────────────────────────────────────┐
│                     Vue 3 + Pinia + Naive UI            │
│   (分析终端、仪表盘、知识库管理、配置面板)                  │
└─────────────────────────┬───────────────────────────────┘
                          │ WebSocket / SSE
┌─────────────────────────▼───────────────────────────────┐
│           Django + django-ninja (异步 API 网关)          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │
│  │ 会话引擎     │  │ 模型路由器   │  │ 智能体调度器     │  │
│  └─────────────┘  └─────────────┘  └─────────────────┘  │
└─────────┬───────────────┬─────────────────┬─────────────┘
          │               │                 │
┌─────────▼───────┐ ┌─────▼─────┐      ┌─────▼─────┐
│  ChromaDB       │ │ Ollama    │      │ 联网搜索   │
│  (向量存储)      │ │ (本地模型) │      │ (博查 API)│
└─────────────────┘ └───────────┘      └───────────┘
```

| 组件 | 技术选型 |
| :--- | :--- |
| 后端框架 | Django 5 + django-ninja (OpenAPI 风格) |
| 向量数据库 | ChromaDB (本地持久化) |
| 检索编排 | LlamaIndex + 自定义重排序器 |
| LLM/Embedding | 硅基流动 / DeepSeek / Ollama / OpenAI 兼容接口 |
| 前端 | Vue 3 + Pinia + Naive UI + ECharts + Three.js |
| 流式通信 | Server-Sent Events (SSE) |

---

## 🚀 快速开始
### 环境要求
- Python 3.12+
- Node.js 18+
- (可选) Ollama 用于本地模型

### 后端启动
```bash
# 克隆仓库
git clone https://github.com/your-username/logisec-platform
cd logisec-platform/django_backend

# 安装依赖
python -m pip install --upgrade pip
pip install -r requirements.txt

# 初始化数据库 (SQLite)
python manage.py migrate

# 配置环境变量 (创建 .env 文件)
cat > .env << EOF
AUTH_PASSWORD=your_secure_password
OPENAI_API_KEY=sk-xxxx      # 按需配置
SILICONFLOW_API_KEY=sk-xxxx
DEEPSEEK_API_KEY=sk-xxxx
EOF

# 启动服务 (默认 8081 端口)
python manage.py runserver
```

### 前端启动
```bash
cd ../vue_frontend
npm install
npm run dev   # 访问 http://localhost:8082
```

默认登录密码：`your_secure_password` (来自环境变量 `AUTH_PASSWORD`，不设置时默认为 `secret`)

### (可选) 本地 Ollama 增强
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull deepseek-r1:7b          # 推理模型
ollama pull qwen3-embedding:4b      # 嵌入模型
```
并在前端设置页面将 Provider 切换为 `ollama`。

---

## 🎯 使用场景
| 场景 | 说明 |
| :--- | :--- |
| 安全事件调查 | 上传告警日志，选择「多智能体模式」，自动检索相关 CVE 历史与知识库 |
| 威胁情报分析 | 批量导入 JSONL 格式的 IOC，系统建立向量索引，支持自然语言检索 |
| 日常日志巡检 | 通过仪表盘查看日志类型分布、高频攻击源 IP，一键下钻到详细对话分析 |
| 运维知识库问答 | 上传内部安全手册/应急响应 SOP，构建企业专属 RAG 知识库 |

---

## 📸 界面预览
> 你可以在 `docs/screenshots` 目录下放置实际截图

| 分析终端 | 多智能体过程 | 仪表盘 |
| :---: | :---: | :---: |
| (截图占位) | (截图占位) | (截图占位) |

---

## 🔧 高级配置
### 支持的模型 Provider
| Provider | 配置项 |
| :--- | :--- |
| siliconflow | `SILICONFLOW_API_KEY` + 模型名 |
| openai | `OPENAI_API_KEY` |
| deepseek | `DEEPSEEK_API_KEY` |
| ollama | 本地地址 `http://localhost:11434` |
| minimax | `MINIMAX_API_KEY` |

### 检索参数调优
在 `django_backend/chat/retrieval/topk_log_system.py` 中可配置：
- `TOP_K_RETRIEVAL`：向量召回数量（默认 10）
- `FUSION_WEIGHTS`：关键词/向量的融合权重

### SSE 事件格式
多智能体模式下，API 返回以下事件流：
- `agent_chunk` – 智能体增量内容输出
- `agent_status` – 智能体状态变化 (`running`, `completed`, `error`)

---

## 📁 项目结构
```text
logisec-platform/
├── django_backend/           # Django 后端
│   ├── chat/                 # 核心聊天与智能体逻辑
│   ├── data/                 # 日志数据、向量库
│   ├── static/               # 静态文件
│   └── requirements.txt
├── vue_frontend/             # Vue 3 前端
│   ├── src/
│   │   ├── views/            # 页面（登录/分析/仪表盘/设置）
│   │   ├── stores/           # Pinia 状态
│   │   └── components/       # 消息、过程面板等
│   └── package.json
└── docs/                     # 额外文档与截图
```


