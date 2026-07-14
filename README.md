# Engin Gungor

### Junior Software Developer | Backend, Full Stack & LLM Integration

I am a Computer Science graduate with hands-on experience building robust backend and web applications with **Java, Python, and Rust**. My main interests are data-driven systems, relational databases, and the practical integration of Large Language Models (LLMs). I combine clean software architecture with a structured, analytical, and collaborative approach to development.

I am particularly interested in full stack development, API design, automation, and intelligent data processing.

## Tech Stack

| Area | Technologies and Topics |
| --- | --- |
| Backend & APIs | Java, Spring Boot, Python, FastAPI, Rust, REST APIs, Jakarta EE |
| Data & Persistence | PostgreSQL, data modelling, relational databases, CSV exports |
| Web Development | HTML, CSS, JavaScript, server-side web applications |
| AI & Automation | LLM integration, Ollama, prompt engineering, data extraction |
| Quality & Collaboration | Git, Maven, Unit testing, Docker, Kubernetes, CI/CD, agile teamwork |

## Selected Projects

### UrbanPulse - Full-Stack City Simulation

[View repository](https://github.com/eguengoer/UrbanPulse)

UrbanPulse is an interactive city-planning and simulation application that turns user decisions into visible, persisted consequences. Authenticated users create scenario-based cities, plan roads and building areas directly on a 30x30 grid, manage their budget, run simulation ticks, and analyse traffic and pollution through heatmaps.

The project demonstrates a complete full-stack product flow: a React frontend provides direct manipulation and visual feedback, while a Spring Boot backend enforces domain rules, ownership, and economic constraints before storing the city state in PostgreSQL.

**Key contributions and implementation:**

- Built a JWT-based authentication flow with registration, login, protected API endpoints, and user-owned cities.
- Designed REST APIs and Spring Boot domain logic for city creation, scenario selection, tile placement, simulation ticks, events, warnings, and metric snapshots.
- Implemented drag-based bulk placement for roads and rectangular building areas, including server-side atomic validation and budget checks.
- Created a simulation economy with construction costs, maintenance, tax income, refunds, and budget-aware placement rules.
- Developed interactive React dashboards with traffic and pollution heatmaps, simulation metrics, event timelines, loading and error states, and persisted city selection.
- Added PostgreSQL persistence with Flyway migrations, automated backend/frontend tests, Docker Compose for the full local stack, and Kubernetes manifests for local cluster experiments.

**Technologies:** Java, Spring Boot, Spring Security, React, TypeScript, PostgreSQL, Flyway, JWT, REST APIs, Docker Compose, Nginx, Kubernetes, Maven, Vitest, GitHub Actions

---

### LLM-Powered Web Scraping System

**Bachelor's Thesis** - [View repository](https://github.com/eguengoer/LLM-Web-Scraper)

An automated system for reliably extracting structured data from websites. The application combines conventional web scraping with Large Language Models to generate, evaluate, and improve extraction rules automatically.

The goal was not simply to retrieve individual pieces of content from a web page. Instead, I developed a reusable extraction pipeline that aims to produce robust results across varying website structures. LLMs generate XPath expressions, assess their quality against reference data, and provide a fallback when a rule cannot reliably extract a value.

**Key contributions and implementation:**

- Designed and implemented an end-to-end web data extraction pipeline using Python and Scrapy.
- Integrated LLMs through Ollama to generate and optimise XPath selectors.
- Developed an evaluation approach for generated extraction rules using precision, recall, F1 score, coverage, and cardinality metrics.
- Implemented fallback logic that uses an LLM to extract missing or insufficiently extracted values directly from page content.
- Built a FastAPI backend for configuring, executing, and managing extraction runs.
- Created a web interface with HTML, CSS, and JavaScript for entering URLs and target fields and for presenting results.
- Persisted configurations, extraction rules, and results in PostgreSQL, with CSV export for further analysis.

**Technologies:** Python, Scrapy, Ollama, FastAPI, PostgreSQL, XPath, HTML, CSS, JavaScript

---

### IoT Communication and REST API

**Bachelor's Project**

Developed a REST API in Rust to process, store, and provide IoT sensor data. The project connected continuous device communication with database persistence and an API through which measurement data could be accessed by other applications.

In addition to implementation, the project required close collaboration in a large team. In a group of 19 people, we planned work, aligned goals, tracked deadlines, and integrated the individual components into a shared demonstrator.

**Key contributions and implementation:**

- Developed a REST API in Rust to process and serve sensor data.
- Connected PostgreSQL for persistent storage and querying of measurement data.
- Implemented IoT device communication with CoAP Observe and keep-alive mechanisms for continuous data transfer.
- Integrated the components into a demonstrator covering four sensor data collection and analysis use cases.
- Contributed to project planning, goal definition, coordination, and regular team meetings.

**Technologies:** Rust, CoAP, REST API, PostgreSQL, Git

---

### Examination Management Software

**University Project**

Developed a web-based examination management system in a team of six. The system models common university processes and provides different features and permissions for students, lecturers, and administrative users.

The main focus was on a transparent application architecture, clear authorisation rules, and testable business logic. The application followed a Spring Boot-like architecture and was supported by unit tests.

**Key contributions and implementation:**

- Implemented core domain functions for registering for and withdrawing from examinations and courses.
- Developed appointment management, grade entry, and grade overview functionality.
- Implemented role-based access control for different user groups.
- Contributed to the backend architecture using Java, Jakarta EE, Maven, and WildFly.
- Created and maintained unit tests to support software quality.

**Technologies:** Java, Jakarta EE, Maven, WildFly, Unit Testing, Git

## How I Work

I enjoy learning new technical and domain-specific topics, structuring complex requirements, and turning them into maintainable software. Clear interfaces, clean data models, automated testing, and effective teamwork are particularly important to me.

## Contact

- Email: [gungor.engin@outlook.de](mailto:gungor.engin@outlook.de)
- GitHub: [@eguengoer](https://github.com/eguengoer)
- LinkedIn: [Engin Güngör](https://www.linkedin.com/in/engin-güngör-204ab6313?utm_source=share_via&utm_-content=profile&utm_medium=member_ios)

---

_Open to junior software development roles in backend, full stack, and data-driven applications._
