# Konstantin Balandin 

🌐 [Русская версия](README.md)

**AI/LLM application developer** — I build RAG systems, LLM agents and the Python backends that serve them.

🎓 Novosibirsk State University (NSU) · 📍 Novosibirsk · 💬 Telegram [@jiikoool](https://t.me/jiikoool)

I take LLM projects past the demo stage: hybrid retrieval, evaluation, Docker, CI and observability included.

---

### 🏆 Hackathons

| Event | Project | Repo | Result |
| :-- | :-- | :-- | :-- |
| [**MGIMO AI Challenge 2026**](https://challenge.mgimo.ai/) · team *bogomol* · MegaFon case | **Product Strategy Agent** — a Codex agent that gathers evidence from case materials, compares product hypotheses, and drafts strategies with a plan to measure their impact. | [`product-strategy-copilot-megafon`](https://github.com/kostIT13/product-strategy-copilot-megafon/tree/feature/main-solution-roadmap) | **Top 10** · [certificate of participation](https://github.com/kostIT13/product-strategy-copilot-megafon/blob/f4a1c1247f8ddfb9b25f474addfd7a3899dd7c53/docs/certificate.pdf) |
| **MTS True Tech Hack 2026** · team *bogomol* | **LocalScript AI** — offline agent that turns a natural-language task into validated **Lua 5.5** code: Qwen2.5-Coder via Ollama + RAG + sandboxed execution. | [`LocalScript_solution_mts_true_techhack`](https://github.com/kostIT13/LocalScript_solution_mts_true_techhack) | Participation |
| **TS Hack** · case by GigaCowork (Sber), customer: Academy of Digital Development | **AI agent for educational programs** — designs a full course kit (DOCX, PPTX, tests) from a methodologist's brief on a single course graph with traceable competencies and RAG-based verification. | [`ai-agent-create-educational-programs`](https://github.com/kostIT13/ai-agent-create-educational-programs) | Participation |
| [**AI Kuznitsa 2026**](https://xn--80ancabkw0c4a.xn--p1ai/) · Softline | **AI Kuznitsa** — a corporate knowledge agent that answers questions from internal documents with citations while respecting access permissions and document versions. Hackathon MVP built on synthetic data. | [`iikuznica-hackathon-ai-agent-knowladge`](https://github.com/kostIT13/iikuznica-hackathon-ai-agent-knowladge) | Participation |

---

### 🚀 Featured projects

| Project | What it does |
| :-- | :-- |
| [`end-to-end-LLM-application`](https://github.com/kostIT13/end-to-end-LLM-application) | Production-ready RAG service: hybrid retrieval (dense + BM25) with RRF fusion, LLM reranking, citation verification, streaming, prompt-injection protection. FastAPI · pgvector/HNSW · Docker · Nginx. |
| [`EVRAZ_ExcelAgent`](https://github.com/kostIT13/EVRAZ_ExcelAgent) | LangGraph agent that works with Excel spreadsheets for Evraz — retrieval over data plus SQL tooling. |
| [`DocuWeave`](https://github.com/kostIT13/DocuWeave) | Document workspace with RAG and a LangGraph agent. React · FastAPI · ChromaDB · Ollama · PostgreSQL. |
| [`CorpKnow-AI`](https://github.com/kostIT13/CorpKnow-AI) · [demo](https://corpknow-ai.vercel.app) | Corporate knowledge assistant with document upload, vector search and auth. |
| [`AI-system-for-screening-candidates`](https://github.com/kostIT13/AI-system-for-screening-candidates) | Candidate screening system with a QLoRA fine-tuned Llama model behind a FastAPI service. |
| [`Fine-tuning_LLM`](https://github.com/kostIT13/Fine-tuning_LLM) | Llama 3 fine-tuning with Unsloth/QLoRA on a T4 — the full training and evaluation loop. |
| [`miniGit`](https://github.com/kostIT13/miniGit) | Version control system implemented from scratch in pure C. |

Coursework and low-level work: [`25946-BalandinKN-oop-nsu`](https://github.com/kostIT13/25946-BalandinKN-oop-nsu) (C++ OOP), [`OS_25946`](https://github.com/kostIT13/OS_25946) (C, OS), [`snakeGame-cdm8`](https://github.com/kostIT13/snakeGame-cdm8) (x86 Assembly), [`CI-CD-pipelines-example`](https://github.com/kostIT13/CI-CD-pipelines-example) (GitLab CI · Jenkins).

---

### 🛠 Tech stack

<div align="center">
  <sub>THE TOOLS I REACH FOR</sub><br /><br />
  <img src="https://skillicons.dev/icons?i=py,c,cpp,ts,js,postgres,redis,fastapi,react,docker,git,linux,nginx&theme=dark&perline=13" alt="Python, C, C++, TypeScript, JavaScript, PostgreSQL, Redis, FastAPI, React, Docker, Git, Linux, Nginx" />
  <br />
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
</div>

<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧠 &nbsp; LLMs & FINE-TUNING</h4>
      <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=000" alt="Transformers" />
      <img src="https://img.shields.io/badge/PEFT-7B61FF?style=flat-square" alt="PEFT" />
      <img src="https://img.shields.io/badge/LoRA%20%2F%20QLoRA-8B5CF6?style=flat-square" alt="LoRA and QLoRA" />
      <img src="https://img.shields.io/badge/Unsloth-FFB86B?style=flat-square" alt="Unsloth" />
      <img src="https://img.shields.io/badge/Ollama-101010?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
      <img src="https://img.shields.io/badge/OpenRouter-6366F1?style=flat-square" alt="OpenRouter" />
    </td>
    <td width="50%" valign="top">
      <h4>🔎 &nbsp; RETRIEVAL & AGENTS</h4>
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
      <img src="https://img.shields.io/badge/LangGraph-3B82F6?style=flat-square" alt="LangGraph" />
      <img src="https://img.shields.io/badge/Multi--agent%20systems-5B4BDB?style=flat-square" alt="Multi-agent systems" />
      <img src="https://img.shields.io/badge/Hybrid%20retrieval-16A394?style=flat-square" alt="Hybrid retrieval" />
      <img src="https://img.shields.io/badge/RAG-7657FF?style=flat-square" alt="RAG" />
      <img src="https://img.shields.io/badge/BM25%20%2B%20RRF-16A394?style=flat-square" alt="BM25 and RRF" />
      <img src="https://img.shields.io/badge/Reranking-0F766E?style=flat-square" alt="Reranking" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🗄️ &nbsp; VECTOR SEARCH</h4>
      <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" alt="Qdrant" />
      <img src="https://img.shields.io/badge/ChromaDB-F7F6F2?style=flat-square" alt="ChromaDB" />
      <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
      <img src="https://img.shields.io/badge/Milvus-00A1EA?style=flat-square" alt="Milvus" />
      <img src="https://img.shields.io/badge/FAISS-1877F2?style=flat-square" alt="FAISS" />
      <img src="https://img.shields.io/badge/sqlite--vec-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="sqlite-vec" />
    </td>
    <td width="50%" valign="top">
      <h4>📈 &nbsp; EVALUATION & OBSERVABILITY</h4>
      <img src="https://img.shields.io/badge/RAGAS-7C3AED?style=flat-square" alt="RAGAS" />
      <img src="https://img.shields.io/badge/Arize%20Phoenix-FF6B4A?style=flat-square" alt="Arize Phoenix" />
      <img src="https://img.shields.io/badge/LangFuse-111827?style=flat-square" alt="LangFuse" />
      <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow" />
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4>⚙️ &nbsp; BACKEND & DELIVERY</h4>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
      <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square" alt="SQLAlchemy" />
      <img src="https://img.shields.io/badge/asyncpg-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="asyncpg" />
      <img src="https://img.shields.io/badge/Alembic-333333?style=flat-square" alt="Alembic" />
      <img src="https://img.shields.io/badge/REST%20APIs-16A394?style=flat-square" alt="REST APIs" />
      <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
      <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose" />
      <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
      <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=111" alt="Linux" />
      <img src="https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab CI" />
      <img src="https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins" />
    </td>
  </tr>
</table>

---

### 📊 Stats

<p align="left">
  <img width="430" src="https://github-readme-stats.vercel.app/api?username=kostIT13&show_icons=true&count_private=true&hide_rank=true&theme=radical&bg_color=0d1117" alt="GitHub stats" />
  <img width="300" src="https://github-readme-stats.vercel.app/api/top-langs/?username=kostIT13&layout=compact&card_width=300&theme=radical&bg_color=0d1117" alt="Top languages" />
</p>
