# Engin Güngör

### Backend & Full-Stack Software Developer

Computer Science graduate focused on **backend and full-stack development** with **Java / Spring Boot**, **C# / .NET** and **Python**.  
I build end-to-end applications with **React / TypeScript**, **PostgreSQL**, **Docker**, and modern **RAG / LLM integrations**.

Currently, I am developing a **multi-tenant RAG knowledge platform** with ASP.NET Core, PostgreSQL, Qdrant, Gemini embeddings, hybrid retrieval, and a React frontend.

---

## Tech Stack

### Backend

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

### Frontend

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### Data & Persistence

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

### DevOps & Tooling

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Git](https://img.shields.io/badge/Git/Github-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![CI](https://img.shields.io/badge/Continuous_Integration-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

### AI / Retrieval

![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Retrieval_Augmented_Generation-444444?style=for-the-badge)
![Vector Search](https://img.shields.io/badge/Vector_Search-Hybrid_Retrieval-444444?style=for-the-badge)

---

## Projects

### RAG Knowledge Platform

**C# · .NET 10 · ASP.NET Core · React · TypeScript · PostgreSQL · Qdrant · Gemini**

A multi-tenant knowledge platform for uploading, processing, and querying documents through retrieval-augmented generation.

- Built with **Clean Architecture**, ASP.NET Core Identity, project-based RBAC, JWT access tokens, and rotating refresh tokens
- Implemented an asynchronous document-ingestion pipeline with secure upload validation, structured/code-aware chunking, Gemini embeddings, and Qdrant indexing
- Added **hybrid dense + sparse retrieval**, Reciprocal Rank Fusion, deterministic reranking, source metadata, and project-isolated search
- Built a SignalR-based streaming chat with conversation memory, citations, controlled refusal behavior, and prompt-injection protections
- Added extensive automated testing across .NET, infrastructure, security, project isolation, RAG evaluation, and React components
- Added GitHub Actions CI for build, test, integration checks, generated API-client validation, security scans, and RAG evaluation

> Repository link coming soon.

<!-- Replace the line above with:
[View repository](YOUR_RAG_REPOSITORY_URL)
-->

<!-- Add screenshot here when ready:
<p align="center">
  <img src="YOUR_RAG_SCREENSHOT_PATH" alt="RAG Knowledge Platform" width="900">
</p>
-->

---

### UrbanPulse — Full-Stack City Planning Simulation

[View repository](https://github.com/eguengoer/UrbanPulse)

**Java · Spring Boot · Spring Security · React · TypeScript · PostgreSQL · Docker · Kubernetes**

A browser-based city-planning simulation in which users create cities on a 30×30 grid and see the economic, environmental, and infrastructure consequences of their decisions.

- Built a Spring Boot REST API for authentication, city management, scenarios, simulation ticks, events, and persisted snapshots
- Implemented JWT authentication, Spring Security, JPA/Hibernate, Flyway migrations, and server-side city ownership checks
- Implemented atomic bulk placement so drag operations are only persisted if all affected tiles and budget rules are valid
- Built server-side simulation logic for population, jobs, energy, traffic, pollution, satisfaction, budget, and maintenance costs
- Developed a React/TypeScript interface with drag placement, dashboards, heatmaps, metrics, timelines, and persisted city state
- Containerized backend, frontend, and PostgreSQL with Docker Compose and created Kubernetes manifests with probes, resource limits, persistent storage, and hardened container settings
- Added GitHub Actions CI with backend/frontend tests, Docker-build validation, Trivy scans, Kustomize rendering, and kubeconform validation

<!-- Add screenshot here:
<p align="center">
  <img src="YOUR_URBANPULSE_SCREENSHOT_PATH" alt="UrbanPulse city simulation" width="900">
</p>
-->

---

### LLM-Powered Web Scraping System

**Bachelor's Thesis** · [View repository](https://github.com/eguengoer/LLM-Web-Scraper)

**Python · Scrapy · FastAPI · PostgreSQL · Ollama · XPath**

An automated system for extracting structured web data using conventional scraping together with LLM-generated extraction rules and fallback extraction.

- Designed and implemented an end-to-end extraction pipeline with Python and Scrapy
- Integrated local LLMs through Ollama to generate and optimize XPath selectors
- Evaluated generated extraction rules with precision, recall, F1 score, coverage, and cardinality metrics
- Implemented LLM fallback extraction when generated selectors were insufficient
- Built a FastAPI backend and web interface for configuring, executing, and reviewing extraction runs
- Persisted configurations, rules, and results in PostgreSQL with CSV export support

---

## Other Projects

### IoT Communication & REST API
**Rust · CoAP · REST API · PostgreSQL**

Bachelor project developed in a team of 19 people. Built parts of a Rust REST API for processing and serving IoT sensor data, integrated PostgreSQL persistence, and implemented continuous device communication using CoAP Observe and keep-alive mechanisms.

### Examination Management Software
**Java · Jakarta EE · Maven · WildFly · Unit Testing**

University project developed in a six-person team. Implemented examination/course registration, appointment management, grade workflows, role-based permissions, and unit-tested backend logic using Java and Jakarta EE.

---

## Current Focus

- Backend engineering with **Java / Spring Boot**, **C# / .NET** and **Python**
- Full-stack development with **React / TypeScript**
- Relational data modelling with **PostgreSQL**
- Containerized development with **Docker** and **Kubernetes**
- Practical integration of **RAG, embeddings, vector search, and LLM APIs**

---

## Contact

- **Email:** [gungor.engin@outlook.de](mailto:gungor.engin@outlook.de)
- **LinkedIn:** [Engin Güngör](https://www.linkedin.com/in/engin-güngör-204ab6313)
- **GitHub:** [@eguengoer](https://github.com/eguengoer)

---

**Open to backend and full-stack software engineering opportunities with Java / Spring Boot, C# / .NET.** or **Python**.
