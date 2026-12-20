# Shreyas Patil

AI Engineer at **Energy4Life** (Salt Lake City, UT) · M.S. in Computer Science, University of Utah (May 2026, GPA 3.8/4.0) · Ex-Software Engineer at **LTIMindtree**.

I build production AI systems and the distributed backend infrastructure that keeps them reliable in front of real users. My core work spans hybrid RAG and LLM evaluation, multi-agent control planes, MCP tooling, Python/FastAPI, Java/Spring Boot, Apache Kafka, PostgreSQL (`pgvector`), SQLite WAL, PyTorch, ONNX Runtime, and Azure.

---

## Featured Projects

### [Pitloop](https://github.com/Endlesscrazz/pitloop) · Multi-Harness AI Agent Control Plane (`v1.4.0`, MIT)
Zero-dependency local control plane (`52K LOC`, Python 3.11+ stdlib + SQLite WAL) coordinating Claude Code, Codex, Gemini, and TOML-configured local agents (`Aider`, `Ollama`, `Goose`, `OpenCode`).
- **Orchestration & MCP:** Complexity-scored model routing, cheap read-only delegation, a 4-tool stdio MCP server, `<15ms` deterministic skill matching, and reversible SHA-256 profile bootstrapping across subprocess, `tmux`, and Docker containers.
- **Deterministic Gates & Reliability:** Diff-only secret scan, path-scope and test-deletion guards, `git patch-id` diff receipts, opposite-vendor critic review blocking stale approvals, wave-only `--no-ff` DAG merge queue with automatic rollback, and 7 SQLite-persisted circuit breakers with cross-vendor failover.
- **Verification:** 6-cell Linux/macOS CI (Python 3.11–3.13) with offline wheel checks; logged 57 pre-review stops across 320 verification runs and 83 labeled defects across 316 cross-vendor reviews.

### [Med-MIR](https://github.com/Endlesscrazz/MED-MIR) · Serverless Medical Image Retrieval ([Live Demo](https://med-mir.vercel.app/))
Client-side multimodal medical image retrieval engine over 512-dim BiomedCLIP embeddings on NIH ChestX-ray14 (`91.1%` strict Recall@10, `100%` semantic) with a custom binary embedding stream loader.
- Diagnosed ONNX dynamic-shape export failures to apply INT8 dynamic quantization, compressing model size `65%` (`747MB -> 260MB`) and speeding inference `2.6x` (`49ms -> 18ms`) at `0.99` cosine fidelity in browser Web Workers with zero cloud GPU hosting.

### [Startup Compass](https://github.com/Endlesscrazz/Startup-Compass) · Semantic Civic Resource Navigator ([Live Demo](https://startup-compass-one.vercel.app/))
Live semantic matching engine for Utah founders over 211 civic and funding programs using Gemini 3072-dim embeddings, sub-millisecond `Float32Array` cosine ranking, and Groq explanations at `843ms p50` latency (zero databases, zero cold-start API calls).
- Built the matching engine and two-pass rank-then-exclude pipeline enforcing hard county-level eligibility instead of soft score penalties (`100%` geographic accuracy across all 6 official stakeholder personas).

### [Airflow-rate-prediction](https://github.com/Endlesscrazz/Airflow-rate-prediction) · Thermal IR ML Research Pipeline
University of Utah research pipeline processing `100GB+` of thermal IR video into `7K+` training samples via a 5-stage CV pipeline (Theil-Sen temporal regression, Z-score heat maps, SAM ViT-B segmentation, OBB crop-rotate-resize) with zero manual labeling.
- Designed a CNN-LSTM hybrid reaching test-set `R^2` of `0.86–0.89` across 3 materials after catching a `+0.30 R^2` session-level data leakage bug via `StratifiedGroupKFold` across `100+` Optuna trials on SLURM HPC with MLflow.

### [Clinical-Triage-Agent](https://github.com/Endlesscrazz/Clinical-Triage-Agent) · Evaluation-First Clinical Extraction Agent
Tool-orchestrated clinical extraction agent for discharge summaries (diagnoses, medications, follow-up actions) built around field-level extraction quality, ICD hallucination tracking, and tool reliability.

### [Context-Bridge](https://github.com/Endlesscrazz/Context-Bridge) · Local MCP Session Continuity Server
Local MCP server for recovering active coding context across sessions from structured project logs rather than rescanning repositories.

---

## Experience Snapshot

- **AI Engineer, Energy4Life** (`Jul 2026 – Present`) — Production hybrid RAG service on Azure (`Postgres + pgvector`, cross-encoder reranking, calibrated abstention, eval-gated CI), consent-bound consumer long-term memory service behind a fail-closed API (`617ms` staging recall vs `800ms` gate), verbatim-provenance nightly LLM pipeline, and default-deny OAuth 2.1/OIDC access layer.
- **Machine Learning Engineer (Research), University of Utah** (`Mar 2025 – Jan 2026`) — Thermal IR CNN-LSTM regression (`R^2 0.86–0.89`), 5-stage automated CV pipeline (`100GB+` video), and async Python inference backend cutting UI latency from `5s` to `30ms`.
- **Software Engineer, LTIMindtree** (`Jun 2022 – Jul 2024`) — Java Spring Boot microservices for Visa/Mastercard FPAN-to-DPAN card tokenization with strict ACID guarantees across millions of daily transactions; contributed to Apache Kafka latency reduction (`20s -> 1s`); SonarQube CI/CD gates across `10+` microservices.

---

## Core Stack

- **LLM & Agents:** RAG, Hybrid Retrieval, Reranking, Long-Term Memory, Eval-Gated CI, Multi-Agent Systems, MCP
- **ML & Inference:** PyTorch, Hugging Face, ONNX Runtime, INT8 Quantization, OpenCV, scikit-learn, MLflow, Optuna
- **Backend & Data:** Python, Java, TypeScript, FastAPI, Spring Boot, Apache Kafka, PostgreSQL (`pgvector`), SQLite WAL, Next.js
- **Cloud & Infra:** Azure (Container Apps, Key Vault), Docker, AWS (EC2, S3), OAuth 2.1/OIDC, GitHub Actions, SLURM HPC

---

## Connect

- **LinkedIn:** [linkedin.com/in/shreyas-p-0710](https://www.linkedin.com/in/shreyas-p-0710/)
- **Email:** [shreyas.patiledu07@gmail.com](mailto:shreyas.patiledu07@gmail.com)
