# 🕶️  Matrix AI    
 Agent : Neo 
 Wiki /: 

> Wake up, Neo... The Matrix has you.

Welcome to the official wiki for **Neo**, an autonomous AI software engineering agent inspired by The Matrix.

---

## 📖 What is Neo?

Neo is a terminal-based AI agent that:

- **Understands** your codebase before acting
- **Plans** changes step-by-step
- **Executes** with 52 built-in tools
- **Verifies** each change before moving on
- **Learns** from past tasks (persistent memory)
- **Orchestrates** multiple tasks across workers

Works **locally** with Ollama (100% offline) or in the cloud with **BYOK** (OpenAI, Anthropic, DeepSeek).

---

## 🚀 Quick Links

| Topic | Description |
|---|---|
| **[Installation](Installation)** | How to install Neo step-by-step |
| **[Quick Start](Quick-Start)** | Get up and running in 5 minutes |
| **[Tools Reference](Tools-Reference)** | All 52 built-in tools |
| **[Interfaces](Interfaces)** | CLI, REST API, MCP server, MCP client |
| **[Orchestration](Orchestration)** | Multi-agent task execution |
| **[FAQ](FAQ)** | Frequently asked questions |
| **[Troubleshooting](Troubleshooting)** | Common issues and fixes |

---

## 🎯 Key Features

### 7-Stage Engineering Loop
UNDERSTAND → INSPECT → PLAN → EXECUTE → TEST → VERIFY → REPORT

text

### 52 Built-in Tools

- **Filesystem (13)** — read, write, edit, search, git
- **Web (3)** — search, fetch, datetime
- **SSH (8)** — connect, exec, SFTP
- **REST Client (6)** — endpoints, auth, requests
- **MCP Client (4)** — local + remote servers
- **Orchestration (1)** — multi-agent
- **Self-Improvement (3)** — learn, generalize
- **Planning (5)** — plan, delegate
- **Memory (4)** — remember, recall
- **Evaluation (2)** — score, improve

### 4 Interfaces

1. **CLI** — `python cli.py`
2. **REST API** — FastAPI + Swagger
3. **MCP Server** — Claude Desktop, Cursor
4. **MCP Client** — local + remote MCP servers

---

## 🔗 Links

- **GitHub:** https://github.com/MrShadow909/THE-MATRIX-AI
- **Issues:** https://github.com/MrShadow909/THE-MATRIX-AI/issues
- **Releases:** https://github.com/MrShadow909/THE-MATRIX-AI/releases
- **Discussions:** https://github.com/MrShadow909/THE-MATRIX-AI/discussions

---

## ⚖️ License

