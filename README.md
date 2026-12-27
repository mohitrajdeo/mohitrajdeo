<div align="center">

# Mohit Raj Deo
### **Founding Systems Engineer | Low-Latency Runtimes & Kernel Virtualization**
**Judge0-compatible grading backend • Real databases • Isolated labs for coding education**

<p align="center">
  <a href="https://mohitrajdeo.in"><img src="https://img.shields.io/badge/🌐_Portfolio-mohitrajdeo.in-00f0ff?style=for-the-badge&logoColor=black" alt="Portfolio" /></a>
  <a href="https://nephis.theeducode.com"><img src="https://img.shields.io/badge/⚡_NEPHIS-nephis.theeducode.com-3b82f6?style=for-the-badge&logoColor=white" alt="NEPHIS" /></a>
  <a href="https://eschaton.theeducode.com/proof"><img src="https://img.shields.io/badge/✅_Live_Evidence-10%2F10_selfcheck-10b981?style=for-the-badge&logoColor=white" alt="Proof" /></a>
  <a href="https://eschaton.theeducode.com/trial"><img src="https://img.shields.io/badge/🔑_Scoped_Trial_Key-500_CR-f59e0b?style=for-the-badge&logoColor=white" alt="Trial key" /></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohitrajdeo/"><img src="https://img.shields.io/badge/LinkedIn-Mohit_Raj_Deo-0077b5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://dev.to/mohitrajdeo"><img src="https://img.shields.io/badge/Dev.to-mohitrajdeo-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:mohit@mohitrajdeo.in"><img src="https://img.shields.io/badge/Email-mohit@mohitrajdeo.in-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Patent_Published-%23202511089783-f59e0b?style=flat-square&logo=google-scholar&logoColor=white" alt="Patent" />
</p>

---

</div>

## 📌 Executive Summary

I build the backend that runs coding labs. **NEPHIS** is a self-hostable execution
substrate: a Judge0-compatible grading API, real databases, and isolated
full-stack labs. Existing Judge0 clients change one URL and keep their frontend
and scoring logic.

