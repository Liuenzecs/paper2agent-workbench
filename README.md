# Paper2Agent

**English** | [简体中文](README_zh.md)

[![CI](https://github.com/Liuenzecs/paper2agent-workbench/actions/workflows/verify.yml/badge.svg)](https://github.com/Liuenzecs/paper2agent-workbench/actions/workflows/verify.yml)
[![Release](https://img.shields.io/github/v/release/Liuenzecs/paper2agent-workbench)](https://github.com/Liuenzecs/paper2agent-workbench/releases/latest)
[![Python 3.11](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

Paper2Agent is a local-first open-source workbench bridging **literature reading** and **research code execution**. Through a local web interface or CLI, you can organize PDF papers, ask citation-grounded questions across papers, and convert existing scientific codebases into callable **MCP (Model Context Protocol)** tools.

## Architecture Overview

```mermaid
flowchart LR
    subgraph Paper["Paper Q&A Pipeline"]
        PDF["Local PDF Library"] --> Ret["Keyword + Remote Embedding Retrieval"]
        Ret --> QA["Citation-Grounded Q&A & Cross-Paper Comparison"]
        QA --> Exp["Markdown / JSON Export"]
    end

    subgraph Code["Code-to-MCP Pipeline"]
        Repo["Public GitHub Repo / Local Code"] --> Scan["Function Scanner & Contract Audit"]
        Scan --> Gen["MCP Server Generator (FastMCP)"]
        Gen --> Test["Real Tool Call Testing & Packaging"]
    end
```

## Key Features

- **Paper Library**: Import text-searchable PDFs, choose retrieval scopes, and isolate papers and Q&A records by workspace.
- **Citation-Grounded Q&A**: Combines keyword and remote embedding retrieval, verifies answers against conditions and citations, surfaces quoted passages with PDF page numbers, and supports cross-paper comparison, partial answers, and abstention when evidence is missing.
- **Flexible API Configuration**: Connects to OpenAI-compatible chat and embedding endpoints (configurable independently), with optional Windows user-scoped encrypted key storage.
- **Code-to-MCP Conversion**: Fetches public GitHub repositories or reads local directories, wraps typed Python functions as well as reviewed R and CLI entry points, runs live tool tests, and packages standalone MCP servers.
- **Reproducible Record Management**: Retains every Q&A session and tool invocation record, with Markdown and JSON export.

## Installation

### Requirements

- Windows x64
- Python 3.11
- Git (required when fetching public GitHub repositories)
- OpenAI-compatible chat and embedding API endpoints (required for paper Q&A)

### Download

Download `Paper2Agent-1.1.0.zip` from the [latest release](https://github.com/Liuenzecs/paper2agent-workbench/releases/latest) and extract it, or clone the repository:

```powershell
git clone https://github.com/Liuenzecs/paper2agent-workbench.git
cd paper2agent-workbench
```

### Install Dependencies

Open PowerShell in the project root directory and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer creates an isolated Python environment and installs locked dependencies. Internet access is required for first-time installation.

To specify a custom Python executable and environment directory:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Python "C:\Python311\python.exe" -EnvironmentDir "C:\P2A-env\workbench"
```

## Web Workbench

Double-click `Start-Web.cmd` to start the local server (`http://127.0.0.1:8765` opens automatically). Double-click `Stop-Web.cmd` to stop it.

### Configure APIs

Open **API Settings**, fill in your endpoint details, and save:

| Setting | Description |
| --- | --- |
| Chat API Base URL | HTTPS base URL of your OpenAI-compatible chat endpoint |
| Chat Model | Model identifier provided by the service |
| Embedding API Base URL | Base URL for embeddings (leave blank to reuse the Chat API base URL) |
| Embedding Model | Embedding model identifier |
| Chat / Embedding API Keys | API credentials for each service |

Q&A and embeddings are executed via your configured remote APIs; queries, retrieved chunks, and selected paper text are sent to those providers, who bill usage directly. API keys can be stored encrypted under the current Windows user account.

### Paper Q&A

1. Click **Import Papers** to add text-searchable PDFs.
2. Select target papers, enter your question, and choose the output language.
3. Inspect the answer, quoted source passages, and PDF page numbers, or export the session.

For cross-paper comparisons, check **Cite all selected papers**. Past sessions can be reopened from **Q&A History**.

### Code to MCP

1. Open **Code to MCP** and enter a public GitHub repository URL or a local directory path.
2. Scan candidate functions, select the target entries, and generate an MCP project.
3. Select a generated tool, supply JSON parameters, and execute a live test. Custom dependency environments can be set via **Python Path**.
4. Package the project via the CLI `code-package` command to run the generated `server.py` inside any compatible MCP client.

Python functions with explicit type annotations can be selected directly. NumPy arrays, DataFrames, file paths, async functions, and class methods use interface definitions bound to source hashes. R scripts and CLI tools use reviewed JSON entry contracts imported under **Interface Definitions**. See [docs/MCP_USAGE.md](docs/MCP_USAGE.md) for supported conversion scopes and contract schemas.

Generated projects preserve original function bindings, source checksums, and upstream licenses. A passing live MCP call does not by itself certify scientific equivalence—always compare full outputs against the original function under identical inputs.

## CLI Reference

Run commands from the project root via `paper.cmd`:

```powershell
.\paper.cmd --help
.\paper.cmd status
.\paper.cmd ingest "D:\Papers\paper.pdf" --title "Paper Title"
.\paper.cmd list
.\paper.cmd configure --api-base "https://api.provider.com/v1" --chat-model "CHAT_MODEL" --embedding-model "EMBEDDING_MODEL" --enter-keys --remember-keys
```

Replace placeholder paths, URLs, and model names with your own values. Keys are entered via masked interactive prompts.

| Command | Purpose |
| --- | --- |
| `ingest`, `list` | Import PDFs and list the paper library |
| `configure`, `status` | Configure APIs and inspect workspace status |
| `ask`, `history`, `export` | Run paper Q&A, browse history, and export results |
| `code-fetch`, `code-scan` | Fetch repositories and scan callable functions |
| `code-mcp`, `code-test`, `code-package` | Generate, test, and package MCP servers |
| `web` | Launch the local web workbench |

Run `paper.cmd <command> --help` for detailed flags. Full usage instructions are documented in [USAGE.md](USAGE.md).

## Workspaces & Data Isolation

Papers, API settings, caches, Q&A records, and generated MCP projects are stored in an isolated data directory. Pass `--data-dir` to separate workspaces across projects:

```powershell
.\paper.cmd --data-dir "D:\Paper2Agent-data" status
powershell -ExecutionPolicy Bypass -File .\start-web.ps1 -DataDir "D:\Paper2Agent-data" -Port 8767
```

See [SECURITY.md](SECURITY.md) for data storage and credential handling, and [USAGE.md](USAGE.md) for troubleshooting.

## Development & Verification

Development setup, testing, and contribution guidelines are documented in [CONTRIBUTING.md](CONTRIBUTING.md). Automated verification covers library ingestion, API configuration, citation grounding, code conversion, and MCP invocation—see [docs/VALIDATION.md](docs/VALIDATION.md) for details.

Issues and pull requests are welcome via [GitHub Issues](https://github.com/Liuenzecs/paper2agent-workbench/issues).

## License & Acknowledgments

The main application and documentation are licensed under **AGPL-3.0-only** ([LICENSE](LICENSE)). Third-party component notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Inspired by [Paper2Agent](https://github.com/jmiao24/Paper2Agent), with citation-grounded literature Q&A built on [PaperQA](https://github.com/Future-House/paper-qa) and MCP serving powered by [FastMCP](https://github.com/PrefectHQ/fastmcp).
