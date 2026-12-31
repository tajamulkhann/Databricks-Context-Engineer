<div align="center">
  <h1>Databricks Context Engineering — Complete Hands-On Guide</h1>
  <p>
    <strong>A practical, simplified, end-to-end collection of 34 notebooks, architecture diagrams, and production templates for mastering Context Engineering, LLMs, Multi-Modal RAG, Lakebase, MCP Tools, AI Agents, and MLflow on Databricks.</strong>
  </p>

  <img src="./Images/course_thumbnail.png" alt="Databricks Context Engineering Guide by Tajamul Khan" width="100%" />

  <br /><br />

  <p>
    <img src="https://komarev.com/ghpvc/?username=tajamulkhann&label=Profile%20views&color=0e75b6&style=flat" alt="tajamulkhann" />
  </p>

  <h2>Hi, I'm Tajamul Khan <img src="https://media.giphy.com/media/hvRJCLFzcasrR4ia7z/giphy.gif" width="32" alt="wave" /></h2>
  <h3>
    <img src="https://readme-typing-svg.herokuapp.com?color=%23FF3621&size=19&center=true&vCenter=true&width=700&height=28&lines=Data+Scientist,+Mentor+and+a+Content+Creator+%F0%9F%8E%AC" alt="Data Scientist, Mentor and Content Creator" />
  </h3>

  <a href="https://www.linkedin.com/in/tajamulkhann/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://youtube.com/@TajamulCodes" target="_blank">
    <img src="https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white" alt="YouTube">
  </a>
  <a href="https://www.instagram.com/tajamul.codes/" target="_blank">
    <img src="https://img.shields.io/badge/Instagram-%23E4405F.svg?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram">
  </a>
  <a href="https://www.facebook.com/tajamul.codes/" target="_blank">
    <img src="https://img.shields.io/badge/Facebook-0866FF?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook">
  </a>
  <a href="https://topmate.io/tajamulkhan" target="_blank">
    <img src="https://img.shields.io/badge/Topmate-FF0000?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48Y2lyY2xlIGN4PSI1MCIgY3k9IjUwIiByPSI0MCIgZmlsbD0id2hpdGUiLz48L3N2Zz4=&logoColor=white" alt="Topmate">
  </a>
  <a href="https://www.whatsapp.com/channel/0029VaYs05jJkK7JKCesw42f" target="_blank">
    <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>
  <a href="https://t.me/tajamul_khan" target="_blank">
    <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="https://substack.com/@tajamulkhan" target="_blank">
    <img src="https://img.shields.io/badge/Substack-%23006f5c.svg?style=for-the-badge&logo=substack&logoColor=FF6719" alt="Substack">
  </a>
  <a href="https://www.kaggle.com/tajamulkhan" target="_blank">
    <img src="https://img.shields.io/badge/Kaggle-035a7d?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle">
  </a>
  <a href="https://github.com/tajamulkhann" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-12100E?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
  <a href="https://medium.com/@tajamulkhan" target="_blank">
    <img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium">
  </a>

  <h3>
    <a href="https://tajamulkhann.github.io">🌐 My Data Science Portfolio</a> &nbsp;|&nbsp;
    <a href="https://topmate.io/tajamulkhan/">🚀 Best Data Science Resources &amp; Mentorship</a>
  </h3>
</div>

---

## Repository Learning Path & Module Map

