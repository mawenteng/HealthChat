# HealthChat 健康智答

基于大语言模型与 RAG（检索增强生成）的**医疗/公共卫生垂直问答系统**。

> 本项目基于 [Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) 二次开发，专注于医疗与公共卫生领域的知识问答场景。

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│              HealthChat 健康智答 (WebUI + API)               │
│       Streamlit WebUI · FastAPI RESTful API · MCP 协议       │
├──────────┬──────────────┬───────────────┬───────────────────┤
│ 知识库问答│  联网搜索     │  工具调用      │  Agent 对话        │
│  RAG检索  │  DuckDuckGo  │  计算/天气/地图 │  ReAct推理链       │
├──────────┴──────────────┴───────────────┴───────────────────┤
│                 LangChain 应用框架                            │
│         文档加载 · 文本分割 · 向量化 · 检索 · 生成              │
├─────────────────────────────────────────────────────────────┤
│                  向量数据库 (7种可选)                         │
│      FAISS · Milvus · Zilliz · PgVector · ES · ChromaDB    │
├─────────────────────────────────────────────────────────────┤
│              大语言模型 (多平台接入)                           │
│    Xinference · Ollama · OneAPI · OpenAI · 自定义平台         │
│    GLM-4 · Qwen2 · Llama3 · GPT-4o 等                      │
└─────────────────────────────────────────────────────────────┘
```

## 核心特性

- **医疗领域 RAG 问答**：基于医疗/公共卫生知识库的检索增强生成，回答专业可靠
- **多模型接入**：支持 Xinference、Ollama、OneAPI、OpenAI 等多种模型部署框架
- **7 种向量数据库**：FAISS、Milvus、Zilliz、PostgreSQL/pgvector、Elasticsearch、Relyt、ChromaDB
- **15 种内置工具**：知识库检索、联网搜索、Arxiv 论文、数学计算、天气查询、地图导航等
- **MCP 协议支持**：通过 Model Context Protocol 扩展自定义工具
- **WebUI + API 双模式**：Streamlit 交互界面 + FastAPI RESTful 接口
- **离线私有部署**：支持全部使用开源模型，数据不出内网

## 领域定位

HealthChat 专注于医疗与公共卫生垂直场景：

| 场景 | 示例问题 |
|------|---------|
| 疾病知识查询 | "流感和普通感冒有什么区别？" |
| 疫苗接种咨询 | "儿童免疫规划有哪些疫苗？" |
| 公共卫生应急 | "洪涝灾害后如何预防肠道传染病？" |
| 健康科普 | "老年人推荐接种哪些疫苗？" |
| 流行病学分析 | "登革热的传播途径和预防措施？" |

> **免责声明**：HealthChat 提供的回答仅供参考，不能替代专业医疗建议。如涉及具体诊疗方案，请咨询执业医师。

## 技术栈

| 层级 | 技术 |
|------|------|
| Agent 框架 | LangChain (Agent + Tools + Chains) |
| LLM 接入 | Xinference / Ollama / OneAPI / OpenAI |
| 向量数据库 | FAISS / Milvus / Zilliz / pgvector / ES / ChromaDB |
| 文档解析 | Unstructured / PyMuPDF / rapidocr |
| 文本分割 | ChineseRecursiveTextSplitter / MarkdownHeaderTextSplitter |
| Web 框架 | FastAPI (API) + Streamlit (WebUI) |
| 数据校验 | Pydantic v2 |
| MCP 协议 | mcp >= 1.4.1 |

## 快速开始

### 1. 安装

```bash
pip install .
```

### 2. 初始化

```bash
healthchat init
```

初始化将完成：
- 创建数据目录结构
- 生成配置文件模板（basic_settings.yaml、model_settings.yaml 等）
- 复制示例知识库

### 3. 配置模型

编辑生成的 `model_settings.yaml`，配置模型平台和 LLM/Embedding 模型：

```yaml
MODEL_PLATFORMS:
  - platform_name: ollama
    platform_type: ollama
    api_base_url: http://127.0.0.1:11434/v1
    api_key: EMPTY
    llm_models:
      - qwen2:7b
    embed_models:
      -quentinz/bge-large-zh-v1.5
