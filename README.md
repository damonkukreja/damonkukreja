# Damon Kukreja

**UC Berkeley Data Science graduate (B.A., August 2026) pursuing entry-level software engineering and backend development roles.**

I build Java/Spring Boot applications, REST APIs, and data-backed workflows. I enjoy designing clear service boundaries, testing failure cases, and making AI-assisted features useful without letting them override deterministic application behavior.

## Featured project

### [Smart Irrigation Diagnostics Platform](https://github.com/damonkukreja/smart-irrigation-diagnostics)

An independent full-stack application for reviewing irrigation telemetry and running diagnostics.

- Built a Spring Boot REST API and Angular interface with PostgreSQL persistence for irrigation zones, telemetry, diagnostic runs, and findings.
- Implemented five deterministic Java rules for flow, pressure, and soil-moisture anomalies using an extensible `AnomalyRule` interface.
- Added local Qwen explanations through Ollama while keeping anomaly classifications rule-based. Diagnostic results remain available when AI inference fails.
- Added JUnit/Mockito unit and controller tests for diagnostic behavior and API failure cases.
- Recorded inference latency, token usage, generation throughput, and status to make the optional AI layer observable.

**Stack:** Java 21, Spring Boot, Angular, PostgreSQL, JPA/Hibernate, Ollama, JUnit, Mockito

### Engineering choices

The backend separates controllers, services, repositories, domain models, and API data objects. Diagnostic findings are generated and persisted before the local model explains them. That boundary makes the core result repeatable and keeps the application useful if the model is unavailable. The [project README](https://github.com/damonkukreja/smart-irrigation-diagnostics#readme) includes setup steps, API endpoints, architecture, and a reproducible demo scenario.

## Background and skills

My Berkeley coursework included data structures and algorithms, data engineering, deep learning, probability, and linear algebra. I have used Java, Python, and SQL in application and academic projects.

- **Languages:** Java, Python, SQL, C++
- **Application development:** Spring Boot, REST APIs, JPA/Hibernate, Angular
- **Data:** PostgreSQL, MongoDB, Pandas, NumPy
- **Testing and tools:** JUnit, Mockito, Git, Ollama
- **ML coursework:** PyTorch, scikit-learn

## Contact

- [LinkedIn](https://linkedin.com/in/damon-kukreja)
- damonkukreja@berkeley.edu
