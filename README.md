# 你好，我是 huyan 👋

**AI 应用开发方向 · LLM Agent / RAG / 多模态**　·　正在求职中

比起只停留在 prompt demo，我更喜欢把大模型做成**能跑、能看、能评估**的工程系统。

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-6E56CF?style=flat-square)
![ReAct](https://img.shields.io/badge/ReAct-0F766E?style=flat-square)
![Function Calling](https://img.shields.io/badge/Function%20Calling-EA580C?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-005571?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

## 关于我

- 🧭 **方向**：LLM 应用工程 —— Agent 工具调用、RAG 检索与评测、多模态交互原型
- 🛠 **关注**：可复现（mock 模式、示例数据）、可评估（评测脚本与指标）、可解释（引用与调用轨迹）
- 🎯 **现在**：寻找 AI 应用开发 / 大模型应用开发方向的实习或校招机会

## 精选项目

### 完整实现

#### [每日 AI 新闻简报 Agent](https://github.com/Huyan-yu/ai-news-agent)
每天自动产出一份 AI 新闻简报：聚合 8 个 RSS/Atom 源，由手写 ReAct 循环驱动模型完成筛选、摘要、写简报与推送信封。

- 读写/检索工具限制在 `outbox` / `briefings` / `logs`；`bash` 默认在 `briefings/` 下执行并拒绝网络抓取
- 每一步模型输出与工具调用都留有 trace 日志；FastAPI 页面 + 独立调度进程
- `Python` · `FastAPI` · `ReAct` · `Function Calling`

#### [RAG 知识问答 + 工具调用 Agent](https://github.com/Huyan-yu/ragflow-agent)
把 RAG 和 Function Calling 放进同一个对话应用：模型可自主调用计算器、天气（模拟）、知识库检索等工具。

- 支持本地 Markdown/JSON 文档导入、多轮对话与 SSE 流式输出
- 单页前端可视化工具调用过程
- `Python` · `FastAPI` · `LangChain` · `FAISS`

### 原型与探索

#### [动画作画知识库 · 离线 RAG 原型](https://github.com/Huyan-yu/animation-knowledge-base)
把日本动画作画工序记录整理成可检索的语料，当前用三路启发式信号（词重叠、关键词、实体命中）做离线检索，回答附带引用。

- 附带 Recall@5、忠实度、完整性的评测脚本，评测集目前是 5 条样例（mock 模式）
- 真实 bge-m3 / FAISS / LLM 接入是下一步
- `Python` · `检索` · `评测`

#### [AI 绘画编辑器 · 交互原型](https://github.com/Huyan-yu/ai-painting-editor)
基于 Canvas 的人机协作绘画交互：分阶段给出 AI 评审建议、生成参考图；当前内置 mock 实现，无需 API key 即可体验。

- 画布、工具栏、阶段化评审与参考图交互
- 真实多模态模型接入是下一步
- `JavaScript` · `Canvas` · `FastAPI` · `交互原型`

#### [动画 PV 人物替换管线 · 管线原型](https://github.com/Huyan-yu/animation-pv-pipeline)
把角色替换拆成 5 个可重跑阶段（选片段 → 人设解析 → 帧级替换 → 时序稳定 → 成片合成），默认 mock 模式端到端可跑。

- 评估脚本按角色一致性、时序稳定性、背景保真、替换一致性四项加权打分，75 分判定稳定
- 真实图像生成 / 光流接入是下一步
- `Python` · `图像处理` · `管线设计` · `评估`

## 联系我

- ✉️ 邮箱：[850364580@qq.com](mailto:850364580@qq.com)
- 💻 GitHub：[Huyan-yu](https://github.com/Huyan-yu)
- 💼 求职意向：AI 应用开发（实习 / 校招），欢迎联系或内推
