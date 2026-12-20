# Hi, I'm Devesh 😎

**Backend-Heavy Full-Stack Software Engineer | Python · APIs · Distributed Systems**

I build and support end-to-end software, with a strong focus on backend engineering. My experience spans Python services, REST and SOAP integrations, SQL databases, asynchronous processing, automation and production support, alongside building frontend interfaces with React and TypeScript.

I bring 5+ years of experience working on enterprise software and enjoy taking features from API and data design through to a usable application.

## 🛠️ Tech Stack

**Languages:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=databricks&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![Perl](https://img.shields.io/badge/Perl-39457E?style=flat&logo=perl&logoColor=white)

**Backend:** ![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white) ![DRF](https://img.shields.io/badge/DRF-A30000?style=flat&logo=django&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![REST](https://img.shields.io/badge/REST-555555?style=flat) ![SOAP](https://img.shields.io/badge/SOAP-555555?style=flat)

**Frontend:** ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

**Databases & Messaging:** ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

**AI / ML:** ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat) ![scikit--learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

**RAG / Retrieval:** ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat) ![BM25](https://img.shields.io/badge/BM25-555555?style=flat) ![RRF](https://img.shields.io/badge/RRF-555555?style=flat) ![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat) ![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat)

**Cloud / DevOps:** ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white) ![Bicep](https://img.shields.io/badge/Bicep-0078D4?style=flat&logo=microsoftazure&logoColor=white)

**Enterprise tools:** ![Crystal Reports](https://img.shields.io/badge/Crystal%20Reports-2B579A?style=flat) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black) ![SSMS](https://img.shields.io/badge/SSMS-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-555555?style=flat)

## Featured projects

### [TasQ — Background Job Processing Service](https://github.com/dks1625/TasQ) · [Architecture](https://github.com/dks1625/TasQ#architecture)
A Django-based job processing service with a REST API, Redis Streams, independent workers and PostgreSQL-backed job state. Implements idempotent submissions, retry backoff, worker recovery, lease-safe completion and database-to-broker reconciliation. Includes a React and TypeScript dashboard. [View the workflow diagram](https://drive.google.com/file/d/1RmuUh4VaPLdKCUKJtXs-xDxKi0K5JB3F/view?usp=sharing).

**Stack:** Python · Django REST Framework · PostgreSQL · Redis Streams · React · TypeScript · Docker

### [Support Ticket Triage Agent](https://github.com/dks1625/support-ticket-triage-agent) · [Architecture](https://github.com/dks1625/support-ticket-triage-agent#architecture)
A local-first support workflow built with LangGraph and Ollama. Classifies tickets, retrieves runbook guidance using BM25 plus dense-vector search with weighted Reciprocal Rank Fusion, drafts investigation notes and customer holding replies, and routes high-severity or questionable cases for human approval. Includes evaluation workflows and optional LangSmith tracing.

**Stack:** Python · FastAPI · LangGraph · LangChain · Ollama · ChromaDB · BM25 · LangSmith

### [Weather MCP Server](https://github.com/dks1625/weather-mcp-server) · [Architecture](https://github.com/dks1625/weather-mcp-server#architecture)
A Python MCP server exposing US National Weather Service alerts and forecasts over STDIO and Streamable HTTP. Includes bearer-token middleware, health checks, Docker support, GitHub Actions CI and an Azure Container Apps Bicep template.

**Stack:** Python · MCP · httpx · Docker · GitHub Actions · Azure Bicep · pytest · Ruff

### [Airline Tweet Sentiment — CNN + LSTM](https://github.com/dks1625/airline-sentiment-cnn-lstm) · [Architecture](https://github.com/dks1625/airline-sentiment-cnn-lstm#architecture)
A Keras text classifier that labels US airline tweets as negative, neutral or positive using a 1D CNN and bidirectional LSTM. Evaluated on a held-out set of 2,196 tweets, achieving 77.2% accuracy and 0.718 macro F1. [View the evaluation plot](https://github.com/dks1625/airline-sentiment-cnn-lstm/blob/main/results.png).

**Stack:** Python · TensorFlow · Keras · CNN · BiLSTM · NLP · Text Classification

## Connect

[![GitHub](https://img.shields.io/badge/GitHub-dks1625-181717?style=flat&logo=github&logoColor=white)](https://github.com/dks1625) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Devesh%20Shukla-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/devesh-shukla-manit/) [![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:deveshshukla1625@gmail.com)

## Areas I'm exploring

- Backend architecture and distributed systems
- Reliable asynchronous processing and fault recovery
- Full-stack application development with React and TypeScript
- LLM applications, RAG and agent workflows
- Retrieval evaluation and observability
- MCP and practical AI tool integration
- Cloud deployment and CI/CD

---

I like building systems that solve concrete problems and can be understood, tested and operated.
