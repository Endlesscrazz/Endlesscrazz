# Shreyas Patil

MS in Computer Science from the University of Utah (May 2026).

I build backend systems, full-stack applications, and practical ML/AI products. My strongest areas are Java/Spring Boot, Python, FastAPI, Kafka, Docker, PostgreSQL, PyTorch, ONNX Runtime, and cloud-oriented system design. Lately, I have been focused on agentic AI systems, evaluation-driven ML projects, and tools that solve real workflow problems.

I currently work as an AI Engineer at Energy4Life, building agentic AI systems and internal AI infrastructure — and I am always looking for exciting opportunities in the agentic AI space.

## Currently building

- `Job Radar` - a curation-first job-discovery pipeline: multi-source scraping, cost-routed LLM scoring with an eval harness, explainable match reasoning, and a web dashboard. Private while in active development.
- `Multi-agent content engine` - an orchestrator/researcher/writer/validator system on the raw Anthropic SDK, with corpus-grounded generation and a validator that can refuse.

## Selected projects

### [Context-Bridge](https://github.com/Endlesscrazz/Context-Bridge)
Local MCP server for recovering dynamic coding context across Claude Code sessions.

- Built around retrieval of recently relevant files, decisions, and next steps instead of rescanning entire projects
- Exposes MCP tools for resume packets, relevant files, and continuity notes
- Strong example of systems thinking, context management, and product-minded developer tooling

### [MED-MIR](https://github.com/Endlesscrazz/MED-MIR)
Browser-based medical image retrieval with client-side inference using ONNX Runtime Web and vector search.

- Eliminated an estimated `$2K/month` in GPU serving cost by moving inference fully into the browser
- Improved inference from `49ms -> 18ms`
- Compressed the model by `65%` with `0.99` cosine similarity retention after quantization

### [Clinical-Triage-Agent](https://github.com/Endlesscrazz/Clinical-Triage-Agent)
Clinical AI agent that extracts diagnoses, medications, and follow-up actions from discharge summaries using tool orchestration.

- Built around evaluation, not just demo outputs — measured `93%` diagnosis-field recall on an initial labeled eval set
- Designed to measure field-level extraction quality, ICD hallucination rate, and tool reliability
- Focused on defensible engineering decisions for real-world AI systems

### [Airflow-rate-prediction](https://github.com/Endlesscrazz/Airflow-rate-prediction)
ML research pipeline for predicting building air-leak rates from thermal IR video.

- Built a pipeline from raw thermal video to structured training data, model training, and evaluation
- Used PyTorch, OpenCV, SAM-based segmentation, Optuna, and grouped cross-validation
- Improved over feature-based baselines while keeping evaluation honest across recording sessions

### Transformer Attention Visualizer
Full-stack neural machine translation app with a React frontend and FastAPI backend for inspecting transformer attention behavior.

- Built an end-to-end inference and visualization workflow
- Containerized the app with Docker
- Reached `BLEU 28.4` with sub-`200ms` serving latency

### Fault-Tolerant E-Commerce Backend
Microservices backend built with Java, Spring Boot, PostgreSQL, and Docker.

- Designed services around resilience patterns including circuit breakers and JWT-based auth
- Load tested at `500+ req/sec`
- Built to practice production backend patterns beyond classroom projects

## Experience snapshot

### Energy4Life - AI Engineer
- Building agentic AI systems and the internal AI/RAG infrastructure for the company
- Working across multi-agent orchestration, evaluation, and production LLM cost/reliability tradeoffs

### University of Utah - Research Engineer (Software Systems)
- Built async Python backend systems for compute-heavy workloads
- Improved UI-facing latency from `5s -> 30ms`
- Worked on a `100GB+` sensor data pipeline and containerized shared environments with Docker

### LTIMindtree - Software Engineer
- Built Java Spring Boot microservices for high-volume financial transaction systems
- Worked with Kafka, PostgreSQL, and CI/CD pipelines
- Helped improve code quality and mentored junior engineers

## What I enjoy building

- Backend infrastructure and distributed systems
- ML systems and model-serving workflows
- Agentic AI applications with strong evaluation methodology
- Developer tools and workflow automation

## Connect

- GitHub: [Endlesscrazz](https://github.com/Endlesscrazz)
- LinkedIn: [shreyas-p-0710](https://www.linkedin.com/in/shreyas-p-0710/)
- Email: [shreyas.patiledu07@gmail.com](mailto:shreyas.patiledu07@gmail.com)

## Notes for visitors

Some of my current work is still being polished for public release. If you are a recruiter, engineer, or researcher interested in backend systems, distributed systems, ML infrastructure, or applied AI, I would be glad to connect.