| # | Module | Key Concepts Covered | Notebooks & Guides |
| :-: | :--- | :--- | :--- |
| **01** | [`Databricks_Fundamentals/`](./Databricks_Fundamentals) | Unity Catalog Volumes, PySpark Transformations, Delta Lake ACID & Time Travel, Medallion Architecture (Bronze/Silver/Gold) | `Module_1.ipynb` – `Module_4.ipynb` |
| **02** | [`GenAI_Fundamentals/`](./GenAI_Fundamentals) | Databricks SDK, SQL `ai_query()`, OpenAI-Compatible Text & Vision APIs, AI Gateway Traffic Splitting | `LLM_API_DB_SDK.ipynb`, `openai_api.ipynb`, `Traffic-Splitting.ipynb` |
| **03** | [`Context-Engineering-Foundations/`](./Context-Engineering-Foundations) | Claude Adaptive Extended Thinking & Automated Context Compaction for Long-Running Sessions | `Thinking.ipynb`, `Context-compaction.ipynb` |
| **04** | [`RAG/`](./RAG) | Dense Embeddings, Multi-Modal PDF + Image Verbalization, Delta Sync Vector Search (Dense, Hybrid, ANN, Reranking), MLflow PyFunc RAG Serving | `Vector_Embeddings.ipynb`, `Data_Prep.ipynb`, `AI_Search_Index_Creation.ipynb`, `RAG_Application.ipynb` |
| **05** | [`Lakebase/`](./Lakebase) | OAuth Connection Pooling, Change Data Feed (CDF), `pgvector` / `lakebase_ann` Indexing, BM25 Hybrid Search & Grounded RAG | `Data-Querying.ipynb`, `upload-vectors.ipynb`, `Semantic-Search.ipynb`, `Lakebase-RAG.ipynb`, `CDF.md`, `Tables-Setup.md`, `enable-vector-extension.md` |
| **06** | [`Tool-Design-for-Context/`](./Tool-Design-for-Context) | Unity Catalog Python UDFs as Agent Tools & External MCP Server Integration | `uc-function.ipynb`, `MCP-Agent.ipynb` |
| **07** | [`Databricks-Agents/`](./Databricks-Agents) | OpenAI Agents SDK on Databricks Model Serving & Sandboxed Python Code Interpreter (`system.ai.python_exec`) | `Getting-Started.ipynb`, `code-interpreter.ipynb` |
| **08** | [`Agent-Memory/`](./Agent-Memory) | Unity Catalog Managed Long-Term Memory & Thread-Isolated Self-Hosted Memory on Lakebase Postgres | `Managed-Memory.ipynb`, `Self-Hosted-Lakebase-Memory.ipynb` |
| **09** | [`AgentBricks-Agents/`](./AgentBricks-Agents) | Semantic Table/Column Metadata, Governed YAML Metric Views, Custom SQL Functions & Genie Instructions | `Genie-Tables.ipynb`, `Metric-Views.ipynb`, `SQL-Functions.ipynb`, `Genie-instructions.md`, `Genie-Queries.md` |
| **10** | [`Multi-Agent-Systems/`](./Multi-Agent-Systems) | LangGraph Fan-Out/Fan-In Custom Workflows, Stateful Sales/Support Handoffs & Supervisor Subagents | `Custom-Workflow.ipynb`, `Handoff.ipynb`, `Subagents.ipynb` |
| **11** | [`MLflow/`](./MLflow) | End-to-End GenAI Tracing, Prompt Registry & Aliases, LLM-as-a-Judge Evaluation, Tool-Call Eval & GEPA Prompt Optimization | `Tracing.ipynb`, `prompt-registry.ipynb`, `prompt-evaluation.ipynb`, `Tool-Call-Eval.ipynb`, `prompt-optimization.ipynb` |

---

## Quickstart

1. **Import into Databricks Git Folders** (or clone locally):
   ```bash
   git clone https://github.com/tajamulkhann/Databricks-Context-Engineer.git
   ```
2. **Prerequisites:** A Databricks workspace with Unity Catalog enabled and access to Foundation Model Serving endpoints (`databricks-claude-sonnet-4-5`, `databricks-gte-large-en`, `databricks-llama-4-maverick`).
3. **Configure Credentials:** Update placeholder values in the top setup cell for notebooks using external services (Lakebase Postgres hostname/endpoint, Service Principal OAuth for Managed Memory, or custom MCP URLs).
4. **Run Top-to-Bottom:** Every notebook is self-contained, installs pinned packages cleanly, and restarts Python before executing.

---

## Mentorship Services

