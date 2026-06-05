# 🏗️ I-Architect: Generative AI for Software Architecture

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://python.org)
[![Django](https://img.shields.io/badge/Django-Asynchronous-092E20?logo=django&logoColor=white)](https://djangoproject.com)
[![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-FF4F00?logo=langchain&logoColor=white)](https://langchain.com)
[![Celery](https://img.shields.io/badge/Celery-Distributed_Tasks-37814A?logo=celery&logoColor=white)](https://docs.celeryq.dev)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?logo=docker&logoColor=white)](https://docker.com)

> **🚧 Development Status:** I-Architect is currently in its last phase of active development, with a strict deadline for the final production-ready release in **June 2026**. This project serves as a final-year AI Engineering Graduation Project at Alamein International University (AIU).

**I-Architect** is a multi-agent AI system that bridges the gap between natural language requirements and concrete software engineering by autonomously generating optimized, C4-compliant architectures.

---

## 📖 The Problem & Our Solution

Software architecture design is traditionally a manual, time-consuming process that often suffers from human bias and a disconnect between raw requirements and the final system design. 

**I-Architect** introduces a "Logic-First" approach. Instead of functioning as a visual drawing tool, it operates as a mathematical and semantic reasoning engine. By leveraging parallel LLM workflows, vector embeddings, and rigorous evaluation frameworks like SAAM, I-Architect ensures that every architectural pattern selected is directly traceable to an Architecturally Significant Requirement (ASR).

---

## 🧠 Deep Dive: The Multi-Agent Pipeline

The core intelligence of I-Architect is distributed across specialized AI agents orchestrated by **LangGraph**. The pipeline executes sequentially, with heavy parallelization occurring inside the subgraphs.

### 1. Requirement Analysis Agent (RAA)
The RAA acts as the analytical brain of the system, taking raw inputs and producing a C4-compliant entity-relationship JSON model. 
* **ARLO Integration & Clustering:** The RAA partitions large requirement sets into coherent, overlapping batches using ARLO condition groups as anchors.
* **Parallel Subgraphs & Judge Node:** Within each batch, three RAA subgraphs run in parallel, using different prompt strategies (SAAM-first, Pattern-driven, and Entity/relationship-driven). A "Judge" node then evaluates and merges these runs to incrementally build a consistent architecture model while minimizing compute and maximizing accuracy. 
* **Model Benchmarking:** The system supports dynamic model routing, rigorously benchmarking top-tier LLMs like DeepSeek v3.2 and Qwen3.6:35b for optimal ASR extraction and quality attribute weighting.

### 2. Architecture Generation Agent (AGA)
* **Translation to Code:** The AGA consumes the structured JSON output from the RAA. 
* **Diagram-as-Code:** It handles all diagram and code generation, dynamically writing `PlantUML` syntax to visualize the Context, Container, and Component levels of the C4 model. 

### 3. Scoring Agent (SA)
* Acts as the objective evaluator, ensuring the AGA's output doesn't hallucinate and mathematically satisfies the initial constraints.
* Scores the architecture out of 100% based on Syntax Validation, Requirement Traceability, Structural Fidelity, and SAAM / ATAM Tradeoff Alignment.

---

## ⚙️ Enterprise Backend & Fault Tolerance

I-Architect is not a simple script; it is a fully decoupled microservices architecture designed to handle long-running, asynchronous LLM tasks.

* **Asynchronous Task Queues:** **Django** serves as the API controller, delegating heavy agentic workflows to **Celery** workers backed by **Redis**. This prevents API timeouts during complex LangGraph executions.
* **State Checkpointing & Crash Recovery:** The pipeline utilizes SQLite checkpointing to persist the full LangGraph state after every super-step. If a process is interrupted (e.g., timeout or OOM kill), the pipeline resumes precisely from the last committed checkpoint, skipping already completed batches to save compute and time.
* **Vector Data Persistence:** Requirement embeddings (processed via FastEmbed) are stored separately from the LangGraph state channels to keep checkpoint snapshots lean and highly performant. 

---

## 🛠️ Technology Stack

| Domain | Technologies Used |
| :--- | :--- |
| **Backend & APIs** | Django, Django REST Framework, Celery, Redis |
| **AI Orchestration** | LangGraph, LangChain, Pydantic |
| **Data & Vectors** | PostgreSQL, SQLite (State Checkpoints), FastEmbed (`all-MiniLM-L6-v2`) |
| **Frontend / UI** | Streamlit, PlantUML Server (Java 17) |
| **DevOps** | Docker, Docker Compose |
