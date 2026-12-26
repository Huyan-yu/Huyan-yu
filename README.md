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

- 🧭 **方向**：LLM 应用工程 —— Agent 工具调用、RAG 混合检索与评测、多模态应用
- 🛠 **关注**：可复现（mock 模式、示例数据）、可评估（评测集与指标）、可解释（引用与调用轨迹）
- 🎯 **现在**：寻找 AI 应用开发 / 大模型应用开发方向的实习或校招机会

## 精选项目

### [每日 AI 新闻简报 Agent](https://github.com/Huyan-yu/ai-news-agent)
每天自动产出一份 AI 新闻简报：聚合 8 个 RSS/Atom 源，由手写 ReAct 循环驱动模型完成筛选、摘要、写简报与推送信封。

- 5 个工具都带路径沙箱，`bash` 工具拦截危险命令
- 每一步 LLM 输入输出与工具调用都留有 trace 日志；FastAPI 页面 + 独立调度进程
- `Python` · `FastAPI` · `ReAct` · `Function Calling`

### [动画作画知识库 · 三路混合检索 RAG](https://github.com/Huyan-yu/animation-knowledge-base)
面向日本动画作画工序的问答系统：bge-m3 向量 + BM25 + NetworkX 图谱三路召回，RRF 融合后生成带引用的回答。

- 检索不到时明确拒答；自建评测集覆盖 Recall@5、忠实度、完整性
- 默认 mock 模式零 key 跑通，真实模式接 bge-m3 + FAISS + whoosh + DeepSeek
- `Python` · `bge-m3` · `FAISS` · `BM25` · `NetworkX`

### [RAG 知识问答 + 工具调用 Agent](https://github.com/Huyan-yu/ragflow-agent)
把 RAG 和 Function Calling 放进同一个对话应用：模型可自主调用计算器、天气（模拟）、知识库检索等工具。

- 支持本地 Markdown/JSON 文档导入、多轮对话与 SSE 流式输出
- 单页前端可视化工具调用过程
- `Python` · `FastAPI` · `LangChain` · `FAISS`

### [AI 绘画编辑器](https://github.com/Huyan-yu/ai-painting-editor)
人机协作的 Canvas 绘画工具：多模态 LLM 读取画布截图给出改进建议，并生成参考图。

- 支持 mock / 真实模型切换，浏览器打开即可体验
- 附交互设计与绘画工作流文档
- `JavaScript` · `Canvas` · `FastAPI` · `多模态 LLM`

### [动画 PV 人物替换管线](https://github.com/Huyan-yu/animation-pv-pipeline)
把 PV 中的角色替换为标准人设图的 5 阶段管线，重点处理帧间一致性与时间稳定性。

- 片段选择 → 人设解析 → 帧级替换 → 时序稳定 → 成片合成，阶段解耦、可单独重跑
- 每个阶段有独立指标，成片使用统一的 75/90 评分
- `Python` · `图像/视频生成` · `光流插值`

## 联系我

- ✉️ 邮箱：[850364580@qq.com](mailto:850364580@qq.com)
- 💻 GitHub：[Huyan-yu](https://github.com/Huyan-yu)
- 💼 求职意向：AI 应用开发（实习 / 校招），欢迎联系或内推
