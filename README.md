<div align="center">

# Mohit Raj Deo
### **Systems & Infrastructure Engineer | Creator of NEPHIS**
**Linux · PostgreSQL · Docker · AWS · Judge0-compatible code execution**

<p align="center">
  <a href="https://www.mohitrajdeo.in"><img src="https://img.shields.io/badge/Portfolio-mohitrajdeo.in-00f0ff?style=for-the-badge&logoColor=black" alt="Portfolio" /></a>
  <a href="https://nephis.theeducode.com"><img src="https://img.shields.io/badge/NEPHIS-nephis.theeducode.com-3b82f6?style=for-the-badge&logoColor=white" alt="NEPHIS" /></a>
  <a href="https://eschaton.theeducode.com/proof"><img src="https://img.shields.io/badge/Live_Evidence-10%2F10_selfcheck-10b981?style=for-the-badge&logoColor=white" alt="Proof" /></a>
  <a href="https://eschaton.theeducode.com/trial"><img src="https://img.shields.io/badge/Scoped_Trial-500_CR-f59e0b?style=for-the-badge&logoColor=white" alt="Trial key" /></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohitrajdeo/"><img src="https://img.shields.io/badge/LinkedIn-Mohit_Raj_Deo-0077b5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://dev.to/mohitrajdeo"><img src="https://img.shields.io/badge/Dev.to-mohitrajdeo-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:mohit@mohitrajdeo.in"><img src="https://img.shields.io/badge/Email-mohit@mohitrajdeo.in-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Patent_Published-%23202511089783-f59e0b?style=flat-square&logo=google-scholar&logoColor=white" alt="Patent" />
</p>

---

</div>

## Overview

I build and operate backend execution infrastructure — grading APIs, databases,
and isolated lab environments. **NEPHIS** is a self-hostable execution substrate
with a Judge0-compatible `/v1/submissions` API, real databases, and isolated
full-stack labs. Existing Judge0 clients swap one URL and keep their frontend
and scoring logic.