I publish raw evidence instead of speedup numbers. The current live selfcheck is
**10/10 green** on real public endpoints, with the caveats written next to the
numbers: [eschaton.theeducode.com/proof](https://eschaton.theeducode.com/proof).

* 🌐 **Portfolio:** [mohitrajdeo.in](https://mohitrajdeo.in)
* ⚡ **Platform:** [nephis.theeducode.com](https://nephis.theeducode.com)
* 🏢 **Role:** Founding Systems Engineer & Creator of NEPHIS at TheEduCode
* 🏛️ **Patent:** Application No. **202511089783** — AI-Powered Real-Time System Monitoring and Optimization Platform

---

## ⚡ The Three Engines

### Eschaton — grading
Judge0-compatible `/v1/submissions` API. Verified C, C++, Java, Python and
JavaScript execution, Valgrind/ASan suites, preflight verdicts and per-test-case
results. Judge0-shaped responses with real stdout and status codes.
→ [quickstart](https://eschaton.theeducode.com/docs) · [proof](https://eschaton.theeducode.com/proof)

### Thanaton — isolated labs
Firecracker-based microVM control plane. Per-student Linux environments with a
live preview and attached database. **Design-partner preview**, not a generally
available hosted tier.

### Mnemon-DB — database branches
PostgreSQL 16 with XFS reflink branching and WAL workflows. Diagnostic datasets
are clearly labelled **sample data**; fresh dedicated datasets are a paid option.

---

## ✅ What is verified

| Capability | Evidence |
|---|---|
| C, C++, Java, Python, JavaScript | HTTP 200, correct stdout, `status_id: 3` |
| Judge0 drop-in | `POST /v1/submissions?wait=true` → Judge0-shaped JSON |
| Preflight + 50-case batch | HTTP 200 with real verdicts |
| Valgrind / ASan | `suite=Complexity`, real instruction counts |
| Databases | PG16, MySQL, MongoDB, Redis, SQLite, Qdrant |
| Full 10-question selfcheck | 10/10 with caveats — [proof](https://eschaton.theeducode.com/proof) |

**On numbers:** latency and throughput depend on workload and infrastructure.
No fixed figure is published as a hosted-service claim. Older local-server
experiments were measured on a VM under controlled conditions and remain valid
records of that work; they are not claims about the current hosted tier. Measure
on your own workload and request raw p50/p95.

---

## 🏛️ Patent & systems research

**Patent #202511089783** — AI-Powered Real-Time System Monitoring and Optimization
Platform (Indian Patent Office, published). OS-level telemetry with Isolation
Forest for anomaly detection and KNN for workload classification. Figures in the
patent disclosure are research observations under the tested workload, not
hosted-service guarantees.

**Judge0 Production AWS edition** —
[nephis-runtime/judge0-production-aws](https://github.com/nephis-runtime/judge0-production-aws):
custom runtime images with JDBC connectors, EC2 Auto Scaling workers and Redis
queue decoupling. Serves as the production reference for the grading API.

---

## 📦 Public Proof Repositories & Systems

| Repository / System | Focus | Link / Verified Scope |
|---|---|---|
| **Nephis MCP Server** | 95 enabled MCP tools (`npx -y nephis-mcp-server`) for microVMs & DB branching; unverified capabilities gated fail-closed | [nephis-runtime/nephis-mcp-server](https://github.com/nephis-runtime/nephis-mcp-server) |
| **Nephis Benchmark Harness** | Reproducible N=1..30 kernel-probed compute & DB branch harnesses | [nephis-runtime/nephis-benchmark-harness](https://github.com/nephis-runtime/nephis-benchmark-harness) |
| **Judge0 Production AWS** | Auto-scaling Judge0 cluster with JDBC runtime layers & Redis queue | [nephis-runtime/judge0-production-aws](https://github.com/nephis-runtime/judge0-production-aws) |
| **COURSE / AI Pipelines** | 4-provider LLM factory, 0ms AST syntax gate, 442 tests, QLoRA/GraphRAG tooling | Verified pipeline & evaluation suites |
| **Sentinel (Brain20)** | Closed-loop self-healing reliability engine & fault-injection harness | 10/10 fault scenarios, 36 tests (project-level) |

---

## 🌍 Open Source (DevOps / Cloud / DB / Networking / Systems)

* **150+ Pull Requests** & verified bug reports across production infrastructure repos (live count on GitHub)
* **Merged:** [pgvector/pgvector#1108](https://github.com/pgvector/pgvector/pull/1108) (Alpine/musl JIT crash fix)
* **Recent verified PRs:** [grafana/tempo#8715](https://github.com/grafana/tempo/pull/8715) · [grafana/alloy#8090](https://github.com/grafana/alloy/pull/8090) · [lxml/lxml#688](https://github.com/lxml/lxml/pull/688) · [lxml/lxml#689](https://github.com/lxml/lxml/pull/689)
* **Recent verified bug reports:** `curl/curl` · `haproxy/haproxy` · `earthly/earthly` · `jmoiron/sqlx` · `dtolnay/thiserror` · `biomejs/biome` · `sxyazi/yazi` · `vitest-dev/vitest`

---

## 🛠️ Technical arsenal

| Area | Stack |
|---|---|
| Execution & runtimes | Go, Linux KVM, Firecracker, Docker, cgroups v2, eBPF |
| Core languages | Go, Rust, C/C++, Python, TypeScript, SQL, Bash |
| Storage & databases | PostgreSQL 16, XFS CoW reflink, pgvector, Redis, Parquet/Arrow |
| Cloud & delivery | AWS EC2, Auto Scaling, Redis, GitHub Actions CI/CD |
| AI & agent tooling | Model Context Protocol, complexity profiling, Isolation Forest, KNN |

---

## 🤝 Connect & inquiries

For pilots, integrations or a scoped trial key:
[mohit@mohitrajdeo.in](mailto:mohit@mohitrajdeo.in)

<p align="left">
  <a href="https://mohitrajdeo.in" target="_blank"><img src="https://img.shields.io/badge/Portfolio-00F0FF?style=for-the-badge&logo=google-chrome&logoColor=black" alt="Portfolio" /></a>
  <a href="https://nephis.theeducode.com" target="_blank"><img src="https://img.shields.io/badge/NEPHIS-3B82F6?style=for-the-badge&logoColor=white" alt="NEPHIS" /></a>
  <a href="https://eschaton.theeducode.com/proof" target="_blank"><img src="https://img.shields.io/badge/Proof-10B981?style=for-the-badge&logoColor=white" alt="Proof" /></a>
  <a href="https://eschaton.theeducode.com/trial" target="_blank"><img src="https://img.shields.io/badge/Trial_Key-F59E0B?style=for-the-badge&logoColor=white" alt="Trial key" /></a>
  <a href="https://www.linkedin.com/in/mohitrajdeo/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://dev.to/mohitrajdeo" target="_blank"><img src="https://img.shields.io/badge/Dev.to-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white" alt="Dev.to" /></a>
</p>

<div align="center">
  <sub>Mohit Raj Deo · Creator of NEPHIS · Published patent 202511089783</sub>
</div>
