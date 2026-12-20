# Hi, I'm Devesh 👋

**Software Engineer | Backend Systems | Applied AI**

I build backend services, data-driven applications and practical AI workflows. I have 5+ years of experience working on enterprise software, including backend development, API integrations, database optimization, automation and production support.

My recent projects explore distributed job processing, MCP-based tool integration, retrieval-augmented generation and deep-learning-based text classification.

## Tech stack

- **Languages:** Python, SQL, TypeScript, JavaScript, Perl
- **Backend:** Django, Django REST Framework, FastAPI, REST APIs, SOAP
- **AI / ML:** LangChain, LangGraph, RAG, BM25, ChromaDB, Ollama, TensorFlow, Keras, scikit-learn
- **Databases & messaging:** PostgreSQL, SQL Server, Redis Streams, SQLite
- **Cloud & DevOps:** Docker, GitHub Actions, Azure, Azure Bicep, CI
- **Protocols & tooling:** Model Context Protocol (MCP), Git, pytest, Ruff, LangSmith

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
