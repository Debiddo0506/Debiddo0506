### Hi, I'm Debiddo0506

I build developer tools for **AI coding agents**, **deterministic verification**, and **technical literature workflows**, and actively contribute bug fixes and regression tests across Python, scientific/EDA, and AI infrastructure open-source projects.

---

### Featured Project

#### [**paper-library-kit (`plk`)**](https://github.com/Debiddo0506/paper-library-kit) — Zero-Hallucination Literature Knowledge Graph & MCP Server

[![Release](https://img.shields.io/github/v/release/Debiddo0506/paper-library-kit)](https://github.com/Debiddo0506/paper-library-kit/releases)
[![PyPI](https://img.shields.io/pypi/v/paper-library-kit.svg)](https://pypi.org/project/paper-library-kit/)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-Official-blue.svg)](https://registry.modelcontextprotocol.io/v0.1/servers?search=paper-library-kit)
[![Glama MCP Server](https://glama.ai/mcp/servers/Debiddo0506/paper-library-kit/badges/score.svg)](https://glama.ai/mcp/servers/Debiddo0506/paper-library-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Debiddo0506/paper-library-kit/blob/main/LICENSE)

Stops AI coding agents (**Claude Code, Cursor, Codex, Cline**) from inventing fake DOIs, misquoting numbers/units from PDFs, or burning tokens reading raw multi-column papers:

- **Live DOI Sanity Check (`plk verify`)**: Scans Markdown notes and verifies DOIs against Crossref.
- **Deterministic Verbatim Gate (`plk check`)**: Exact substring matching + number/unit adjacency checks (normalizing PDF ligatures, soft hyphens, and line-break hyphenation without fuzzy guesswork).
- **BibTeX & arXiv Importers**: `plk import-bib` and `plk ingest --arxiv` convert papers into paged Markdown + cropped figures.
- **Zero-Setup Demo & MCP Server**: Published on PyPI and Official MCP Registry (`io.github.Debiddo0506/paper-library-kit`):
  ```bash
  uvx --from "paper-library-kit[mcp]" plk mcp --demo
  ```
- **[Interactive 16-Paper Evolution Graph Demo](https://debiddo0506.github.io/paper-library-kit/)** · **[PyPI](https://pypi.org/project/paper-library-kit/)** · **[Glama](https://glama.ai/mcp/servers/Debiddo0506/paper-library-kit)**

---

### Open-Source Engineering Focus

- **AI Agent Tooling & MCP**: Retrieval verification, context-light document ingestion, and stdio MCP adapters.
- **Document & Data Pipelines**: PDF/EPUB/PPTX parsing edge cases, schema & query correctness, regression test suites.
- **EDA & Scientific Python**: KiCad / GDS / geometry verification and automated routing checks.

---

### Writing & Links

- **DEV Community**: [dev.to/debiddo0506](https://dev.to/debiddo0506)
- **Hashnode**: [debiddo0506.hashnode.dev](https://debiddo0506.hashnode.dev)
- **PyPI**: [pypi.org/project/paper-library-kit](https://pypi.org/project/paper-library-kit/)