I publish raw evidence instead of speedup multipliers. The current live
selfcheck is **10/10** on real public endpoints, with caveats written next to
the results: [eschaton.theeducode.com/proof](https://eschaton.theeducode.com/proof).

* **Portfolio:** [www.mohitrajdeo.in](https://www.mohitrajdeo.in)
* **Platform:** [nephis.theeducode.com](https://nephis.theeducode.com)
* **Role:** Systems Engineer & Creator of NEPHIS at TheEduCode (`EDUNIKETAN PRIVATE LIMITED`)
* **Education:** B.Tech CSE, Lovely Professional University (Punjab)
* **Patent:** Indian Patent Office Application No. **202511089783** (*AI-Powered Real-Time System Monitoring and Optimization Platform*, published Oct 2025)

---

## Core Architecture (NEPHIS)

| Engine | Role | Status / Evidence |
|---|---|---|
| **Eschaton** | Judge0-compatible `/v1/submissions` grading API (C, C++, Java, Python, JS; Valgrind/ASan suites; preflight & batch verdicts) | Live — [docs](https://eschaton.theeducode.com/docs) · [proof](https://eschaton.theeducode.com/proof) |
| **Thanaton** | Firecracker microVM control plane for per-student isolated Linux environments with live preview and attached DB | **Design-partner preview** (not GA) |
| **Mnemon-DB** | PostgreSQL 16 with XFS reflink branching and WAL workflows | Diagnostic datasets labelled **sample data**; dedicated datasets paid |

**On numbers:** latency and throughput depend on workload and infrastructure.
No fixed figure is published as a hosted-service claim. Older VM experiments are
historical records of those controlled setups, not hosted-tier guarantees.
Measure on your own workload and request raw p50/p95.

---

## Public Repositories

| Repository | Stack | Scope |
|---|---|---|
| [nephis-runtime/judge0-production-aws](https://github.com/nephis-runtime/judge0-production-aws) | AWS EC2, Docker, Redis, PostgreSQL, Ruby, Python, Shell | Production reference for Judge0-compatible grading with JDBC/SQL sandboxes & auto-scaling workers |
| [nephis-runtime/nephis-benchmark-harness](https://github.com/nephis-runtime/nephis-benchmark-harness) | Python, Apache 2.0 | Reproducible benchmark suite comparing Eschaton vs. official Judge0 CE |
| [nephis-runtime/nephis-mcp-server](https://github.com/nephis-runtime/nephis-mcp-server) | Python, MCP | MCP server & SDKs (`95` enabled tools; unverified capabilities gated fail-closed) |
| [mohitrajdeo/tomato-live](https://github.com/mohitrajdeo/tomato-live) | TypeScript, Fastify, PostgreSQL, Redis, Caddy, Docker | Real-time dispatch backend with SSE tracking, HMAC payment verification & compose setup |
| [mohitrajdeo/algions-cloud-ecommerce-platform](https://github.com/mohitrajdeo/algions-cloud-ecommerce-platform) | Docker, Nginx, GitHub Actions, Node.js | Containerized cloud deployment & CI/CD pipeline with technical report |
| [mohitrajdeo/saga-engine](https://github.com/mohitrajdeo/saga-engine) | Python | 5-tier cognitive memory + 7-stage multi-agent orchestration engine |

---

## Open Source Contributions

### Merged
* **[pgvector/pgvector#1108](https://github.com/pgvector/pgvector/pull/1108)** — Guard `target_clones` with `__GLIBC__` instead of `__gnu_linux__` (fixes Alpine/musl build/JIT crash; merged Dec 2026)
* **[argoproj/argo-cd#31981](https://github.com/argoproj/argo-cd/pull/31981)** — Add accessible names to notification subscription buttons in Argo CD UI (merged Dec 2026)

### Open (under review)
* [grafana/tempo#8715](https://github.com/grafana/tempo/pull/8715) · [grafana/alloy#8090](https://github.com/grafana/alloy/pull/8090) · [lxml/lxml#688](https://github.com/lxml/lxml/pull/688) · [lxml/lxml#689](https://github.com/lxml/lxml/pull/689)

### Reported bugs
* Filed reproducible issues across `curl/curl`, `haproxy/haproxy`, `earthly/earthly`, `jmoiron/sqlx`, `dtolnay/thiserror`, `biomejs/biome`, `sxyazi/yazi`, and `vitest-dev/vitest`

---

## Verified Capabilities

| Capability | Evidence |
|---|---|
| C, C++, Java, Python, JavaScript | HTTP 200, correct stdout, `status_id: 3` |
| Judge0 drop-in | `POST /v1/submissions?wait=true` → Judge0-shaped JSON |
| Preflight + 50-case batch | HTTP 200 with real verdicts |
| Valgrind / ASan | `suite=Complexity`, real instruction counts |
| Databases | PG16, MySQL, MongoDB, Redis, SQLite, Qdrant |
| Full 10-question selfcheck | 10/10 with caveats — [proof](https://eschaton.theeducode.com/proof) |

---

## Patent

**Patent #202511089783** — *AI-Powered Real-Time System Monitoring and Optimization Platform* (Indian Patent Office, published Oct 2025). OS-level telemetry with Isolation Forest for anomaly detection and KNN for workload classification. Figures in the disclosure are research observations under the tested workload, not hosted-service guarantees.

---

## Technical Stack

| Area | Tools |
|---|---|
| Runtimes & isolation | Linux, Docker, Firecracker / KVM, cgroups v2, eBPF |
| Languages | Go, Python, C/C++, Rust, TypeScript, SQL, Bash |
| Databases & storage | PostgreSQL 16, XFS CoW reflink, pgvector, Redis, SQLite, MongoDB, Qdrant |
| Cloud & ops | AWS EC2, Auto Scaling, Nginx, Caddy, GitHub Actions CI/CD |
| Observability & tooling | Valgrind, ASan, Model Context Protocol (MCP), Isolation Forest, KNN |

---

## Connect

For infrastructure / systems engineering roles, pilots, or a scoped trial key: **[mohit@mohitrajdeo.in](mailto:mohit@mohitrajdeo.in)**

<p align="left">
  <a href="https://www.mohitrajdeo.in" target="_blank"><img src="https://img.shields.io/badge/Portfolio-00F0FF?style=for-the-badge&logo=google-chrome&logoColor=black" alt="Portfolio" /></a>
  <a href="https://nephis.theeducode.com" target="_blank"><img src="https://img.shields.io/badge/NEPHIS-3B82F6?style=for-the-badge&logoColor=white" alt="NEPHIS" /></a>
  <a href="https://eschaton.theeducode.com/proof" target="_blank"><img src="https://img.shields.io/badge/Proof-10B981?style=for-the-badge&logoColor=white" alt="Proof" /></a>
  <a href="https://eschaton.theeducode.com/trial" target="_blank"><img src="https://img.shields.io/badge/Trial_Key-F59E0B?style=for-the-badge&logoColor=white" alt="Trial key" /></a>
  <a href="https://www.linkedin.com/in/mohitrajdeo/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://dev.to/mohitrajdeo" target="_blank"><img src="https://img.shields.io/badge/Dev.to-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white" alt="Dev.to" /></a>
</p>

<div align="center">
  <sub>Mohit Raj Deo · Systems & Infrastructure Engineer · Creator of NEPHIS · Patent #202511089783</sub>
</div>
