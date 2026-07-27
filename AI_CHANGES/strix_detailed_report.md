# Strix — Comprehensive Codebase & Architecture Report

> **Project**: Strix (strix-agent v1.4.0)  
> **License**: Apache 2.0  
> **Language**: Python 3.12+  
> **Published**: [PyPI](https://pypi.org/project/strix-agent/) · [GitHub](https://github.com/usestrix/strix)  
> **Report Generated**: July 2026

---

## Table of Contents

1. [What the Entire Project Does](#1-what-the-entire-project-does)
2. [What Different Parts of the Project Do (Modular Breakdown)](#2-what-different-parts-of-the-project-do)
3. [Main Entrypoints of the Application](#3-main-entrypoints-of-the-application)
4. [The Role of Docker in This App](#4-the-role-of-docker-in-this-app)
5. [How Agents Improve It](#5-how-agents-improve-it)
6. [Cybersecurity Value & Actions It Performs](#6-cybersecurity-value--actions-it-performs)
7. [Additional Critical Details](#7-additional-critical-details)

---

## 1. What the Entire Project Does

### One-Line Summary

Strix is an **open-source, AI-powered autonomous penetration testing tool** that uses multi-agent LLM orchestration to find, validate, and report security vulnerabilities in web applications, APIs, codebases, and infrastructure — just like a human penetration tester would, but fully automated.

### Detailed Overview

Strix brings together three worlds:

| Domain | What Strix Does |
|--------|----------------|
| **AI / LLM** | Uses frontier language models (GPT-5.4, Claude Sonnet 4.6, Gemini 3 Pro) as the "brain" of autonomous hacking agents |
| **Cybersecurity** | Runs a full pentesting toolkit (Nmap, SQLMap, Nuclei, Caido, Playwright, etc.) inside a sandboxed Kali Linux Docker container |
| **DevSecOps** | Integrates into CI/CD pipelines (GitHub Actions), generates compliance-ready reports (SARIF, CSV, PDF), and supports headless/non-interactive execution |

### How It Works (High-Level Flow)

```
User runs `strix --target <target>`
        │
        ▼
┌─────────────────────────┐
│  1. Parse CLI arguments  │ → Validate target, scan mode, instruction
│  2. Check Docker         │ → Ensure Docker is running + pull sandbox image
│  3. Warm up LLM          │ → Verify API key & model connectivity
│  4. Spin up Sandbox      │ → Launch Kali Linux Docker container with all tools
│  5. Bootstrap Caido      │ → Start HTTP interception proxy inside container
│  6. Build Root Agent     │ → Create the root AI pentester with system prompt + tools
│  7. Run Agent Loop       │ → Agent autonomously uses shell, browser, proxy, code tools
│  8. Spawn Sub-Agents     │ → Root agent creates specialist child agents (recon, exploit, etc.)
│  9. Report Findings      │ → Validated vulnerabilities → SARIF + CSV + JSON + PDF
│ 10. Cleanup              │ → Tear down container, display summary
└─────────────────────────┘
```

### Target Types Supported

- **Local codebases** — `strix --target ./my-app` (white-box / SAST + DAST)
- **GitHub repositories** — `strix --target https://github.com/org/repo` (cloned & analyzed)
- **Live web apps** — `strix --target https://app.com` (black-box DAST)
- **Domains / IPs** — `strix --target example.com` or `strix --target 192.168.1.42`
- **Multiple targets** — Combine source + deployed app for grey-box testing
- **Target list files** — `strix --target-list ./targets.txt`

---

## 2. What Different Parts of the Project Do

### Top-Level Directory Structure

```
strix/
├── strix/              ← Main Python package (core application)
│   ├── agents/         ← Agent construction, prompts, factory
│   ├── config/         ← Configuration loading, LLM settings
│   ├── core/           ← Execution engine, runner, agent coordinator
│   ├── interface/      ← CLI, TUI, web viewer, auth
│   ├── llm/            ← LLM context management, compaction
│   ├── report/         ← Report generation (SARIF, CSV, JSON, PDF, dedup)
│   ├── runtime/        ← Docker sandbox lifecycle, session management
│   ├── skills/         ← Security knowledge packages (25+ vuln skills)
│   ├── telemetry/      ← Usage tracking (PostHog, Scarf, OTEL)
│   ├── tools/          ← Agent tools (shell, proxy, browser, reporting, etc.)
│   └── utils/          ← Shared utilities
├── containers/         ← Dockerfile + entrypoint for sandbox image
├── docs/               ← Mintlify documentation site
├── tests/              ← 46 test files
├── scripts/            ← Build, install, Docker scripts
├── benchmarks/         ← Performance benchmarks
├── pyproject.toml      ← Package metadata, dependencies
├── Makefile            ← Build automation
└── strix.spec          ← PyInstaller spec for standalone binary
```

---

### 2.1. `strix/agents/` — Agent Construction & Prompts

**Purpose**: Builds the AI agents that perform the actual pentesting.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `factory.py` | **Core agent factory** — builds root & child `SandboxAgent` objects with tools, system prompts, and lifecycle behaviors. Registers 30+ tools per agent. | ⚠️ **Essential — KEEP** |
| `prompt.py` | **Jinja-based system prompt renderer** — loads skills, merges context, renders the system prompt that instructs the LLM how to behave as a pentester. | ⚠️ **Essential — KEEP** |
| `prompts/` | Contains the Jinja2 template (`system_prompt.jinja`) that structures the agent's instructions. | ⚠️ **Essential — KEEP** |

**Key Details**:

- `build_strix_agent()` creates a `SandboxAgent` (from OpenAI Agents SDK) with:
  - **Filesystem capability** — read/write/search files in the sandbox
  - **Shell capability** — execute commands in the container's bash terminal
  - **30+ custom tools** — vulnerability reporting, proxy interaction, web search, agent orchestration, thinking, notes, todos, etc.
- Root agents get `finish_scan` tool; child agents get `agent_finish` tool
- The `_finish_tool_use_behavior` callback controls when the agent stops — only when a lifecycle tool (finish_scan / agent_finish) succeeds
- Tools registered via `register_agent_tools()` are added to **every** agent (root + children)

---

### 2.2. `strix/config/` — Configuration & Model Settings

**Purpose**: Loads and manages all configuration — LLM provider, model settings, API keys, runtime options.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `__init__.py` | Exports `load_settings()`, `persist_current()`, `apply_config_override()`, `codex` (ChatGPT subscription handler) | ⚠️ **Essential — KEEP** |
| `loader.py` | Reads config from env vars + `~/.strix/cli-config.json`, merges them, returns a `Settings` pydantic model | ⚠️ **Essential — KEEP** |
| `models.py` | `StrixProvider` (model provider), recommended model validation, ChatGPT subscription support (`_CodexResponsesModel`), retry policies | ⚠️ **Essential — KEEP** |
| `settings.py` | Pydantic settings models (`LLMSettings`, `RuntimeSettings`, `ContextSettings`, `DedupeSettings`, etc.) | ⚠️ **Essential — KEEP** |
| `codex.py` | ChatGPT subscription authentication (OAuth device-code flow, token management, sign-in / sign-out) | 🔶 **Optional** — only needed if using ChatGPT subscription auth |

**Key Config Env Vars**:

| Variable | Required? | Purpose |
|----------|-----------|---------|
| `STRIX_LLM` | ✅ Yes | Model name (e.g., `openai/gpt-5.4`) |
| `LLM_API_KEY` | 🔶 Depends | API key (not needed for local/Vertex/Bedrock) |
| `LLM_API_BASE` | ❌ No | Custom endpoint for local models |
| `PERPLEXITY_API_KEY` | ❌ No | Enables web search capability |
| `STRIX_REASONING_EFFORT` | ❌ No | Thinking depth (none → xhigh, default: high) |
| `STRIX_IMAGE` | ❌ No | Custom sandbox Docker image |
| `STRIX_DEDUPE_MODEL` | ❌ No | Cheaper model for finding dedup |

---

### 2.3. `strix/core/` — Execution Engine

**Purpose**: The heart of Strix — runs agents, coordinates multi-agent graphs, manages the execution loop.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `runner.py` | **Top-level scan orchestrator** — `run_strix_scan()` sets up the sandbox, builds agents, starts the execution loop, handles resume/cleanup | ⚠️ **Essential — KEEP** |
| `execution.py` | **Agent execution loop** — `run_agent_loop()` runs agents in cycles, handles errors, context overflow, compaction, retries, budget tracking, child agent spawning | ⚠️ **Essential — KEEP** |
| `agents.py` | **AgentCoordinator** — manages the graph of agents (statuses, parent-child relationships, message passing, budget limits, snapshots for resume) | ⚠️ **Essential — KEEP** |
| `hooks.py` | **ReportUsageHooks** — tracks LLM cost/tokens per call, enforces budget limits, sends graduated warnings as budget depletes | ⚠️ **Essential — KEEP** |
| `inputs.py` | Builds root task description, scope context, model settings from scan config | ⚠️ **Essential — KEEP** |
| `sessions.py` | SQLite-backed agent session management (SDK sessions, image budget enforcement, history compaction) | ⚠️ **Essential — KEEP** |
| `paths.py` | Resolves run output directory paths (`strix_runs/<run_name>/`) | ⚠️ **Essential — KEEP** |

**Execution Flow in Detail**:

```
run_strix_scan()
    │
    ├── 1. Create or resume AgentCoordinator
    ├── 2. Create sandbox session (Docker container + Caido)
    ├── 3. Build root SandboxAgent with system prompt + tools
    ├── 4. Register root agent in coordinator
    ├── 5. If resuming → restore agent graph, respawn subagents
    ├── 6. run_agent_loop() for root agent
    │       │
    │       ├── Runner.run_streamed() → LLM generates tool calls
    │       ├── Tool calls executed (shell, proxy, browser, report, etc.)
    │       ├── If context overflow → compact session history
    │       ├── If transient error → retry with exponential backoff
    │       ├── If budget exceeded → clean shutdown
    │       └── Repeat until finish_scan called
    │
    └── 7. Cleanup sandbox, generate final reports
```

**Key Features**:

- **Session persistence**: Agent history stored in SQLite; full scan state serialized to JSON for `--resume`
- **Budget control**: `--max-budget` caps LLM spend in USD; graduated warnings at 70%, 85%, 95% thresholds
- **Turn limits**: `--max-turns` caps agent iterations; warnings at turn limits approaching
- **Context compaction**: When LLM context window fills up, older history is summarized to make room
- **Transient retry**: 408/500/502/503/504 errors get automatic exponential backoff (up to 4 retries)

---

### 2.4. `strix/interface/` — User Interface Layer

**Purpose**: Everything the user sees — CLI parsing, TUI (terminal UI), web viewer, authentication.

| File/Dir | What It Does | Keep or Remove? |
|----------|-------------|-----------------|
| `main.py` | **Primary entrypoint** — `main()` function, CLI argument parsing, Docker checks, LLM warm-up, scan dispatch | ⚠️ **Essential — KEEP** |
| `cli.py` | **Non-interactive (headless) runner** — `run_cli()` launches scan, shows real-time vuln findings in terminal, updates live status panel | ⚠️ **Essential — KEEP** |
| `tui/` | **Interactive TUI (Textual)** — Rich terminal UI with live agent graph, vulnerability panels, user steering, history | 🔶 **Optional** — only for interactive mode |
| `tui/app.py` | 75KB main TUI application using Textual framework | 🔶 **Optional** |
| `tui/live_view.py` | Live scrolling view of agent activity | 🔶 **Optional** |
| `viewer/` | **Web dashboard** — local web server showing scan results, agent graph, history, report generation | 🔶 **Optional** — but very useful for reviewing results |
| `viewer/server.py` | Flask/ASGI web server serving prebuilt frontend | 🔶 **Optional** |
| `viewer/report_pdf.py` | PDF report generation using ReportLab | 🔶 **Optional** |
| `auth_cli.py` | `strix auth login/logout/status` for ChatGPT subscription auth | 🔶 **Optional** |
| `update_check.py` | Auto-update checking and self-update for standalone binary installs | 🔶 **Optional** |
| `utils.py` | 55KB of shared utilities (Docker connection, repo cloning, diff scoping, vulnerability formatting, stats building, target inference) | ⚠️ **Essential — KEEP** |

---

### 2.5. `strix/llm/` — LLM Context Management

**Purpose**: Manages the LLM context window — compaction (summarization of old history) and budget tracking.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `compaction.py` | **Context compaction** — when the LLM's context fills up, summarizes older conversation turns to free space. Uses the same LLM to compress. Detects context overflow errors from various providers. | ⚠️ **Essential — KEEP** |
| `context_budget.py` | Token budget estimation — calculates how much context space is used by instructions, tools, and history | ⚠️ **Essential — KEEP** |

---

### 2.6. `strix/report/` — Report Generation & State

**Purpose**: Manages scan findings, generates output artifacts, handles deduplication.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `state.py` | **ReportState** — global singleton managing all vulnerability findings, executive reports, LLM usage stats, disk persistence. Saves artifacts (CSV, JSON, SARIF, markdown) after every finding. | ⚠️ **Essential — KEEP** |
| `sarif.py` | **SARIF 2.1.0 output** — generates GitHub code-scanning compatible SARIF documents from findings. Includes CWE→STRIDE mapping, CVSS scoring, code locations, fix suggestions. 1048 lines of careful SARIF compliance. | ⚠️ **Essential — KEEP** (for CI/CD) |
| `dedupe.py` | **LLM-based deduplication** — uses AI to determine if a new finding duplicates an existing one (prevents reporting the same vuln twice from different agents) | ⚠️ **Essential — KEEP** |
| `writer.py` | Writes vulnerability CSV, executive report markdown, run records JSON | ⚠️ **Essential — KEEP** |
| `usage.py` | `LLMUsageLedger` — tracks tokens, cost, model usage per agent | 🔶 **Optional** — but useful for cost tracking |

**Output Artifacts** (saved to `strix_runs/<run_name>/`):

```
strix_runs/<run_name>/
├── run.json              ← Scan metadata (targets, config, status, timing)
├── vulnerabilities.csv   ← Flat CSV of all findings
├── vulnerabilities.json  ← Detailed JSON of all findings
├── findings.sarif        ← SARIF 2.1.0 for GitHub code-scanning
├── executive_report.md   ← Markdown executive summary
├── events.jsonl          ← Telemetry events log
└── .state/
    ├── agents.json       ← Agent graph snapshot (for --resume)
    └── agents.db         ← SQLite session database (for --resume)
```

---

### 2.7. `strix/runtime/` — Docker Sandbox Lifecycle

**Purpose**: Manages the Docker container that agents use as their sandboxed pentesting environment.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `docker_client.py` | **Custom Docker client** (`StrixDockerSandboxClient`) — extends the OpenAI Agents SDK's Docker client to preserve the image's entrypoint, add NET_ADMIN/NET_RAW capabilities (for raw-socket tools like Nmap), add host-gateway mapping, apply resource limits | ⚠️ **Essential — KEEP** |
| `session_manager.py` | **Session lifecycle** — `create_or_reuse()` builds the sandbox (Docker container + Caido proxy), `cleanup()` tears it down. Manages manifest entries for local source code. | ⚠️ **Essential — KEEP** |
| `caido_bootstrap.py` | **Caido proxy bootstrap** — configures the Caido HTTP proxy inside the container (creates project, sets guest auth token, installs CA cert, configures scope rules) | ⚠️ **Essential — KEEP** |
| `backends.py` | Pluggable runtime backend system (currently only Docker) | ⚠️ **Essential — KEEP** |
| `local_dir_staging.py` | Handles staging of local directories into the container (resolves symlinks, stages copies) | ⚠️ **Essential — KEEP** |

---

### 2.8. `strix/skills/` — Security Knowledge Packages

**Purpose**: Structured markdown files that inject deep, specialized security knowledge into agent prompts. These are what make agents act like expert pentesters rather than generalist LLMs.

| Category | Skills Count | Examples |
|----------|-------------|----------|
| **vulnerabilities/** | 25 skills | XSS, SQLi, SSRF, IDOR, CSRF, XXE, RCE, SSTI, race conditions, prototype pollution, JWT attacks, NoSQL injection, path traversal, LLM prompt injection, etc. |
| **technologies/** | 5 skills | Active Directory, Auth0, Firebase/Firestore, Grafana/Prometheus, Supabase |
| **frameworks/** | 4 skills | Django, FastAPI, NestJS, Next.js |
| **cloud/** | 3 skills | AWS, GCP, Kubernetes |
| **protocols/** | 2 skills | GraphQL, OAuth |
| **reconnaissance/** | 1 skill | Asset discovery (CT logs, TLS SAN, passive DNS, ASN/IP) |
| **scan_modes/** | 3 skills | quick, standard, deep (internal — control scan depth) |
| **coordination/** | internal | root_agent orchestration, source-aware whitebox guidance |
| **tooling/** | internal | agent_browser, python, nmap, nuclei, httpx, ffuf, subfinder, naabu, katana, sqlmap |
| **custom/** | internal | source_aware_sast |

**How Skills Work**:

1. Each skill is a `.md` file with YAML frontmatter (`name`, `description`)
2. When an agent is created, relevant skills are selected (up to 5 per agent)
3. Skill content is injected into the agent's system prompt via Jinja2 templating
4. Skills contain: attack surfaces, methodology, techniques, bypass methods, payloads, validation steps

**Keep or Remove**: Skills are modular. You can remove any skill file you don't need without breaking the system. To add new skills, just create a `.md` file in the appropriate category directory.

---

### 2.9. `strix/tools/` — Agent Tool Implementations

**Purpose**: The tools that AI agents can call during a scan. Each tool is a function decorated with `@function_tool` from the OpenAI Agents SDK.

| Tool Directory | What It Does | Keep or Remove? |
|----------------|-------------|-----------------|
| `reporting/tool.py` | **`create_vulnerability_report`** / **`create_dependency_report`** — file validated findings with CVSS scoring, CWE/CVE tagging, code locations, fix suggestions, auto-deduplication. **`list_reports`** / **`get_report`** — review filed findings. | ⚠️ **Essential — KEEP** |
| `agents_graph/` | **Multi-agent orchestration** — `create_agent`, `stop_agent`, `send_message_to_agent`, `wait_for_message`, `view_agent_graph`. Lets the root agent spawn specialist children. | ⚠️ **Essential — KEEP** |
| `shell/` | Shell command execution via the SDK's sandbox exec capability | ⚠️ **Essential — KEEP** |
| `proxy/` | **Caido HTTP proxy tools** — `list_requests`, `view_request`, `repeat_request`, `list_sitemap`, `scope_rules`. Also includes `caido_api.py` (copied into the container for Python scripting). | ⚠️ **Essential — KEEP** |
| `agent_browser/` | **Headless browser** — `agent-browser` CLI (Playwright wrapper) for testing XSS, CSRF, auth flows, clickjacking | ⚠️ **Essential — KEEP** |
| `web_search/` | **`web_search`** — OSINT via Perplexity API (requires `PERPLEXITY_API_KEY`) | 🔶 **Optional** — degrades gracefully without it |
| `thinking/` | **`think`** — extended thinking / scratch-pad for the LLM to reason step-by-step | 🔶 **Optional** — improves quality but not required |
| `notes/` | **`create_note`**, `list_notes`, `get_note`, `update_note`, `delete_note` — persistent notes across agent context | 🔶 **Optional** |
| `todo/` | **`create_todo`**, `list_todos`, `mark_todo_done`, etc. — task tracking within a scan | 🔶 **Optional** |
| `finish/` | **`finish_scan`** — lifecycle tool that signals scan completion, generates executive report | ⚠️ **Essential — KEEP** |
| `load_skill/` | **`load_skill`** — dynamically load additional skills mid-scan | 🔶 **Optional** |
| `view_image/` | View screenshots from browser automation | 🔶 **Optional** |
| `apply_patch/` | Apply code patches inside the sandbox | 🔶 **Optional** |
| `output_store.py` | Manages oversized tool outputs — spills large results to disk in the sandbox and returns file paths instead of inlining | ⚠️ **Essential — KEEP** |

**Base Tools Registered to Every Agent** (from `factory.py`):

```python
_BASE_TOOLS = (
    think,                          # Extended thinking/reasoning
    load_skill,                     # Dynamic skill loading
    create_todo, list_todos, ...    # Task management (6 tools)
    create_note, list_notes, ...    # Notes management (5 tools)
    web_search,                     # OSINT web search
    create_vulnerability_report,    # File findings
    create_dependency_report,       # File dependency findings
    list_reports, get_report,       # Review findings
    list_requests, view_request,    # Proxy interaction
    repeat_request,                 # Replay HTTP requests
    list_sitemap, view_sitemap_entry,  # Sitemap exploration
    scope_rules,                    # Proxy scope management
    view_agent_graph,               # See agent topology
    send_message_to_agent,          # Inter-agent messaging
    wait_for_message,               # Wait for child agent reports
    create_agent, stop_agent,       # Spawn/stop child agents
)
# + finish_scan (root) or agent_finish (children)
# + Filesystem tools (read/write/search files) via SDK capability
# + Shell tools (exec_command, write_stdin) via SDK capability
```

---

### 2.10. `strix/telemetry/` — Usage Tracking

**Purpose**: Anonymous usage analytics and observability.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `posthog.py` | PostHog analytics — scan starts/ends, skills loaded, errors | 🟡 **Removable** — set `STRIX_TELEMETRY=0` to disable |
| `scarf.py` | Scarf analytics — lightweight install/usage tracking | 🟡 **Removable** — set `STRIX_TELEMETRY=0` to disable |
| `logging.py` | Scan logging setup — file + console loggers, dependency log suppression, OTEL/Traceloop integration | 🔶 **Optional** — but logging is very useful for debugging |

---

### 2.11. `containers/` — Docker Image Build

**Purpose**: The Dockerfile and entrypoint script that build the sandboxed pentesting environment.

| File | What It Does | Keep or Remove? |
|------|-------------|-----------------|
| `Dockerfile` | **Multi-stage build** — builds Go security tools in a builder stage, then assembles a Kali Linux container with 40+ security tools pre-installed | ⚠️ **Essential — KEEP** |
| `docker-entrypoint.sh` | **Container startup** — starts Caido proxy, configures system-wide proxy settings, installs CA certificate in browser trust store, sets up /workspace | ⚠️ **Essential — KEEP** |

---

### 2.12. Other Top-Level Files

| File | Purpose | Keep or Remove? |
|------|---------|-----------------|
| `pyproject.toml` | Package metadata, dependencies, build config (hatchling), CLI entrypoint definition | ⚠️ **Essential — KEEP** |
| `strix.spec` | PyInstaller spec for building standalone binary distributions | 🔶 **Optional** — only for binary releases |
| `Makefile` | Build automation (lint, test, build, Docker) | 🔶 **Optional** |
| `scripts/install.sh` | Curl installer script for end users | 🔶 **Optional** |
| `scripts/build.sh` | Build pipeline for releases | 🔶 **Optional** |
| `scripts/docker.sh` | Docker image build helper | 🔶 **Optional** |
| `tests/` | 46 test files covering execution, reporting, config, Docker, viewer, auth, SARIF, etc. | 🔶 **Optional** — but critical for development |
| `benchmarks/` | Performance benchmarking setup | 🟡 **Removable** |
| `docs/` | Mintlify documentation site source | 🔶 **Optional** — reference only |

---

## 3. Main Entrypoints of the Application

### 3.1. Primary CLI Entrypoint

**Defined in `pyproject.toml`**:
```toml
[project.scripts]
strix = "strix.interface.main:main"
```

**Function**: `strix.interface.main:main()`

This is the **single, canonical entrypoint** for everything. The `main()` function handles all subcommands:

```python
def main() -> None:
    # 1. Dispatch `strix view` subcommand
    if sys.argv[1] == "view":
        from strix.interface.viewer.cli import run_view
        run_view(sys.argv[2:])
        return

    # 2. Dispatch `strix auth` subcommand
    if sys.argv[1] == "auth":
        from strix.interface.auth_cli import run_auth
        sys.exit(run_auth(sys.argv[2:]))

    # 3. Parse scan arguments
    args = parse_arguments()

    # 4. Environment validation + Docker + LLM warm-up
    check_docker_installed()
    pull_docker_image()
    validate_environment()
    asyncio.run(warm_up_llm())

    # 5. Dispatch to interactive TUI or headless CLI
    if args.non_interactive:
        asyncio.run(run_cli(args))
    else:
        asyncio.run(run_tui(args))
```

### 3.2. All Available CLI Commands

| Command | Entrypoint Function | Purpose |
|---------|---------------------|---------|
| `strix --target <target>` | `main()` → `run_tui()` | Interactive scan with TUI |
| `strix -n --target <target>` | `main()` → `run_cli()` | Headless/CI scan |
| `strix view [<run>]` | `viewer.cli:run_view()` | Open web dashboard for results |
| `strix auth login chatgpt` | `auth_cli:run_auth()` | Sign in with ChatGPT subscription |
| `strix auth logout` | `auth_cli:run_auth()` | Sign out |
| `strix auth status` | `auth_cli:run_auth()` | Show auth status |
| `strix --update` | `main()` → `self_update()` | Self-update binary |
| `strix --version` | `main()` | Print version |
| `strix --resume <run>` | `main()` → resume flow | Resume interrupted scan |

### 3.3. Programmatic Entrypoint

For programmatic use (embedding Strix in other tools):

```python
from strix.core.runner import run_strix_scan

result = await run_strix_scan(
    scan_config={...},
    scan_id="my-scan",
    image="ghcr.io/usestrix/strix-sandbox:1.0.0",
    interactive=False,
    max_turns=50,
    max_budget_usd=5.0,
)
```

---

## 4. The Role of Docker in This App

Docker is **absolutely critical** to Strix — it provides the sandboxed execution environment where all penetration testing actually happens. Without Docker, Strix cannot run.

### 4.1. Why Docker?

| Reason | Explanation |
|--------|-------------|
| **Isolation** | The AI agent executes arbitrary shell commands, Python scripts, and exploit code. Docker sandboxes this so it can't affect the host machine. |
| **Pre-built Toolkit** | The Docker image comes with 40+ security tools pre-installed (Nmap, SQLMap, Nuclei, Playwright, etc.) — no setup needed. |
| **Network Capabilities** | The container gets NET_ADMIN and NET_RAW Linux capabilities, enabling raw-socket tools (e.g., `nmap -sS` SYN scans). |
| **HTTP Proxy** | Caido runs as a sidecar inside the container, intercepting all HTTP(S) traffic for analysis and replay. |
| **Reproducibility** | Same Kali Linux environment everywhere — local dev, CI, staging. |

### 4.2. The Sandbox Container (What's Inside)

The Dockerfile (`containers/Dockerfile`) builds a **Kali Linux-based image** with:

**Base**: `kalilinux/kali-rolling:latest`

**Pre-installed Security Tools**:

| Category | Tools |
|----------|-------|
| **Reconnaissance** | Nmap, Subfinder, Naabu, httpx, Katana, ffuf, GoSpider |
| **Web Testing** | Arjun, Dirsearch, wafw00f |
| **Vulnerability Scanning** | Nuclei, SQLMap, Wapiti |
| **JavaScript Analysis** | JS-Snooper, jsniper, Retire.js, ESLint, js-beautify, JSHint |
| **Source Code Analysis** | Semgrep, Bandit, ast-grep, Tree-sitter (8 language grammars) |
| **Secret Detection** | TruffleHog, Gitleaks |
| **Auth Testing** | jwt_tool, Interactsh |
| **Container/Supply Chain** | Trivy |
| **HTTP Proxy** | Caido CLI |
| **Browser** | Chromium + agent-browser (Playwright wrapper) |
| **General** | Python 3 + venv, Node.js, Go tools, curl, jq, ripgrep, etc. |

**Container Setup Flow** (`docker-entrypoint.sh`):

```
1. Verify CA certificate exists
2. Start Caido proxy on port 48080
3. Wait for Caido API readiness (up to 30 seconds)
4. Configure system-wide proxy settings (all HTTP traffic → Caido)
5. Add CA cert to Chromium browser trust store (NSS database)
6. Create agent-browser screenshot directory
7. exec "$@" (hand off to the keep-alive process)
```

### 4.3. How Strix Manages Docker

The `StrixDockerSandboxClient` (`runtime/docker_client.py`) extends the OpenAI Agents SDK's Docker client with Strix-specific behavior:

1. **Preserves ENTRYPOINT** — The SDK normally overrides the entrypoint with `tail`; Strix keeps the custom entrypoint so Caido starts
2. **Adds NET_ADMIN/NET_RAW** — Required for raw-socket tools
3. **Host gateway** — Maps `host.docker.internal` → host for testing host-served apps
4. **Resource limits** — Optional CPU, memory, PID, and SHM limits via env vars
5. **Log limits** — Caps container logs at 50MB × 3 files (prevents disk fill from runaway processes)
6. **Bind mounts** — Large repos can be mounted read-only instead of copied

### 4.4. Docker Resource Control

| Env Var | Default | Purpose |
|---------|---------|---------|
| `STRIX_SANDBOX_MEM_LIMIT` | Unbounded | Container memory limit |
| `STRIX_SANDBOX_SHM_SIZE` | Docker default | Shared memory size |
| `STRIX_SANDBOX_CPUS` | Unbounded | CPU limit (fractional ok) |
| `STRIX_SANDBOX_PIDS_LIMIT` | Unbounded | Max processes |
| `STRIX_SANDBOX_LOG_MAX_SIZE` | 50m | Max log file size |
| `STRIX_SANDBOX_LOG_MAX_FILE` | 3 | Max log file rotation |
| `STRIX_DOCKER_SANDBOX_NETWORK` | None | Custom Docker network |

---

## 5. How Agents Improve It

### 5.1. The Agent Architecture

Strix uses a **multi-agent graph architecture** — a root orchestrator agent that spawns specialized child agents for different tasks.

```
                    ┌─────────────────────┐
                    │  Root Agent (Strix)  │
                    │  Orchestrates scan   │
                    └──────────┬──────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
     ┌──────┴──────┐    ┌─────┴──────┐    ┌──────┴──────┐
     │ Recon Agent │    │ Exploit    │    │ Auth        │
     │ (subfinder, │    │ Agent      │    │ Agent       │
     │ nmap, etc.) │    │ (SQLi,XSS) │    │ (JWT, IDOR) │
     └─────────────┘    └────────────┘    └─────────────┘
```

### 5.2. What Makes Agents Better Than Static Tools

| Aspect | Traditional Scanners | Strix AI Agents |
|--------|---------------------|-----------------|
| **Decision Making** | Fixed rules and signatures | LLM reasons about context, adapts strategy |
| **Chaining Attacks** | Each vuln tested independently | Agents chain findings (e.g., SSRF → internal API → data leak) |
| **False Positives** | Many — no validation | Agents write and run actual PoC exploits to validate |
| **Business Logic** | Can't test (too context-dependent) | LLM understands application flow, tests race conditions, payment bypass, etc. |
| **Novel Vulns** | Only known signatures | LLM can reason about new/custom vulnerability patterns |
| **Adaptation** | Static scan plan | Agents dynamically adjust based on what they discover |
| **Collaboration** | Single-threaded scan | Multiple agents share discoveries and coordinate |

### 5.3. Agent Capabilities in Detail

**Root Agent**:
- Reads scan configuration and target information
- Plans the overall penetration testing strategy
- Spawns specialist child agents with specific tasks and skills
- Monitors child agent progress, collects their findings
- Writes the executive summary report
- Calls `finish_scan` when complete

**Child Agents**:
- Receive a specific task (e.g., "Test the /api/users endpoint for IDOR")
- Get injected with relevant skills (e.g., `idor`, `authentication_jwt`)
- Have full access to all tools (shell, browser, proxy, reporting)
- Report findings via `create_vulnerability_report`
- Call `agent_finish` when their task is complete
- Can send messages back to the root agent

### 5.4. Agent Communication

Agents communicate through the `AgentCoordinator`:

```python
# Root agent spawns a child
create_agent(
    name="XSS-Specialist",
    task="Test all form inputs on https://target.com for reflected and stored XSS",
    skills=["xss", "business_logic"]
)

# Child agent reports back
send_message_to_agent(
    agent_id="<root_id>",
    message="Found stored XSS in /comments endpoint, filed report."
)

# Root agent waits for children
wait_for_message()  # Parks until a child sends a message
```

### 5.5. How Skills Make Agents Smarter

Without skills, the LLM has generic security knowledge. With skills:

```
Generic LLM: "Try <script>alert(1)</script> for XSS"

LLM + xss skill:
- Uses polyglot payloads for filter bypass
- Tests DOM-based, reflected, stored, and blind variants
- Attempts event handler injection when <script> is blocked
- Tries mutation XSS and prototype pollution chains
- Validates with actual browser execution via agent-browser
- Checks WAF bypass techniques specific to the detected WAF
```

Each skill is 6-20KB of expert pentesting methodology distilled into structured markdown.

---

## 6. Cybersecurity Value & Actions It Performs

### 6.1. Security Testing Methodology

Strix follows a professional penetration testing methodology:

```
Phase 1: RECONNAISSANCE
├── Subdomain enumeration (subfinder)
├── Port scanning (nmap, naabu)
├── HTTP probing (httpx)
├── Web crawling (katana, gospider)
├── Directory brute-forcing (dirsearch, ffuf)
├── WAF fingerprinting (wafw00f)
├── JavaScript analysis (retire.js, JS-Snooper)
├── Technology fingerprinting
└── Attack surface mapping

Phase 2: VULNERABILITY DISCOVERY
├── Automated scanning (nuclei, wapiti, sqlmap)
├── Static analysis (semgrep, bandit, ast-grep)
├── Secret detection (trufflehog, gitleaks)
├── Dependency scanning (trivy)
├── Manual testing via agent reasoning
└── Business logic analysis

Phase 3: EXPLOITATION & VALIDATION
├── Write proof-of-concept exploits (Python)
├── Execute PoC in sandbox environment
├── Browser-based validation (XSS, CSRF, clickjacking)
├── HTTP request manipulation via Caido proxy
├── Chain vulnerabilities for maximum impact
└── Validate with actual server responses

Phase 4: REPORTING
├── CVSS 3.1 scoring (all 8 base metrics)
├── CWE/CVE classification
├── Code location pinpointing (file, line, snippet)
├── Fix suggestions (fix_before/fix_after for PR diffs)
├── Executive summary generation
├── SARIF output for CI/CD integration
└── PDF report generation
```

### 6.2. Vulnerability Classes Covered

Strix tests for **all OWASP Top 10** and beyond:

| OWASP Category | Specific Tests |
|----------------|---------------|
| **A01: Broken Access Control** | IDOR, privilege escalation, auth bypass, function-level authorization, forced browsing |
| **A02: Cryptographic Failures** | Weak password hashing, missing encryption, insecure TLS, hard-coded credentials |
| **A03: Injection** | SQL injection (all variants), NoSQL injection, OS command injection, SSTI, LDAP injection, XPath injection, header injection |
| **A04: Insecure Design** | Business logic flaws, race conditions, payment manipulation, workflow bypass |
| **A05: Security Misconfiguration** | Default credentials, exposed admin panels, verbose errors, directory listing, CORS misconfiguration |
| **A06: Vulnerable Components** | Known-CVE dependency scanning (trivy), outdated JS libraries (retire.js), supply chain analysis |
| **A07: Auth Failures** | JWT attacks (algorithm confusion, claim tampering, key leaks), session fixation, credential stuffing vectors, weak passwords |
| **A08: Software & Data Integrity** | Insecure deserialization, prototype pollution, mass assignment |
| **A09: Logging Failures** | Information disclosure, error-based enumeration, log injection |
| **A10: SSRF** | Server-side request forgery, protocol handlers, cloud metadata endpoints |
| **Beyond OWASP** | XSS (stored/reflected/DOM/blind), CSRF, XXE, open redirect, subdomain takeover, HTTP request smuggling, path traversal/LFI/RFI, insecure file uploads, LLM prompt injection |

### 6.3. Key Security Actions

1. **Dynamic Application Security Testing (DAST)** — Tests running applications by sending real HTTP requests and analyzing responses
2. **Static Application Security Testing (SAST)** — Analyzes source code with semgrep, bandit, ast-grep for vulnerable patterns
3. **Software Composition Analysis (SCA)** — Scans dependencies for known CVEs with trivy and retire.js
4. **Secret Detection** — Finds hardcoded API keys, passwords, tokens in code and git history
5. **Proof-of-Concept Generation** — Writes working exploits to validate every finding
6. **HTTP Traffic Analysis** — All traffic flows through Caido proxy for full request/response capture
7. **Browser-Based Testing** — Uses headless Chromium for client-side vulnerability testing
8. **API Security Testing** — Tests REST, GraphQL, and WebSocket endpoints
9. **Infrastructure Scanning** — Port scanning, service detection, cloud misconfiguration checks
10. **Compliance Reporting** — SARIF output compatible with SOC 2, ISO 27001, PCI DSS workflows

### 6.4. Report Quality & Compliance

Every vulnerability report includes:

| Field | Purpose |
|-------|---------|
| Title | Specific finding name |
| Description | Non-technical TL;DR |
| Severity | Derived from CVSS 3.1 calculation |
| CVSS Score | Numeric 0-10 score |
| CVSS Breakdown | All 8 base metrics |
| Technical Analysis | Root cause and mechanism |
| PoC Description | Step-by-step reproduction |
| PoC Script Code | Working exploit code |
| Impact | Business risk assessment |
| Evidence | Request/response proof |
| Remediation Steps | Specific fix guidance |
| Fix Effort | trivial / low / medium / high |
| Code Locations | File, line number, snippet, fix suggestion |
| CWE | Weakness classification |
| CVE | If applicable |
| STRIDE Tags | Threat model category |

---

## 7. Additional Critical Details

### 7.1. Scan Modes

| Mode | Duration | Reasoning Effort | Best For |
|------|----------|------------------|----------|
| **Quick** | Minutes | Medium | CI/CD, PR validation, smoke tests |
| **Standard** | 30-60 min | High | Regular assessments, pre-release |
| **Deep** (default) | 1-4 hours | High | Comprehensive audits, critical apps, bug bounty |

### 7.2. Scope Modes

| Mode | Behavior |
|------|----------|
| `auto` | Detects CI environment; uses diff-scope in CI, full-scope locally |
| `diff` | Only analyzes changed files (great for PRs) |
| `full` | Analyzes everything regardless of changes |

### 7.3. LLM Provider Support

Strix uses **LiteLLM** as an abstraction layer, supporting:

| Provider | Example Model |
|----------|--------------|
| OpenAI | `openai/gpt-5.4` |
| Anthropic | `anthropic/claude-sonnet-4-6` |
| Google Vertex AI | `vertex_ai/gemini-3-pro-preview` |
| AWS Bedrock | `bedrock/anthropic.claude-v3` |
| Azure OpenAI | `azure/gpt-5.4` |
| OpenRouter | `openrouter/meta/llama-4-405b` |
| Novita AI | `novita/...` |
| Local models | Ollama, LMStudio via `LLM_API_BASE` |
| ChatGPT subscription | `chatgpt/gpt-5.4` (uses personal subscription) |

### 7.4. CI/CD Integration

**GitHub Actions example**:
```yaml
- name: Run Strix
  env:
    STRIX_LLM: ${{ secrets.STRIX_LLM }}
    LLM_API_KEY: ${{ secrets.LLM_API_KEY }}
  run: strix -n -t ./ --scan-mode quick
```

- Non-interactive mode (`-n`) outputs findings to terminal and exits with code 2 if vulnerabilities found
- Quick mode scopes to changed files in PR context
- SARIF output can be uploaded via `github/codeql-action/upload-sarif`
- Exit code 0 = clean, exit code 2 = vulnerabilities found

### 7.5. Resume Capability

Scans can be interrupted and resumed:

```bash
# Scan interrupted (Ctrl+C, budget limit, network issue)
strix --resume <run_name>
```

Resume works by:
1. Loading agent graph from `agents.json`
2. Restoring SDK sessions from `agents.db`
3. Re-creating the sandbox container
4. Respawning all non-terminal child agents
5. Replaying each agent's full LLM history from the SQLite session

### 7.6. Budget & Cost Control

| Flag | Purpose |
|------|---------|
| `--max-budget 5.0` | Hard cap at $5 USD of LLM spend |
| `--max-turns 50` | Cap each agent at 50 LLM interactions |

Budget warnings are graduated:
- **70%**: "You've used 70% of your budget, start wrapping up lower-priority tasks"
- **85%**: "Budget nearly exhausted, finalize current work"
- **95%**: "Budget critical, call finish_scan immediately"
- **100%**: Force-stop all agents

### 7.7. Web Viewer Dashboard

`strix view` launches a local web dashboard with:

- **Overview**: Run status, severity breakdown
- **Vulnerabilities**: Each finding with details, PoC, remediation
- **Agent Graph**: Live visualization of the multi-agent team
- **Steering**: Send instructions to redirect agents mid-scan (interactive mode)
- **History**: Browse past runs
- **Reports**: Generate and email PDF reports

### 7.8. Key Dependencies

| Dependency | Version | Purpose |
|-----------|---------|---------|
| `openai-agents[litellm]` | 0.14.6 | Agent SDK (SandboxAgent, tools, sessions) |
| `openai` | ≥2.26, <2.45 | OpenAI API client |
| `litellm` | Latest | Multi-provider LLM abstraction |
| `docker` | ≥7.1 | Docker SDK for Python |
| `textual` | ≥6.0 | TUI framework |
| `rich` | Latest | Terminal formatting |
| `caido-sdk-client` | ≥0.2 | Caido proxy SDK |
| `reportlab` | ≥4.0 | PDF generation |
| `cvss` | ≥3.2 | CVSS score calculation |
| `pydantic` | ≥2.11 | Data validation |
| `cryptography` | ≥48, <49 | TLS/crypto operations |
| `jinja2` | (via agents SDK) | System prompt templating |

### 7.9. Telemetry & Privacy

- Telemetry is **opt-out**: `export STRIX_TELEMETRY=0`
- PostHog tracks: scan starts/ends, skills loaded, errors (no vulnerability data)
- Scarf tracks: install/usage metrics
- All scan data stays **local** — findings, reports, agent history never leave your machine
- The web viewer is bound to `127.0.0.1` with tokened URLs

### 7.10. Security Considerations

> ⚠️ **Important**: Only test applications you own or have explicit authorization to test.

- The Docker sandbox isolates agent actions from the host
- NET_ADMIN/NET_RAW capabilities are granted inside the container (needed for security tools)
- Container log size is capped to prevent disk exhaustion
- All HTTP traffic goes through the Caido proxy with CA certificates trusted in the container
- The agent runs as `pentester` user (non-root) inside the container, with `sudo` access

---

## Summary: What to Keep vs. What to Remove

### Essential (Cannot Remove)
- `strix/core/` — Execution engine
- `strix/agents/` — Agent construction
- `strix/config/` — Configuration
- `strix/runtime/` — Docker sandbox lifecycle
- `strix/tools/reporting/` — Vulnerability reporting
- `strix/tools/agents_graph/` — Multi-agent orchestration
- `strix/tools/finish/` — Scan lifecycle
- `strix/report/state.py` — Report management
- `strix/interface/main.py` — Entrypoint
- `containers/` — Docker image

### Optional but Recommended
- `strix/interface/tui/` — Interactive UI (remove for headless-only)
- `strix/interface/viewer/` — Web dashboard (remove for CLI-only)
- `strix/tools/web_search/` — OSINT (degrades without Perplexity key)
- `strix/skills/` individual skills — Remove specific skills you don't need
- `strix/report/sarif.py` — SARIF output (remove if not using GitHub code-scanning)

### Safely Removable
- `strix/telemetry/` — Analytics (disable with env var)
- `strix/interface/auth_cli.py` — ChatGPT subscription auth
- `strix/interface/update_check.py` — Auto-update
- `benchmarks/` — Performance testing
- `strix.spec` — PyInstaller build spec
- `scripts/` — Build/install scripts

---

*This report was generated by analyzing the complete Strix codebase (Python source, Dockerfile, documentation, tests, and configuration files). All file references point to the actual source code in the repository.*
