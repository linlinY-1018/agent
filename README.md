# 智能文档问答助手

基于 HelloAgents 的智能文档问答系统，支持加载 PDF 构建知识库、智能问答（RAG）、学习历程记忆与回顾、学习报告生成。

## ✨ 核心痛点

- **长文档学习效率低**：数百页 PDF 难以快速定位关键信息。
- **缺乏持续记忆**：问过的内容、做过的笔记无法系统存储与回顾。
- **简单检索质量差**：模糊提问容易漏掉相关内容。

本系统通过 **RAG + 长期/短期记忆管理 + 高级检索策略（HyDE、多查询扩展）** 打造完整学习闭环。

## 🚀 主要功能

- 📄 上传 PDF，自动构建向量知识库
- 💬 基于 RAG 的智能问答（普通 / 高级检索模式）
- 📝 学习笔记记录，关联概念（语义记忆）
- 🧠 回顾历史学习历程（情景/工作记忆检索）
- 📊 学习统计与 JSON 报告生成
- 🌐 基于 Gradio 的 Web 交互界面

## 📁 项目结构

```
.
├── 11_Q&A_Assistant.py    # 主程序（含 PDFLearningAssistant 类 + Gradio UI）
├── .env                   # 环境变量配置文件（需自行创建）
├── requirements.txt       # Python 依赖
└── README.md
```

## 🛠️ 技术架构

- **Agent 框架**：HelloAgents（提供 `MemoryTool`、`RAGTool`）
- **大模型**：默认配置为 ModelScope 的 Qwen3-8B（可在 `.env` 中调整）
- **嵌入模型**：默认使用 DashScope（阿里云灵积）生成向量
- **向量数据库**：本地 Qdrant（需在 `.env` 中配置）
- **图数据库**：Neo4j（记忆存储，需在 `.env` 中配置）
- **Web 框架**：Gradio

### 核心逻辑流

1. **文档加载**：PDF → 文本分块 → 嵌入向量 → 存入 Qdrant
2. **增强检索**：开启 HyDE + 多查询扩展（MQE）提升召回率
3. **答案生成**：LLM 结合检索结果生成回答
4. **记忆管理**：通过 MemoryTool 存储工作记忆、情景记忆、语义记忆
5. **回顾与报告**：基于记忆摘要和统计信息生成学习报告

## 🔧 快速开始

### 1. 克隆项目 & 安装依赖

```bash
# 创建虚拟环境（推荐）
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

pip install -r requirements.txt
```

**`requirements.txt` 内容参考**：
```
hello-agents
gradio>=4.0.0
python-dotenv
```

### 2. 配置环境变量

在项目根目录创建 `.env` 文件，配置以下内容（根据实际环境填写）：

```ini
# ---------- 大模型配置 ----------
LLM_MODEL_TYPE=your_model_type        # 如 openai, modelscope 等
LLM_MODEL_NAME=your_model_name        # 如 qwen3-8b
LLM_API_KEY=your_api_key
LLM_API_BASE=your_api_base

# ---------- 嵌入模型配置 ----------
EMBED_MODEL_TYPE=dashscope            # 或其他支持的嵌入引擎
EMBED_MODEL_NAME=text-embedding-v2
EMBED_API_KEY=your_dashscope_api_key

# ---------- 向量数据库（Qdrant）----------
QDRANT_HOST=localhost
QDRANT_PORT=6333

# ---------- 图数据库（Neo4j）----------
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password
```

> 请确保本地已启动 Qdrant 和 Neo4j 服务，或者修改配置指向远程实例。

### 3. 启动应用

```bash
python 11_Q&A_Assistant.py
```

浏览器打开 `http://localhost:7860` 即可使用（若设置 `share=True` 可生成公网链接）。

## 📖 使用指南

1. **初始化助手**：在“开始使用”标签页输入用户 ID（用于数据隔离），点击“初始化”。
2. **加载 PDF**：上传要学习的 PDF 文件，点击“加载文档”。
3. **智能问答**：在“智能问答”标签页输入问题，支持普通问题和回顾性提问（含“回顾”“之前”等关键词自动切换模式）。
4. **记录笔记**：在“学习笔记”页添加知识点，可关联概念。
5. **查看统计**：在“学习统计”页刷新统计、生成 JSON 格式学习报告。

## ⚙️ 高级配置

可在 `PDFLearningAssistant` 初始化参数中调整：
- `chunk_size` / `chunk_overlap`：文档分块大小与重叠
- `enable_advanced_search`：是否启用 HyDE + MQE
- `MemoryTool` 的记忆类型权重、重要性评分等

## 📊 输出示例

生成的报告文件名为 `learning_report_session_YYYYMMDD_HHMMSS.json`，包含：
- 会话时长、提问次数、笔记数量
- 记忆摘要
- RAG 知识库状态

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目基于 MIT 协议开源。