```

### 4. 启动服务

```bash
# 启动 API + WebUI
healthchat start -a

# 仅启动 API
healthchat start --api

# 仅启动 WebUI
healthchat start -w
```

### 5. 初始化知识库

```bash
# 初始化知识库并使用默认 Embedding 模型
healthchat init -r

# 或手动指定模型
healthchat kb -r
```

## 交互示例

```
用户: 流感和普通感冒有什么区别？

HealthChat: 根据知识库中的信息，流感和普通感冒的主要区别如下：

1. 病原体不同：流感由流感病毒引起，普通感冒由鼻病毒等多种病毒引起
2. 症状程度不同：流感起病急，高热（39-40°C），全身症状重；普通感冒症状较轻，以鼻部症状为主
3. 传染性不同：流感传染性强，可引起大规模流行；普通感冒传染性较弱
4. 并发症不同：流感可引起肺炎等严重并发症；普通感冒并发症少见
5. 预防方式不同：流感可通过每年接种疫苗预防；普通感冒无特效疫苗

建议在流感高发季节每年接种流感疫苗，这是最有效的预防手段。

⚠️ 以上信息仅供参考，如需诊疗请咨询执业医师。
```

## 项目结构

```
HealthChat/
├── libs/chatchat-server/          # 核心服务包
│   ├── pyproject.toml             # 项目配置与依赖
│   └── chatchat/
│       ├── cli.py                 # 命令行入口 (healthchat 命令)
│       ├── startup.py             # 服务启动编排
│       ├── webui.py               # Streamlit WebUI 入口
│       ├── settings.py            # 全局配置（提示词、模型、工具）
│       ├── server/
│       │   ├── api_server/        # FastAPI RESTful API
│       │   ├── chat/              # 对话核心逻辑
│       │   └── knowledge_base/    # 知识库管理
│       ├── webui_pages/           # WebUI 页面组件
│       ├── data/knowledge_base/   # 知识库数据
│       │   ├── health_kb/         # 医疗/公卫知识库（示例）
│       │   └── samples/           # 原始示例知识库
│       └── img/                   # 项目图片资源
├── docs/                          # 文档
└── README.md                      # 本文件
```

## 配置说明

项目采用 YAML 配置文件，初始化后生成在数据目录下：

| 配置文件 | 说明 |
|---------|------|
| basic_settings.yaml | 服务器地址、端口、数据库路径 |
| model_settings.yaml | 模型平台、LLM/Embedding 模型配置 |
| kb_settings.yaml | 知识库参数（分块大小、检索数量等） |
| tool_settings.yaml | Agent 工具开关与参数 |
| prompt_settings.yaml | 提示词模板 |

## 知识库管理

```bash
# 查看知识库列表
healthchat kb list

# 创建新知识库
healthchat kb add <kb_name>

# 向知识库添加文档
healthchat kb add <kb_name> -d <document_path>

# 删除知识库
healthchat kb delete <kb_name>
```

## 开发

```bash
# 安装开发依赖
pip install -e ".[dev]"

# 运行测试
pytest tests/ -v

# 代码检查
ruff check src/
```

## 致谢

- [Langchain-Chatchat](https://github.com/chatchat-space/Langchain-Chatchat) - 本项目的基础框架
- [LangChain](https://github.com/langchain-ai/langchain) - LLM 应用开发框架
- [Streamlit](https://github.com/streamlit/streamlit) - WebUI 框架
- [FastAPI](https://github.com/tiangolo/fastapi) - API 框架

## 许可证

MIT License - Copyright (c) 2026 mawenteng
