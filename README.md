# Hi, I'm Devesh 👋

**Software Engineer | Backend Systems | Applied AI**

I build backend services, data-driven applications and practical AI workflows. I have 5+ years of experience working on enterprise software, including backend development, API integrations, database optimization, automation and production support.

My recent projects explore distributed job processing, MCP-based tool integration, retrieval-augmented generation and deep-learning-based text classification.

## 🛠️ Technology Stack

Technology badges are grouped by area for a quick overview. Logos are shown where a recognizable Shields.io / Simple Icons logo is available.

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Perl](https://img.shields.io/badge/Perl-39457E?style=for-the-badge&logo=perl&logoColor=white)

### Backend
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/Django%20REST%20Framework-A30000?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![REST](https://img.shields.io/badge/REST-444444?style=for-the-badge)
![SOAP](https://img.shields.io/badge/SOAP-444444?style=for-the-badge)

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### AI / ML
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge)
![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

### RAG / Retrieval
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=for-the-badge)
![BM25](https://img.shields.io/badge/BM25-555555?style=for-the-badge)
![RRF](https://img.shields.io/badge/RRF-555555?style=for-the-badge)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge)

### Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)

### Cloud / DevOps
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

### Enterprise tools
![Crystal Reports](https://img.shields.io/badge/Crystal%20Reports-2B579A?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SSMS](https://img.shields.io/badge/SSMS-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Model Context Protocol](https://img.shields.io/badge/MCP-555555?style=for-the-badge)

## Featured projects

### [TasQ — Background Job Processing Service](https://github.com/dks1625/TasQ)
A Django-based job processing service with a REST API, Redis Streams, independent workers and PostgreSQL-backed job state. Implements idempotent submissions, retry backoff, worker recovery, lease-safe completion and database-to-broker reconciliation. Includes a React and TypeScript dashboard.

**Stack:** Python · Django REST Framework · PostgreSQL · Redis Streams · React · TypeScript · Docker

### [Support Ticket Triage Agent](https://github.com/dks1625/support-ticket-triage-agent)
A local-first support workflow built with LangGraph and Ollama. Classifies tickets, retrieves runbook guidance using BM25 plus dense-vector search with weighted Reciprocal Rank Fusion, drafts investigation notes and customer holding replies, and routes high-severity or questionable cases for human approval. Includes evaluation workflows and optional LangSmith tracing.

**Stack:** Python · FastAPI · LangGraph · LangChain · Ollama · ChromaDB · BM25 · LangSmith

### [Weather MCP Server](https://github.com/dks1625/weather-mcp-server)
A Python MCP server exposing US National Weather Service alerts and forecasts over STDIO and Streamable HTTP. Includes bearer-token middleware, health checks, Docker support, GitHub Actions CI and an Azure Container Apps Bicep template. The project has been tested locally; Azure deployment has not been performed.

**Stack:** Python · MCP · httpx · Docker · GitHub Actions · Azure Bicep · pytest · Ruff

### [Airline Tweet Sentiment — CNN + LSTM](https://github.com/dks1625/airline-sentiment-cnn-lstm)
A Keras text classifier that labels US airline tweets as negative, neutral or positive using a 1D CNN and bidirectional LSTM. Evaluated on a held-out set of 2,196 tweets, achieving 77.2% accuracy and 0.718 macro F1.

**Stack:** Python · TensorFlow · Keras · CNN · BiLSTM · NLP · Text Classification

## Areas I'm exploring

- Backend architecture and distributed systems
- Reliable asynchronous processing and fault recovery
- LLM applications, RAG and agent workflows
- Retrieval evaluation and observability
- MCP and practical AI tool integration
- Cloud deployment and CI/CD

---

I like building systems that solve concrete problems and can be understood, tested and operated.
