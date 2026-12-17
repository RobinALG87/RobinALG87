### Deterministic, Verifiable Infrastructure for Autonomous AI Agents

Chief Technology Officer working within the **healthtech** sector, focusing on **local-first, zero-dependency, and formally auditable Python systems** for autonomous coding agents and regulated AI workflows.

My open-source research and engineering work investigates three foundational failure modes in tool-using LLM agents — **memory provenance & temporal consistency**, **runtime MCP capability boundaries**, and **cryptographically verifiable execution traces** — implemented as minimal, deterministic, MIT-licensed reference libraries with zero external runtime dependencies.

---

### Core Open-Source Suite (MIT · Python 3.10+ · Zero Core Dependencies)

| Project | Research & Engineering Focus | Distribution & Core Mechanisms |
| :--- | :--- | :--- |
| **[MnemoCore](https://github.com/RobinALG87/MnemoCore-Persistent-Cognitive-Ai-Memory)** | Bitemporal persistent memory & provenance isolation | `pip install mnemocore` — Single-file SQLite engine, hybrid FTS5 + BinaryHDV retrieval, prompt-cache-stable context compilation, OWASP ASI06 provenance quarantine, cryptographic erasure, **read-only-by-default** stdio MCP server, [live HF Space demo](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) |
| **[agent-firewall](https://github.com/RobinALG87/agent-firewall)** | Deterministic runtime MCP security boundary | `pip install --pre agent-firewall-core` — Local stdio MCP proxy with SHA-256 tool-descriptor & launch pinning (`mcp-tools.lock.json`), ACID SQLite WAL durable taint tracking across reconnects, secret & Unicode control-character filtering, hash-chained audit journaling, isolated offline GitHub Action (`python -I -S`) |
| **[agent-evidence](https://github.com/RobinALG87/agent-evidence)** | Trace verification, claim grounding & release gating | `pip install agent-evidence-core` — Fail-closed trace verification against declarative policies & baselines, cryptographic **in-toto DSSE** attestations (Ed25519 / HMAC-SHA256), SARIF 2.1.0 reporting (`--format sarif`), CLI, Python API, MCP server & GitHub Action |

> **Design Principle:** Regulated environments and automated CI pipelines require reproducible execution, inspectable state, and fail-closed verification boundaries without opaque runtime graphs, external daemons, or non-deterministic cloud dependencies.

---

### System Architecture

```text
  [1. Memory Layer]          [2. Runtime MCP Boundary]       [3. Verification & Gate]
      MnemoCore       --->         agent-firewall       --->       agent-evidence
  Bitemporal SQLite           SHA-256 tool & launch pins       Trace & claim grounding
  & provenance control        Durable taint & scrubbing        in-toto DSSE + SARIF gate
```

- **Memory (`MnemoCore`)** maintains deterministic, provenance-tagged, bitemporal agent state in a single local SQLite database.
- **Boundary (`agent-firewall`)** mediates local stdio MCP traffic, pinning reviewed tool schemas, tracking untrusted data taint durably, and writing hash-chained execution logs.
- **Verification (`agent-evidence`)** evaluates execution traces against formal baselines and policies, issues cryptographic attestations, and enforces fail-closed release gates.

---

### Links & Profiles
- **LinkedIn:** [linkedin.com/in/robingranberg1](https://www.linkedin.com/in/robingranberg1)
- **PyPI:** [`mnemocore`](https://pypi.org/project/mnemocore/) · [`agent-firewall-core`](https://pypi.org/project/agent-firewall-core/) · [`agent-evidence-core`](https://pypi.org/project/agent-evidence-core/)
- **Hugging Face:** [`Granis87/MnemoCore-Demo`](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) · [`Granis87/MnemoCore`](https://huggingface.co/Granis87/MnemoCore) · [`Granis87/agent-firewall`](https://huggingface.co/Granis87/agent-firewall) · [`Granis87/agent-evidence`](https://huggingface.co/Granis87/agent-evidence)