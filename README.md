### Local-First, Zero-Dependency Tooling for Reliable AI Agents

CTO & AI builder focused on deterministic, auditable, pure-Python infrastructure for coding agents (Claude Code, Codex, Cursor) and production LLM workflows.

---

### Core Open-Source Suite (MIT · Python 3.10+ · Zero Core Dependencies)

| Project | What it solves | Install & Highlights |
| :--- | :--- | :--- |
| **[MnemoCore](https://github.com/RobinALG87/MnemoCore-Persistent-Cognitive-Ai-Memory)** | Local-first bitemporal SQLite memory engine & stdio MCP server | `pip install mnemocore` — Single SQLite file, FTS5 + BinaryHDV hybrid recall, prompt-cache-stable context compilation, OWASP ASI06 provenance quarantine & cryptographic erasure, **read-only-by-default** `mnemocore-mcp`, [live HF Space demo](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) |
| **[agent-firewall](https://github.com/RobinALG87/agent-firewall)** | Deterministic stdio MCP security proxy & fail-closed tool boundary | `pip install --pre agent-firewall-core` — SHA-256 tool pinning (`mcp-tools.lock.json` + `launch_sha256`), SQLite WAL durable taint tracking across reconnects, secret scrubbing, hash-chained audit journal, isolated offline GitHub Action (`python -I -S`) |
| **[agent-evidence](https://github.com/RobinALG87/agent-evidence)** | Deterministic trace verification, claim grounding & fail-closed release gate | `pip install agent-evidence-core` — CLI, Python API, MCP server, GitHub Action, cryptographic **in-toto DSSE** attestations (Ed25519 / HMAC-SHA256), SARIF 2.1.0 output (`--format sarif`) |

> **Why zero dependencies & local-first?** Coding agents and CI pipelines need deterministic tests, auditable state, and fail-closed security boundaries without spinning up Docker, vector clusters, or external daemons.

---

### How the Stack Fits Together

```text
  [1. Memory]               [2. Runtime Boundary]          [3. Verification & Gate]
   MnemoCore       --->       agent-firewall       --->        agent-evidence
  Bitemporal SQLite          SHA-256 tool pinning             Trace & claim grounding
  & read-only MCP            Durable taint & scrubbing        in-toto DSSE + SARIF gate
```

- **Memory (`MnemoCore`)** keeps agent context deterministic, provenance-tagged, and local-first in a single SQLite file.
- **Boundary (`agent-firewall`)** sits in front of local stdio MCP servers to pin tool definitions, track taint durably, scrub secrets, and emit hash-chained traces.
- **Verification (`agent-evidence`)** verifies those traces against policies and baselines, signs attestations, and enforces fail-closed release gates in CI.

---

### Links
- **PyPI:** [`mnemocore`](https://pypi.org/project/mnemocore/) · [`agent-firewall-core`](https://pypi.org/project/agent-firewall-core/) · [`agent-evidence-core`](https://pypi.org/project/agent-evidence-core/)
- **Hugging Face:** [`Granis87/MnemoCore-Demo`](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) · [`Granis87/MnemoCore`](https://huggingface.co/Granis87/MnemoCore) · [`Granis87/agent-firewall`](https://huggingface.co/Granis87/agent-firewall) · [`Granis87/agent-evidence`](https://huggingface.co/Granis87/agent-evidence)