Source Available — see [LICENSE](https://github.com/MrShadow909/THE-MATRIX-AI/blob/main/LICENSE).

---

**The protocol is the proof.** 🕶️
Installation (Title: Installation)
markdown
# Installation

## Requirements

- **Python 3.11+**
- **Git**
- **Ollama** (for local mode) — [download](https://ollama.com)

## Step 1: Clone the repository

```bash
git clone https://github.com/MrShadow909/THE-MATRIX-AI.git
cd neo_code
Step 2: Install dependencies
bash
pip install -r requirements.txt
Step 3: Choose your provider
Local (Ollama, 100% offline)
bash
ollama pull llama3.2
python cli.py --provider ollama
BYOK (OpenAI, Anthropic, DeepSeek)
bash
export ANTHROPIC_API_KEY=sk-...
python cli.py --provider anthropic
Step 4: Run
bash
python cli.py                    # interactive REPL
python cli.py --task "fix bug"   # one-shot task
[Troubleshooting](https://troubleshooting/)
See Troubleshooting.

text

**Save page.**

### 2. **Quick-Start** (Title: `Quick-Start`)

```markdown
# Quick Start

Get up and running with Neo in 5 minutes.

## 1. Install

```bash
git clone https://github.com/MrShadow909/THE-MATRIX-AI.git
cd neo_code
pip install -r requirements.txt
2. Set up provider
Ollama (local)
bash
ollama pull llama3.2
DeepSeek (cloud)
bash
export DEEPSEEK_API_KEY=sk-...
3. Run your first task
bash
python cli.py --task "list all Python files in this project"
4. Try the REPL
bash
python cli.py
Then type:

text
> find and fix the bug in auth
Next steps
[Tools Reference](https://tools-reference/)

[Interfaces](https://interfaces/)

[Examples](https://github.com/MrShadow909/THE-MATRIX-AI#examples)

text

**Save page.**

### 3. **Tools-Reference** (Title: `Tools-Reference`)

```markdown
# Tools Reference

Neo has 52 built-in tools organized by category.

## Filesystem (13 tools)

- `read_file` — read file contents
- `write_file` — create/overwrite file
- `edit_file` — edit existing file
- `delete_file` — delete file
- `list_directory` — list dir contents
- `search_files` — search for pattern
- `execute_command` — run shell command
- `run_tests` — run test suite
- `git_status` — git status
- `git_diff` — git diff
- `git_log` — git log
- `project_scan` — scan project structure
- `project_info` — project metadata

## Web (3 tools)

- `web_search` — search the web
- `fetch_url` — fetch URL content
- `datetime` — current date/time

## SSH (8 tools)

- `ssh_list_connections` — list saved connections
- `ssh_add_connection` — save new connection
- `ssh_connect` — connect to host
- `ssh_disconnect` — disconnect
- `ssh_exec` — run remote command
- `ssh_upload` — SFTP upload
- `ssh_download` — SFTP download
- `ssh_list_remote` — list remote dir

## REST Client (6 tools)

- `api_add_endpoint` — save endpoint
- `api_list_endpoints` — list endpoints
- `api_remove_endpoint` — remove endpoint
- `api_get` — HTTP GET
- `api_post` — HTTP POST
- `api_request` — generic HTTP

## MCP Client (4 tools)

- `mcp_list_servers` — list MCP servers
- `mcp_list_tools` — list MCP tools
- `mcp_connect` — connect to servers
- `mcp_call_tool` — call MCP tool

## Orchestration (1 tool)

- `neo_orchestrate` — multi-agent task execution

## Self-Improvement (3 tools)

- `self_improve` — improve code
- `generalize` — extract patterns
- `autonomy` — autonomous mode

## Planning (5 tools)

- `plan` — create plan
- `delegate` — delegate task
- `list_agents` — list agents
- `delegate_task` — delegate to worker
- `recall` — recall memory

## Memory (4 tools)

- `remember` — store memory
- `recall` — retrieve memory
- `project_context` — project context
- `session_history` — session log

## Evaluation (2 tools)

- `evaluate_task` — score task
- `record_improvement` — log improvement
Save page.

4. Interfaces (Title: Interfaces)
markdown
# Interfaces

Neo can be used in 4 different ways.

## 1. CLI

```bash
python cli.py                    # interactive REPL
python cli.py --task "fix bug"   # one-shot task
python cli.py --workspace /path  # specific project
2. REST API
bash
python -m neo_code.connector.server
# Open http://127.0.0.1:8000/docs
Endpoints:

GET /health — health check

GET /status — provider/model/workspace

POST /task — execute (sync)

POST /task/async — execute (async)

GET /task/{id} — poll async task

Example:

bash
curl -X POST http://127.0.0.1:8000/task \
  -H "Content-Type: application/json" \
  -d '{"task": "count files", "auto_approve": true}'
3. MCP Server
Config for Claude Desktop (%APPDATA%\Claude\claude_desktop_config.json):

json
{
  "mcpServers": {
    "neo": {
      "command": "python",
      "args": ["-m", "neo_code.connector.mcp_server"],
      "env": {"PYTHONPATH": "C:\\path\\to\\project"}
    }
  }
}
4. MCP Client
Config (~/.neo/mcp.json):

json
{
  "mcpServers": {
    "huggingface": {
      "url": "https://huggingface.co/mcp",
      "transport": "streamable_http"
    }
  }
}
Supports:

stdio — local servers

SSE — remote servers

Streamable HTTP — remote servers

