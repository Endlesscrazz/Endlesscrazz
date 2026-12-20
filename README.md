<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="Shreyas Patil - AI Engineer at Energy4Life" src="./assets/hero-dark.svg" width="100%" />
  </picture>
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/shreyas-p-0710/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:shreyas.patiledu07@gmail.com"><img src="https://img.shields.io/badge/Email-1F2937?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/Endlesscrazz/pitloop"><img src="https://img.shields.io/badge/Flagship_OSS-Pitloop_v1.4.0-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="Pitloop" /></a>
  <a href="https://med-mir.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-Med--MIR-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Med-MIR" /></a>
  <a href="https://startup-compass-one.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-Startup_Compass-4F46E5?style=for-the-badge&logo=vercel&logoColor=white" alt="Startup Compass" /></a>
</p>

### What I Build & Care About

- **Production AI:** Hybrid RAG, consent-bound agent memory, verbatim provenance, and eval-gated CI.
- **Systems Rigor:** Fail-closed OAuth 2.1/OIDC, deterministic review gates, sub-second latency, and fast rollbacks.
- **Now:** Shipping production AI systems on Azure at **Energy4Life** and maintaining **[Pitloop](https://github.com/Endlesscrazz/pitloop)** (52K LOC open-source agent control plane).

### Featured Work

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Endlesscrazz/pitloop"><strong>Pitloop</strong></a> · <em>Multi-Harness AI Agent Control Plane</em><br/>
      <img src="https://img.shields.io/badge/v1.4.0-MIT-0F766E?style=flat-square" alt="v1.4.0 MIT" />
      <img src="https://img.shields.io/badge/52K_LOC-0_Runtime_Deps-3776AB?style=flat-square" alt="Zero Deps" />
      <img src="https://img.shields.io/badge/MCP-SQLite_WAL-1F2937?style=flat-square" alt="MCP" /><br/>
      Coordinates Claude Code, Codex, and Gemini with complexity routing, deterministic gates, and opposite-vendor review (83 defects caught in 316 reviews).
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Endlesscrazz/MED-MIR"><strong>Med-MIR</strong></a> · <em>Serverless Medical Image Retrieval</em> (<a href="https://med-mir.vercel.app/">Live</a>)<br/>
      <img src="https://img.shields.io/badge/ONNX_INT8-2.6x_Faster-2563EB?style=flat-square" alt="ONNX INT8" />
      <img src="https://img.shields.io/badge/Zero_Cloud_GPU-059669?style=flat-square" alt="Zero Cloud GPU" />
      <img src="https://img.shields.io/badge/Recall@10-91.1%25-1F2937?style=flat-square" alt="Recall@10" /><br/>
      Browser-side BiomedCLIP search over NIH ChestX-ray14 in Web Workers (<code>747MB -&gt; 260MB</code>, <code>49ms -&gt; 18ms</code>, <code>0.99</code> cosine fidelity).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Endlesscrazz/Startup-Compass"><strong>Startup Compass</strong></a> · <em>Civic Resource Navigator</em> (<a href="https://startup-compass-one.vercel.app/">Live</a>)<br/>
      <img src="https://img.shields.io/badge/843ms_p50-4F46E5?style=flat-square" alt="843ms p50" />
      <img src="https://img.shields.io/badge/100%25_Geo_Accuracy-059669?style=flat-square" alt="100% Geo" />
      <img src="https://img.shields.io/badge/211_Programs-1F2937?style=flat-square" alt="211 Programs" /><br/>
      Zero-DB semantic matching for Utah founders using 3072-dim embeddings and a two-pass hard county eligibility filter.
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Endlesscrazz/Airflow-rate-prediction"><strong>Thermal IR Airflow ML</strong></a> · <em>UofU Research Pipeline</em><br/>
      <img src="https://img.shields.io/badge/PyTorch-CNN--LSTM-EE4C2C?style=flat-square" alt="PyTorch" />
      <img src="https://img.shields.io/badge/R%C2%B2-0.86--0.89-059669?style=flat-square" alt="R2" />
      <img src="https://img.shields.io/badge/100GB+_IR_Video-1F2937?style=flat-square" alt="100GB+ Video" /><br/>
      Automated 5-stage CV pipeline (SAM ViT-B) and leakage-free <code>StratifiedGroupKFold</code> regression on SLURM HPC (<code>7K+</code> samples).
    </td>
  </tr>
</table>

<sub>Also on GitHub: <a href="https://github.com/Endlesscrazz/Clinical-Triage-Agent">Clinical-Triage-Agent</a> (eval-first clinical extraction) · <a href="https://github.com/Endlesscrazz/Context-Bridge">Context-Bridge</a> (local MCP session continuity)</sub>

### Experience

| Role | Org | Key Shipped Work |
|---|---|---|
| **AI Engineer** | Energy4Life *(Jul 2026 - Present)* | Production hybrid RAG + consent-bound memory (`617ms` recall) + default-deny OAuth 2.1 on Azure (`~45s` rollback) |
| **ML / Research Engineer** | Univ. of Utah *(Mar 2025 - Jan 2026)* | Thermal IR CNN-LSTM (`R² 0.86-0.89`), 5-stage CV pipeline, and async inference backend (`5s -> 30ms`) |
| **Software Engineer** | LTIMindtree *(Jun 2022 - Jul 2024)* | Visa/Mastercard tokenization microservices (Java/Spring Boot) and Kafka latency reduction (`20s -> 1s`) |

### Core Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/PostgreSQL_(pgvector)-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="Postgres" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX" />
  <img src="https://img.shields.io/badge/MCP-0F766E?style=flat-square" alt="MCP" />
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
</p>
