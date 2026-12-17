### Local-First, Zero-Dependency Tooling for Reliable AI Agents

CTO & AI builder focused on deterministic, auditable, pure-Python infrastructure for coding agents (Claude Code, Codex, Cursor) and production LLM workflows.

---

### Core Open-Source Suite (MIT · Python 3.10+ · Zero Core Dependencies)

| Project | What it solves | Highlights |
| :--- | :--- | :--- |
| **[MnemoCore](https://github.com/RobinALG87/MnemoCore-Persistent-Cognitive-Ai-Memory)** | Local-first bitemporal SQLite memory engine & stdio MCP server (`pip install mnemocore`) | Single SQLite file, FTS5 + BinaryHDV hybrid recall, prompt-cache-stable context compilation, OWASP ASI06 provenance quarantine & cryptographic erasure, **read-only-by-default** `mnemocore-mcp`, [live HF Space demo](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) |
| **[agent-evidence](https://github.com/RobinALG87/agent-evidence)** | Deterministic trace verification, claim grounding & fail-closed release gate for AI agents | CLI, Python API, MCP server, GitHub Action, cryptographic **in-toto DSSE** attestations, zero runtime dependencies |

> **Why zero dependencies & local-first?** Coding agents and CI pipelines need deterministic tests, auditable state, and fail-closed security boundaries without spinning up Docker, vector clusters, or external daemons.

---

### Upstream Open-Source Contributions

Active contributor across AI agent, MCP, and Python infrastructure projects (26+ merged upstream PRs across 9 OSI-licensed repositories), including:
- **`trustgraph-ai/trustgraph`** — 14+ merged fixes across streaming structured outputs (Claude/VertexAI), cross-tenant FTS5/Cassandra isolation, Qdrant prefix deletion, WebSocket/client reliability, and provenance preservation
- **`OpenHands/software-agent-sdk`**, **`chigwell/telegram-mcp`**, **`mem0ai/mem0`**, **`hapifhir`**, **`openmrs`**, **`medplum`**, **`openemr`**

---

### Links
- **PyPI:** [`mnemocore`](https://pypi.org/project/mnemocore/) · [`agent-evidence-core`](https://pypi.org/project/agent-evidence-core/)
- **Hugging Face:** [`Granis87/MnemoCore-Demo`](https://huggingface.co/spaces/Granis87/MnemoCore-Demo) · [`Granis87/MnemoCore`](https://huggingface.co/Granis87/MnemoCore)