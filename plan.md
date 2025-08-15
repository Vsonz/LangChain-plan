下面给出一个「0 → 1 → 10」的 4 周 LangChain 学习计划，目标是把「能跑通官方示例」提升到「能独立做出一个可上线的 RAG/Agent 小项目」。每周 5–6 小时即可，可根据个人时间压缩或拉长。

---

### 📍前置条件
- 已掌握 Python 基础（函数、类、pip、虚拟环境）
- 已注册 OpenAI/Hugging Face 任一 LLM 账号，或有本地 GPU 可跑开源模型
- 已安装 VS Code / PyCharm 等 IDE

---

### ✅ 第 0 周：准备 & 心理建设（1 h）
1. 创建虚拟环境  
   ```bash
   python -m venv lc-env
   source lc-env/bin/activate   # Windows 用 lc-env\Scripts\activate
   pip install --upgrade pip
   ```
2. 安装核心包  
   ```bash
   pip install langchain langchain-openai langchain-community langchainhub
   pip install jupyter openai tiktoken faiss-cpu
   ```
3. 把 OpenAI Key 写入环境变量  
   ```bash
   export OPENAI_API_KEY="sk-..."
   ```

---

### 🧭 第 1 周：跑通「Hello Chain」（5–6 h）
目标：理解 LLM、PromptTemplate、Chain 最简闭环。

| 任务 | 时间 | 关键产出 |
|---|---|---|
| 官方 Quickstart 通读 | 1 h | 能在笔记本里跑通 [Quickstart](https://python.langchain.com/docs/get_started/quickstart) |
| 手写 3 个 PromptTemplate 变量替换 | 1 h | 把「翻译」「摘要」「风格改写」做成链 |
| 调试温度、max_tokens 对结果的影响 | 1 h | 记录 3 组对比实验 |
| 小练习：把链封装成 `translate_chain.invoke({"text": "..."})` 函数 | 2 h | 一个可复用的小工具脚本 |

---

### 🗂️ 第 2 周：掌握「Memory + RAG」两大利器（5–6 h）
目标：让模型「记得对话」并「读得懂你的私人文档」。

| 任务 | 时间 | 关键产出 |
|---|---|---|
| ConversationBufferMemory + ConversationChain | 1 h | 写一个能连续对话的 CLI 聊天机器人 |
| 通读官方 RAG Tutorial | 1 h | 了解 Loader → Splitter → Embedding → VectorStore → Retriever → QA Chain 全流程 |
| 用 PyPDFLoader + FAISS 索引自己的 PDF | 2 h | 一个 `ask_my_pdf.py`，支持 `python ask_my_pdf.py "问题"` |
| 调优 chunk_size / overlap 并记录答案差异 | 1 h | 一张对比表 |

---

### 🧠 第 3 周：上手「Agent & Tools」做复杂任务（5–6 h）
目标：让 LLM 自己决定调用哪些外部工具。

| 任务 | 时间 | 关键产出 |
|---|---|---|
| 官方 Agent Quickstart 跑通 | 1 h | 体验 `agent.invoke("...")` |
| 自定义 Tool：SQL 查询工具 | 1.5 h | 用 `SQLDatabaseChain` 让 LLM 回答「上个月销量最高的产品」 |
| ReAct 原理阅读（官方文档 2 页） | 30 min | 能用自己的话解释 ReAct |
| 组合 Search + Calculator + 自定义工具 3 合 1 | 1.5 h | 一个「研究助手」Agent |
| 调试 `max_iterations`、early stopping | 1 h | 记录失败案例 & 修复方法 |

---

### 🚀 第 4 周：实战 Mini-Project & 部署（6–8 h）
目标：把前三周技能串成可分享的小产品。

| 任务 | 时间 | 关键产出 |
|---|---|---|
| 选题：企业内部 FAQ 机器人 / Notion 知识库问答 / 个人论文检索助手 三选一 | 30 min | 项目 README 初稿 |
| 搭架子：FastAPI + Streamlit 二选一 | 1 h | `/ask` 接口或简单页面 |
| 集成 LangSmith 追踪（免费额度即可） | 1 h | 链路可视化截图 |
| Docker 化 & 部署 Render / Railway | 2 h | 公网可访问的演示链接 |
| 写 200 字总结：学到什么、踩坑、下一步 | 1 h | 发到知乎/博客园/小红书 |

---

### 📚 辅助资源
- **官方文档**：https://python.langchain.com  
- **可视化学习**：YouTube 频道「Sam Witteveen」或 B 站「LangChain 中文网」  
- **代码速查**：langchain-ai/langchain GitHub repo 的 `templates/` 目录  
- **社区问答**：Discord #langchain 频道 / 知乎专栏「LangChain 实战」

---

### 📈 进阶路线（完成 4 周后可继续）
1. LangGraph：用 DAG 编排复杂多步任务  
2. LangSmith：生产级日志、回归测试、数据集管理  
3. 本地私有化：Llama-2/3 + vLLM + FastChat 替代 OpenAI  
4. 微调 Embedding：sentence-transformers + LoRA
