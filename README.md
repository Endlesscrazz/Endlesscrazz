<div align="center">

# Shreyas Patil

**AI Engineer @ Energy4Life** · **M.S. Computer Science, University of Utah (3.8 GPA)** · **Ex-LTIMindtree (Java / Kafka)**

*Building production AI systems, multi-agent control planes, and distributed backends that hold up in front of real users.*

<p>
  <a href="https://www.linkedin.com/in/shreyas-p-0710/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:shreyas.patiledu07@gmail.com"><img src="https://img.shields.io/badge/Email-1F2937?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/Endlesscrazz/pitloop"><img src="https://img.shields.io/badge/Flagship_OSS-Pitloop_v1.4.0-0F766E?style=for-the-badge&logo=github&logoColor=white" alt="Pitloop" /></a>
  <a href="https://med-mir.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-Med--MIR-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Med-MIR Live" /></a>
  <a href="https://startup-compass-one.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-Startup_Compass-4F46E5?style=for-the-badge&logo=vercel&logoColor=white" alt="Startup Compass Live" /></a>
</p>

</div>

---

## At a Glance (6-Second Recruiter Scan)

| Track | What I Build | Concrete Proof |
|---|---|---|
| **Applied AI & Agents** | Hybrid RAG, eval-gated CI, long-term memory, deterministic provenance, multi-agent control planes | Production RAG + memory on Azure (`617ms` recall vs `800ms` gate); [Pitloop](https://github.com/Endlesscrazz/pitloop) (`52K LOC`, `0` runtime deps, MCP server) |
| **Backend & Distributed** | High-throughput microservices, event streams, fail-closed auth, SQLite WAL & Git isolation | Visa/Mastercard tokenization microservices; Kafka latency `20s -> 1s` (team); OAuth 2.1/OIDC default-deny access; `~45s` Azure rollback |
| **ML & Edge Inference** | Quantized browser inference, computer vision pipelines, leakage-free experiment rigor | [Med-MIR](https://med-mir.vercel.app/) ONNX INT8 (`747MB -> 260MB`, `2.6x` faster, zero cloud GPU); UofU CNN-LSTM (`R^2 0.86–0.89`, `100GB+` IR video) |

---

## How My Work Connects

```mermaid
flowchart LR
    subgraph A["Production AI & Agents"]
        A1["Hybrid RAG + Rerank<br/>& Eval-Gated CI"]
        A2["Long-Term Memory &<br/>Verbatim Provenance"]
        A3["Pitloop Control Plane<br/>MCP + Opposite-Vendor Gates"]
    end

    subgraph B["Distributed Backend & Auth"]
        B1["Java Spring Boot &<br/>Apache Kafka (Fintech)"]
        B2["Default-Deny Access<br/>OAuth 2.1 / OIDC"]
        B3["SQLite WAL, Git Worktrees<br/>& Azure Staged Rollouts"]
    end

    subgraph C["ML Systems & Edge Inference"]
        C1["Med-MIR: BiomedCLIP<br/>INT8 ONNX in Web Workers"]
        C2["Thermal IR CNN-LSTM<br/>& SAM ViT-B Pipeline"]
        C3["Startup Compass<br/>Two-Pass Semantic Filter"]
    end

    A --> D["Reliable AI Systems<br/>in Front of Real Users"]
    B --> D
    C --> D
```

---

## Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Endlesscrazz/pitloop">Pitloop</a> · Multi-Harness AI Agent Control Plane</h3>
      <p>
        <img src="https://img.shields.io/badge/v1.4.0-MIT-0F766E?style=flat-square" alt="v1.4.0 MIT" />
        <img src="https://img.shields.io/badge/Python_3.11+-0_Runtime_Deps-3776AB?style=flat-square" alt="Zero Deps" />
        <img src="https://img.shields.io/badge/SQLite_WAL-MCP_Server-1F2937?style=flat-square" alt="SQLite WAL + MCP" />
      </p>
      <p><strong>52K LOC</strong> zero-dependency local control plane coordinating Claude Code, Codex, Gemini, and TOML-configured local agents.</p>
      <ul>
        <li><strong>Orchestration:</strong> Complexity-scored routing, cheap read-only delegation, 4-tool stdio MCP server, <code>&lt;15ms</code> skill matching, reversible SHA-256 profiles.</li>
        <li><strong>Deterministic Gates:</strong> Diff-only secret scan, test-deletion guard, <code>git patch-id</code> receipts, opposite-vendor review blocking stale approvals, 7 SQLite circuit breakers.</li>
        <li><strong>Observed Ledger:</strong> 57 pre-review stops in 320 runs; 83 labeled defects in 316 cross-vendor reviews; 6-cell Linux/macOS CI + offline wheel checks.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Endlesscrazz/MED-MIR">Med-MIR</a> · Serverless Medical Image Retrieval</h3>
      <p>
        <a href="https://med-mir.vercel.app/"><img src="https://img.shields.io/badge/Live_App-Vercel-000000?style=flat-square&logo=vercel" alt="Live App" /></a>
        <img src="https://img.shields.io/badge/ONNX_Web-INT8_Quantized-2563EB?style=flat-square" alt="ONNX INT8" />
        <img src="https://img.shields.io/badge/Recall@10-91.1%25_Strict-059669?style=flat-square" alt="91.1% Recall" />
      </p>
      <p>Browser-side multimodal medical image search over 512-dim <strong>BiomedCLIP</strong> embeddings on NIH ChestX-ray14 with <strong>zero cloud GPU hosting</strong>.</p>
      <ul>
        <li><strong>Graph-Level Fix:</strong> Diagnosed ONNX dynamic-shape export failures to unlock INT8 dynamic quantization.</li>
        <li><strong>Compression &amp; Speed:</strong> Cut model size <strong>65%</strong> (<code>747MB -&gt; 260MB</code>) and sped inference <strong>2.6x</strong> (<code>49ms -&gt; 18ms</code>) at <code>0.99</code> cosine fidelity in Web Workers.</li>
        <li><strong>Loader:</strong> Custom binary embedding stream loader for fast client-side vector search.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Endlesscrazz/Startup-Compass">Startup Compass</a> · Civic Resource Navigator</h3>
      <p>
        <a href="https://startup-compass-one.vercel.app/"><img src="https://img.shields.io/badge/Live_App-Vercel-000000?style=flat-square&logo=vercel" alt="Live App" /></a>
        <img src="https://img.shields.io/badge/Latency-843ms_p50-4F46E5?style=flat-square" alt="843ms p50" />
        <img src="https://img.shields.io/badge/Geo_Accuracy-100%25_(6/6_Personas)-059669?style=flat-square" alt="100% Geo" />
      </p>
      <p>Live semantic matching engine for Utah founders over <strong>211 civic and funding programs</strong> (zero databases, zero cold-start API calls).</p>
      <ul>
        <li><strong>Semantic Ranking:</strong> Gemini 3072-dim embeddings + sub-millisecond <code>Float32Array</code> cosine ranking + Groq explanations.</li>
        <li><strong>Hard Eligibility:</strong> Built a two-pass rank-then-exclude filter enforcing hard county eligibility instead of soft score penalties.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Endlesscrazz/Airflow-rate-prediction">Thermal IR Airflow ML Pipeline</a> · UofU Research</h3>
      <p>
        <img src="https://img.shields.io/badge/PyTorch-CNN--LSTM-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
        <img src="https://img.shields.io/badge/Test_R%C2%B2-0.86--0.89-059669?style=flat-square" alt="R2 0.86-0.89" />
        <img src="https://img.shields.io/badge/Data-100GB+_Video-1F2937?style=flat-square" alt="100GB+ Video" />
      </p>
      <p>Physics-informed computer vision and airflow regression pipeline on <strong>SLURM HPC</strong> with <strong>MLflow</strong> and <strong>100+ Optuna trials</strong>.</p>
      <ul>
        <li><strong>Leakage Rigor:</strong> Caught a <code>+0.30 R²</code> session-level data leakage bug via <code>StratifiedGroupKFold</code> (video ID grouping) and per-fold scaler serialization.</li>
        <li><strong>Automated Data Prep:</strong> 5-stage CV pipeline (Theil-Sen, Z-score heat maps, SAM ViT-B, OBB) turning <code>100GB+</code> IR video into <code>7K+</code> samples with zero manual labeling.</li>
      </ul>
    </td>
  </tr>
</table>

> **Also on GitHub:** [Clinical-Triage-Agent](https://github.com/Endlesscrazz/Clinical-Triage-Agent) (evaluation-first clinical discharge extraction) · [Context-Bridge](https://github.com/Endlesscrazz/Context-Bridge) (local MCP session continuity server)

---

## Experience Timeline

| Period | Role & Company | Key Shipped Systems |
|---|---|---|
| **Jul 2026 – Present** | **AI Engineer** · Energy4Life *(Salt Lake City, UT)* | Production hybrid RAG on Azure (`Postgres + pgvector`, rerank, calibrated abstention, eval-gated CI); consent-bound long-term memory service (`617ms` staging recall vs `800ms` gate); verbatim-provenance nightly LLM pipeline; default-deny OAuth 2.1/OIDC access layer; staged Azure Container Apps rollout (`~45s` rollback). |
| **Mar 2025 – Jan 2026** | **ML / Research Engineer** · University of Utah *(Salt Lake City, UT)* | CNN-LSTM thermal IR regression (`R² 0.86–0.89` across 3 materials); 5-stage automated CV pipeline (`100GB+` video -> `7K+` samples); async Python inference backend cutting UI latency from `5s` to `30ms`. |
| **Jun 2022 – Jul 2024** | **Software Engineer** · LTIMindtree *(Mumbai, India)* | Java Spring Boot microservices for Visa/Mastercard FPAN-to-DPAN card tokenization with strict ACID guarantees across millions of daily transactions; contributed to Apache Kafka latency reduction (`20s -> 1s`); SonarQube CI/CD gates across `10+` microservices (zero P0 regressions). |

---

## Core Tech Stack

<p>
  <strong>LLM &amp; Agents:</strong><br/>
  <img src="https://img.shields.io/badge/RAG_&_Hybrid_Search-111827?style=flat-square" alt="RAG" />
  <img src="https://img.shields.io/badge/Multi--Agent_Systems-111827?style=flat-square" alt="Multi-Agent" />
  <img src="https://img.shields.io/badge/Model_Context_Protocol_(MCP)-0F766E?style=flat-square" alt="MCP" />
  <img src="https://img.shields.io/badge/Eval--Gated_CI-111827?style=flat-square" alt="Eval CI" />
  <img src="https://img.shields.io/badge/Long--Term_Memory-111827?style=flat-square" alt="Memory" />
</p>
<p>
  <strong>Languages &amp; Backend:</strong><br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
  <img src="https://img.shields.io/badge/PostgreSQL_(pgvector)-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="Postgres" />
  <img src="https://img.shields.io/badge/SQLite_WAL-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
</p>
<p>
  <strong>ML, Inference &amp; Cloud:</strong><br/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX" />
  <img src="https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

---

## Focus & Interests

I focus on **Applied AI Engineering**, **Forward Deployed Engineering**, and **AI-Native Backend Systems** — especially where LLM systems meet strict reliability, latency, access control, and measurable user outcomes.
