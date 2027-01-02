### Deterministic, Verifiable Infrastructure for Autonomous AI Agents

Chief Technology Officer working within the **healthtech** sector, focusing on **local-first, zero-dependency, and auditable Python systems** for autonomous coding agents and regulated AI workflows.

- **148 merged external PRs** across **16 OSI-licensed repositories** (`trustgraph-ai/trustgraph`: 64, `pierridotite/mobile-agent-testers`: 35, `rlaope/oh-my-hermes`: 21, `study8677/repobrain`: 8, `sl4m3/memroi`: 4, `hapifhir`: 3, `openmrs`: 2, `OpenHands`: 2, `gptme`: 2, plus `mem0`, `medplum`, `openemr`, `paperclip`, `telegram-mcp`, `mcp-memory-service`, `PraisonAI`).
- **5 published open-source packages** on PyPI + GitHub (**~3,771 PyPI downloads / 30d** across the suite, `2,085` on `mnemocore` alone), all with green CI and Private Vulnerability Reporting enabled.

---

### Core Open-Source Suite

| Project | License | Focus | Distribution & Core Mechanisms |
| :--- | :--- | :--- | :--- |
| **[MnemoCore](https://github.com/RobinALG87/MnemoCore-Persistent-Cognitive-Ai-Memory)** | MIT | Bitemporal persistent memory & provenance isolation | `pip install mnemocore` (`v9.0.0`) — Unified local SQLite engine (`~/.mnemocore/memory.db`), zero runtime deps, shipped plugins for Claude Code, Codex, Cursor & Gemini CLI, hybrid FTS5 + BinaryHDV retrieval, `doctor`, `repair`, `adopt`, `session-brief`, `suggest-update`, focused `memory_get(query=...)`, **6/6** ABA bench, read-only stdio MCP server, [HF Space demo](https://huggingface.co/spaces/Granis87/MnemoCore-Demo). Independent [MemROI `v9-season1`](https://huggingface.co/spaces/memroi/memroi-leaderboard) (`v8.4.0` measured, `24` probes / `5` repeats): **52.65** **`#1/17` `k=1`**, **`#2/15` memory arms `k=10`**, **108.6/110** judged (`#1/15` memory arms), **101.6/110** literal, `0` tool errors / `0` clamps, `$0` build cost. |
| **[agent-firewall](https://github.com/RobinALG87/agent-firewall)** | MIT | Deterministic runtime MCP security boundary | `pip install agent-firewall-core` (`v1.0.0`) — Zero-dep local stdio MCP proxy with SHA-256 tool pinning, durable SQLite WAL taint tracking, secret scrubbing, and hash-chained audit logs |
| **[agent-evidence](https://github.com/RobinALG87/agent-evidence)** | MIT | Trace verification, claim grounding & release gating | `pip install agent-evidence-core` (`v1.0.2`) — Zero-dep fail-closed trace verification, **in-toto DSSE** attestations, SARIF 2.1.0 reporting, CLI, Python API, MCP server & GitHub Action |
| **[theoremgate](https://github.com/RobinALG87/theoremgate)** | MIT | Human + AI engineering coordination & verification | `pip install theoremgate` (`0.5.0b3`) — Self-hosted MCP + HTTP + CLI coordination and independent verification with optional read-only MnemoCore adapter, [HF Space](https://huggingface.co/spaces/Granis87/theoremgate) |
| **[pq-sentinel](https://github.com/RobinALG87/pq-sentinel)** | Apache-2.0 | Post-quantum / hybrid security research suite | `pip install --pre pqenv` (`0.3.0b4`, *beta, not externally audited*) — ML-KEM/ML-DSA hybrid envelopes (`PQEV1`/`PQEV2`), Argon2id key vault, CycloneDX 1.6 CBOM scanner, SSRF-safe TLS probe, Tamarin symbolic models |

---

### System Architecture

```text
  [1. Memory Layer]          [2. Runtime MCP Boundary]       [3. Verification & Gate]
      MnemoCore       --->         agent-firewall       --->       agent-evidence
  Bitemporal SQLite           SHA-256 tool & launch pins       Trace & claim grounding
  & provenance control        Durable taint & scrubbing        in-toto DSSE + SARIF gate
                                         |
                         [4. Coordination & PQC Research]
                          theoremgate  +  pq-sentinel
```

---

### MnemoCore in Action (The ABA Bug Demo)

<p align="center">
  <img src="https://raw.githubusercontent.com/RobinALG87/MnemoCore-Persistent-Cognitive-Ai-Memory/main/docs/assets/aba_demo.gif" alt="MnemoCore ABA Bug Demo" width="760" />
</p>

---

### Links & Profiles
- **LinkedIn:** [linkedin.com/in/robingranberg1](https://www.linkedin.com/in/robingranberg1)
- **PyPI:** [`mnemocore`](https://pypi.org/project/mnemocore/) · [`agent-firewall-core`](https://pypi.org/project/agent-firewall-core/) · [`agent-evidence-core`](https://pypi.org/project/agent-evidence-core/) · [`theoremgate`](https://pypi.org/project/theoremgate/) · [`pqenv`](https://pypi.org/project/pqenv/)
- **Official MCP Registry:** `io.github.RobinALG87/mnemocore-mcp` (`v9.0.0`) · `io.github.RobinALG87/agent-evidence-mcp` (`v1.0.2`)
- **Hugging Face:** [`Granis87/MnemoCore-Demo`](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) · [`Granis87/agent-memory-security-eval`](https://huggingface.co/datasets/Granis87/agent-memory-security-eval) · [`Granis87/MnemoCore`](https://huggingface.co/Granis87/MnemoCore) · [`Granis87/theoremgate`](https://huggingface.co/spaces/Granis87/theoremgate)
