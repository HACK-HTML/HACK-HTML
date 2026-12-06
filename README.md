### 👋 Hi, I’m Ke Wang

I’m a master’s student in software engineering at Guangzhou University. I study neural reasoning for constraint satisfaction and build LLM agents that use retrieval and tools.

<hr>

### Research at NeurIPS 2026

**Data-Efficient Learning for Constraint Satisfaction Problems via Relational Biases and Hard Axiom Clamping**

Second author · NeurIPS 2026 main-track poster

I co-developed CSP-RSB, a recurrent Transformer that uses relational attention biases and hard axiom clamping for data-efficient constraint solving. CSP-RSB achieved 99.94% exact board accuracy on the RRN Sudoku test set.

[Poster PDF](assets/neurips-2026/CSP_RSB_NeurIPS2026_Sydney_Print.pdf) · [NeurIPS Sydney poster page](https://neurips.cc/virtual/2026/loc/sydney/poster/150335) · [OpenReview paper](https://openreview.net/forum?id=ism9H7dCPG)

[![CSP-RSB research poster for NeurIPS 2026 in Sydney](assets/neurips-2026/CSP_RSB_NeurIPS2026_Sydney_Preview.png)](assets/neurips-2026/CSP_RSB_NeurIPS2026_Sydney_Print.pdf)

<hr>

### 🚀 Featured Projects

<div align="center">

#### [Personal Finance Analysis Agent · 个人财务分析 AI Agent](https://github.com/HACK-HTML/-finance_agent)

[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![No Framework](https://img.shields.io/badge/Agent%20Framework-None-red)
[![Test](https://github.com/HACK-HTML/-finance_agent/actions/workflows/test.yml/badge.svg)](https://github.com/HACK-HTML/-finance_agent/actions/workflows/test.yml)

</div>

**零 Agent 框架依赖** — 从零手写 ReAct 推理循环、Agentic RAG、LLM 自我反思与全链路可观测，~4,800 行生产级 Python 代码。

- **ReAct Agent**：手写 Think → Act → Observe 循环，`asyncio.gather` 并发工具调用，双 LLM 客户端分离
- **Agentic RAG**：Qdrant 向量召回 + Cross-Encoder 精排 + QueryRouter 查询分类 + RetrievalCritic 自动质控与改写重试
- **自我反思**：双 Critic 架构（外部审查 + Self-Reflection），跨版本质量对比
- **可观测性**：LangFuse 零开销条件追踪 + PII 脱敏（5 条正则规则）
- **评估体系**：RAGAS 4 维指标（28 组 QA）+ LLM-as-Judge 三维盲评（10 个用例）
- **工程实践**：55 条 pytest · FastAPI 异步服务 · Docker 一键部署 · Mem0 跨会话记忆

#### KNS — Industrial Analytics Assistant

Contributed to an LLM assistant that turns natural-language questions into validated workflows for time-series analysis and knowledge retrieval. Supported Docker-isolated file analysis and report generation.

#### AICMS — Regulatory Document Analysis

Contributed to a clause alignment pipeline that identifies edits, splits, and merges across versions of regulatory documents. Supported a Q&A workflow that cites source clauses and abstains when the evidence is insufficient.

<hr>

### 🛠 Tech Stack

**Languages:**

&emsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**AI / LLM:**

&emsp;
![Anthropic](https://img.shields.io/badge/Anthropic%20SDK-000000?style=flat-square)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4A90D9?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Mem0](https://img.shields.io/badge/Mem0-6C5CE7?style=flat-square)

**Backend / DevOps:**

&emsp;
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)

**Observability / Testing:**

&emsp;
![LangFuse](https://img.shields.io/badge/LangFuse-000000?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)

<hr>

### 💻 What I Do

- **LLM Agent 工程**：手写 ReAct 推理循环，设计工具系统，实现 Agentic RAG 管道
- **检索增强生成**：向量数据库 + 两阶段检索 + Cross-Encoder 精排 + 检索质量自动评估
- **LLM 评估**：RAGAS 指标体系 + LLM-as-Judge 盲评 + A/B 对照实验设计
- **后端工程**：FastAPI 异步服务化、Docker 容器化、CI/CD 流水线

<hr>

### 🎓 Education

| 时间 | 学校 | 学位 |
|------|------|------|
| 2024 – 2027 | 广州大学 | 软件工程 硕士 |
| 2019 – 2023 | 石家庄铁道大学 | 软件工程 学士 |

<hr>

### 🏆 Achievements

- 蓝桥杯算法竞赛 省级二等奖
- 中国软件杯 大学生软件竞赛
- 大学生服务外包杯 创新创业大赛
- 火焰杯软件测试 全国优秀奖
- 东软杯程序设计大赛 二等奖

<hr>

### 🎈 GitHub Stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=HACK-HTML&show_icons=true&count_private=true&hide=prs&theme=default_repocard)

<br>

[![Top Langs](https://github-readme-stats.vercel.app/api/top-langs/?username=HACK-HTML&layout=compact)](https://github.com/HACK-HTML)

</div>

<hr>

<div align="center">
  <sub>Let's connect — feel free to reach out or open an issue 👋</sub>
</div>