| Service | Description | Book Here |
| :--- | :--- | :--- |
| Need Data Science & AI Guidance? | Ask me anything about Data Science & AI careers | [Book Now](https://topmate.io/tajamulkhan/358169) |
| Need MAANG Level Resume? | Get a resume tailored for MAANG-level screening | [Book Now](https://topmate.io/tajamulkhan/1066393) |
| Need Power BI Developer Guidance? | Roadmap & strategy to become a Power BI Developer | [Book Now](https://topmate.io/tajamulkhan/890502) |
| Data Analyst Mock Interview | Real interview-style grilling & structured feedback | [Book Now](https://topmate.io/tajamulkhan/2102949) |
| Data Scientist Mock Interview | End-to-end DS & ML interview simulation + feedback | [Book Now](https://topmate.io/tajamulkhan/1115012) |
| Need MAANG Level Portfolio? | Build a standout Data & AI portfolio | [Book Now](https://topmate.io/tajamulkhan/1576955) |
| LinkedIn Optimization | Transform your LinkedIn profile for maximum reach | [Book Now](https://topmate.io/tajamulkhan/1325462) |

---

## Best Data Science Kits

| Resource | Description | Link |
| :--- | :--- | :--- |
| Become Python Pro | Master Python with complete interview-ready kit | [Get It Here](https://topmate.io/tajamulkhan/1807819) |
| Become AI Elite | Full AI/ML kit to crack top-tier interviews | [Get It Here](https://topmate.io/tajamulkhan/1808273) |
| Become Power BI Wiz | Learn Power BI with job-focused case studies | [Get It Here](https://topmate.io/tajamulkhan/1808279) |
| Become SQL Champ | SQL concepts + interview questions to excel | [Get It Here](https://topmate.io/tajamulkhan/1808247) |
| Data Science Cheat Sheets | Essential DS cheat sheets for quick revision | [Get It Here](https://topmate.io/tajamulkhan/1410899) |
| Data Science Resume Template + 25,000 HR Emails | High-impact resume template + verified HR outreach list | [Get It Here](https://topmate.io/tajamulkhan/1734847) |
| 50+ Power BI & 50+ Machine Learning Projects | Build a powerful BI, ML & AI portfolio | [Get It Here](https://topmate.io/tajamulkhan/1672266) |

---

## MAANG-Ready Interview Preparation Resources

| Resource | Description | Link |
| :--- | :--- | :--- |
| Crack Data Analyst Interviews | Ace your Data Analyst interviews with confidence | [Get It Here](https://topmate.io/tajamulkhan/2115510) |
| Crack AI & ML Interviews | Walk into any AI & ML interview fully prepared | [Get It Here](https://topmate.io/tajamulkhan/1808273) |
| Crack Python Interviews | Python interview questions from fundamentals to advanced | [Get It Here](https://topmate.io/tajamulkhan/2007139) |
| Crack SQL Interviews | Tackle complex SQL queries & window functions with ease | [Get It Here](https://topmate.io/tajamulkhan/2007140) |
| Crack Machine Learning Interviews | End-to-end ML interview prep | [Get It Here](https://topmate.io/tajamulkhan/2007137) |
| Crack Deep Learning Interviews | Confidently answer neural network & DL questions | [Get It Here](https://topmate.io/tajamulkhan/2007126) |
| Crack Gen AI Interviews | Stand out in Generative AI, RAG & LLM interviews | [Get It Here](https://topmate.io/tajamulkhan/2007133) |
| Crack Statistics Interviews | Sharpen statistical intuition for high-stakes rounds | [Get It Here](https://topmate.io/tajamulkhan/2007142) |
| Crack Time Series Interviews | Master time series forecasting & evaluation | [Get It Here](https://topmate.io/tajamulkhan/2007143) |
| Crack Power BI Interviews | Demonstrate DAX & modeling mastery | [Get It Here](https://topmate.io/tajamulkhan/2007138) |

---

## Ebooks for Data Science & Databricks AI

| Ebook | Description | Link |
| :--- | :--- | :--- |
| **Databricks Gen AI Engineer** | Become a certified Databricks AI champion | [Get It Here](https://topmate.io/tajamulkhan/2090787) |
| Gen AI Mastery | Hands-on expertise in Generative AI & modern LLMs | [Get It Here](https://topmate.io/tajamulkhan/2003782) |
| Python for All | Build a solid Python foundation from the ground up | [Get It Here](https://topmate.io/tajamulkhan/1424696) |
| Python for Data Science | Deep dive into EDA and Feature Engineering | [Get It Here](https://topmate.io/tajamulkhan/1357217) |
| SQL for Data Science | Go from SQL beginner to confident analyst | [Get It Here](https://topmate.io/tajamulkhan/1051745) |
| Statistics for Data Science | Develop strong statistical intuition | [Get It Here](https://topmate.io/tajamulkhan/1113745) |
| Power BI DAX | Unlock DAX for advanced BI development | [Get It Here](https://topmate.io/tajamulkhan/1268277) |
| Excel for Data Science | From Excel basics to advanced analytical workflows | [Get It Here](https://topmate.io/tajamulkhan/1265519) |
| Machine Learning Pro | Build real-world ML models from scratch | [Get It Here](https://topmate.io/tajamulkhan/2001398) |
| Deep Learning Pro | Master neural networks & deep learning fundamentals | [Get It Here](https://topmate.io/tajamulkhan/2003775) |
| NLP for Data Science | Apply Natural Language Processing end-to-end | [Get It Here](https://topmate.io/tajamulkhan/2003783) |

---

## Free Job Help & Career Roadmaps

| Resource | Action |
| :--- | :--- |
| Daily Data Science Resources | [Follow on LinkedIn](https://www.linkedin.com/in/tajamulkhann/) |
| Daily Data Science Reels & Carousels | [Follow on Instagram](https://www.instagram.com/tajamul.codes/) |
| Daily Job Updates | [Join WhatsApp Channel](https://www.whatsapp.com/channel/0029VaYs05jJkK7JKCesw42f) |
| Free Data Science Notes | [Join Telegram](https://t.me/tajamul_khan) |
| Data Analyst Roadmap | [Download Here](https://topmate.io/tajamulkhan/1444458) |
| Data Scientist Roadmap | [Download Here](https://topmate.io/tajamulkhan/1648004) |
| AI Engineer Roadmap | [Download Here](https://topmate.io/tajamulkhan/1648021) |

---

## Tech Stack

<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" height="40" width="40" alt="Python" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" height="40" width="40" alt="NumPy" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" height="40" width="40" alt="Pandas" />
  <img src="https://seaborn.pydata.org/_images/logo-mark-lightbg.svg" height="40" width="40" alt="Seaborn" />
  <img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" height="40" width="40" alt="Scikit-Learn" />
  <img src="https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg" height="40" width="40" alt="PyTorch" />
  <img src="https://www.vectorlogo.zone/logos/tensorflow/tensorflow-icon.svg" height="40" width="40" alt="TensorFlow" />
  <img src="https://www.vectorlogo.zone/logos/opencv/opencv-icon.svg" height="40" width="40" alt="OpenCV" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mysql/mysql-original.svg" height="40" width="40" alt="MySQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-plain.svg" height="40" width="40" alt="SQL Server" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original-wordmark.svg" height="40" width="40" alt="PostgreSQL" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jupyter/jupyter-original.svg" height="40" width="40" alt="Jupyter" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" height="40" width="40" alt="VS Code" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/linux/linux-original.svg" height="40" width="40" alt="Linux" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" height="40" width="40" alt="Git" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" height="40" width="40" alt="Azure" />
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/googlecloud/googlecloud-original.svg" height="40" width="40" alt="GCP" />
</div>

<br />

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=tajamulkhann&theme=darkhub" alt="GitHub Trophies" />
</p>

---

<p align="center">
  If this repository helps you master Databricks &amp; Context Engineering, leave a ⭐ and connect with me on
  <a href="https://www.linkedin.com/in/tajamulkhann/">LinkedIn</a> or
  <a href="https://youtube.com/@TajamulCodes">YouTube (@TajamulCodes)</a>!
</p>
