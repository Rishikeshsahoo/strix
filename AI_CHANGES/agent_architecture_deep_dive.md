# Strix Agent Architecture: Factory, Graph, and the 4 Phases

This document answers four precise questions about how Strix's multi-agent system works,
with exact code references throughout.

---

## Q1. Are All Agents Created Using the Same Factory Function?

**Yes.** There is exactly **one** factory function for all agents — root and children alike:

```python
# strix/agents/factory.py  L476-549
def build_strix_agent(
    *,
    name: str = "strix",
    skills: list[str] | None = None,
    is_root: bool,                        # ← the ONE flag that differentiates root from child
    scan_mode: str = "deep",
    is_whitebox: bool = False,
    interactive: bool = False,
    chat_completions_tools: bool = False,
    system_prompt_context: dict[str, Any] | None = None,
    extra_tools: Sequence[Tool] | None = None,
    instructions_override: str | None = None,
) -> SandboxAgent[Any]:
```

The **only difference** between root and child is the `is_root` flag, which controls a single tool swap:

```python
# factory.py  L511-515
if is_root:
    tools: list[Tool] = [*_BASE_TOOLS, *agent_tools, finish_scan]    # root gets finish_scan
else:
    tools = [*_BASE_TOOLS, *agent_tools, agent_finish]               # children get agent_finish
```

Everything else — system prompt, shell capability, filesystem capability, all 30 base tools — is identical between root and children. Children are differentiated only by the **skills** injected into their system prompt, and the **task** they are given to start with.

The **child factory closure** wraps this same function:

```python
# factory.py  L552-579
def make_child_factory(
    *,
    scan_mode: str = "deep",
    is_whitebox: bool = False,
    ...
) -> Any:
    def _factory(*, name: str, skills: list[str]) -> SandboxAgent[Any]:
        return build_strix_agent(           # ← calls the exact same function
            name=name,
            skills=skills,
            is_root=False,                  # always False for children
            scan_mode=scan_mode,
            ...
        )
    return _factory
```

This closure is pre-configured with scan-level settings (whitebox/blackbox, scan mode) and used by
`spawn_child_agent()` every time the root agent calls the `create_agent` tool at runtime.

---

## Q2. Where Are All Agents Created?

There are **two creation paths**, both ultimately calling `build_strix_agent()`:

### 2a. Root Agent — Created Statically in `runner.py`

**File**: [`strix/core/runner.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/core/runner.py)  
**Lines**: 281–291

```python
# runner.py  L281-291
root_agent = build_strix_agent(
    name="Strix",
    skills=skills,             # ← from scan_config (usually empty; scan mode skill is auto-injected)
    is_root=True,
    scan_mode=scan_mode,       # "quick" / "standard" / "deep"
    is_whitebox=is_whitebox,   # True if --target is a local repo
    interactive=interactive,
    chat_completions_tools=chat_completions_tools,
    system_prompt_context=root_context,
    instructions_override=root_instructions,
)
```

Created once, before the scan starts. Its agent ID (`root_id`) is assigned at `runner.py L215`:

```python
# runner.py  L215
root_id = uuid.uuid4().hex[:8]   # e.g. "a3f7c921"
```

Registered in the coordinator at `runner.py L294-300`:

```python
# runner.py  L294-300
await coordinator.register(
    root_id,
    "Strix",
    parent_id=None,             # ← None marks it as root
    task=root_task,
    skills=skills,
)
```

### 2b. Child Agents — Created Dynamically at Runtime via the `create_agent` Tool

**File**: [`strix/tools/agents_graph/tools.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/tools/agents_graph/tools.py)  
**Lines**: 364–472

When the root agent's LLM decides to spawn a specialist, it calls `create_agent` as a tool:

```python
# agents_graph/tools.py  L364-411
@function_tool(timeout=120)
async def create_agent(
    ctx: RunContextWrapper,
    name: str,          # e.g. "XSS Specialist"
    task: str,          # e.g. "Test all form inputs for reflected and stored XSS..."
    inherit_context: bool = True,
    skills: list[str] | None = None,   # e.g. ["xss", "business_logic"]
) -> str:
```

This tool calls `spawner()` — a reference to `spawn_child_agent()` injected into the context at `runner.py L331`:

```python
# agents_graph/tools.py  L443-450
result = await spawner(
    parent_ctx=inner,
    name=name,
    task=task,
    skills=skill_list,
    parent_history=parent_history,   # ← parent's current turn history (if inherit_context=True)
)
```

`spawn_child_agent()` in `execution.py L217-278` does the actual work:

```python
# execution.py  L238-270
child_id = uuid.uuid4().hex[:8]
child_agent = factory(name=name, skills=skills)   # ← factory is the make_child_factory closure
await coordinator.register(child_id, name, parent_id, task=task, skills=skills)

await _start_child_runner(
    parent_ctx=parent_ctx,
    coordinator=coordinator,
    run_config=run_config,           # ← same Docker container as root
    ...
    child_agent=child_agent,
    child_id=child_id,
    ...
)
```

The child is launched as a separate **`asyncio.Task`** running its own `run_agent_loop()`. The root
continues executing in parallel — it does NOT block waiting for the child unless it explicitly calls
`wait_for_message`.

### Summary

| Who | Created Where | When |
|-----|--------------|------|
| **Root agent** | `runner.py` L281–291 (static) | Once, before scan begins |
| **Child agents** | `agents_graph/tools.py` L364–472 → `execution.py` L217–278 (dynamic) | At runtime, decided by the LLM |
| **Resumed children** | `execution.py` L281–358 `respawn_subagents()` | On `--resume`, restores previous graph |

---

## Q3. How Are They Connected in a Graph?

The graph is maintained by `AgentCoordinator` in [`strix/core/agents.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/core/agents.py).

### 3a. The Graph Data Structure

The coordinator holds these dictionaries (all in-memory, snapshotted to `agents.json` after every change):

```python
# agents.py  L40-51
class AgentCoordinator:
    def __init__(self) -> None:
        self.statuses: dict[str, Status] = {}         # agent_id → "running"|"waiting"|"completed"|...
        self.parent_of: dict[str, str | None] = {}    # agent_id → parent_agent_id (or None for root)
        self.names: dict[str, str] = {}               # agent_id → "XSS Specialist"
        self.metadata: dict[str, dict[str, Any]] = {} # agent_id → {task, skills}
        self.pending_counts: dict[str, int] = {}      # agent_id → unread messages count
        self.errors: dict[str, str] = {}              # agent_id → error message if crashed/failed
        self.runtimes: dict[str, AgentRuntime] = {}   # agent_id → {session, task, stream, wake}
```

**`parent_of`** is the adjacency map — it IS the graph. `parent_of[child_id] = parent_id`.
Root has `parent_of[root_id] = None`.

Every call to `register()` adds one node to this graph:

```python
# agents.py  L138-158
async def register(
    self,
    agent_id: str,
    name: str,
    parent_id: str | None,       # ← this one field defines the edge
    *,
    task: str | None = None,
    skills: list[str] | None = None,
) -> None:
    async with self._lock:
        self.statuses[agent_id] = "running"
        self.parent_of[agent_id] = parent_id     # ← edge is just this dict entry
        self.names[agent_id] = name
        ...
    await self._maybe_snapshot()                 # ← writes agents.json immediately
```

### 3b. Visualizing the Graph (`view_agent_graph` tool)

Any agent can call `view_agent_graph` to get a live tree render:

```python
# agents_graph/tools.py  L69-118
@function_tool(timeout=30)
async def view_agent_graph(ctx: RunContextWrapper) -> str:
    parent_of, statuses, names, _ = await coordinator.graph_snapshot()

    def render(aid: str, depth: int) -> None:
        status = statuses.get(aid, "?")
        marker = "  ← you" if aid == me else ""
        lines.append(f"{'  ' * depth}- {names.get(aid, aid)} ({aid}) [{status}]{marker}")
        for child, p in parent_of.items():
            if p == aid:
                render(child, depth + 1)     # ← recursive tree walk using parent_of dict

    roots = [aid for aid, parent in parent_of.items() if parent is None]
    for root in roots:
        render(root, 0)
```

Example output during a real scan:
```
- Strix (a3f7c921) [waiting]
  - Recon Agent (b12d4e88) [running]  ← you
  - XSS Specialist (c9f20a11) [running]
    - DOM XSS Deep Dive (d441bb03) [waiting]
  - Auth Specialist (e55cc7f2) [completed]
```

The tree can be **arbitrarily deep** — a child can spawn its own children with `create_agent`, and
those grandchildren are registered with `parent_id = child_id`.

### 3c. Agent Communication via the Graph

Agents communicate by sending messages into each other's **SDK sessions** (the LLM conversation history):

```python
# agents.py  L203-236
async def send(self, target_agent_id: str, message: dict[str, Any]) -> bool:
    ...
    async with session_write_lock(session):
        await session.add_items([self._message_to_session_item(message)])
    # ← appends to the target's SQLite LLM history; target sees it on next LLM call

    self.pending_counts[target_agent_id] += 1
    self.runtimes[target_agent_id].wake.set()  # ← wakes a parked agent immediately
```

When message arrives it's formatted as a user-role item in the target's session:

```python
# agents.py  L339-356
# e.g. sender is child agent "c9f20a11" named "XSS Specialist"
{
    "role": "user",
    "content": "[Message from XSS Specialist (c9f20a11) | type=completion | priority=high]\n
                == Completion report from XSS Specialist (c9f20a11) ==\n
                Status: SUCCESS\n
                ...",
}
```

**Agent lifecycle tools** drive completion flow:

- Child calls `agent_finish` → sends completion report to `parent_id` → sets own status `"completed"` ([`agents_graph/tools.py` L476–589](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/tools/agents_graph/tools.py#L476-L589))
- Root calls `finish_scan` → generates executive report → sets own status `"completed"`
- Root can force-stop a child with `stop_agent` → uses `RunResultStreaming.cancel(mode="after_turn")` ([`agents_graph/tools.py` L592–686](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/tools/agents_graph/tools.py#L592-L686))

### 3d. Graph Persistence (Resume Support)

Every state change calls `_maybe_snapshot()` which atomically writes `agents.json`:

```python
# agents.py  L395-415
async def _maybe_snapshot(self) -> None:
    data = await self.snapshot()
    # data = {statuses, parent_of, names, metadata, pending_counts, errors, budget flags}
    payload = json.dumps(data, ...)
    with tempfile.NamedTemporaryFile(...) as tmp:
        tmp.write(payload)
    tmp_path.replace(path)    # ← atomic rename; never leaves a corrupt file
```

On `--resume`, `restore()` re-hydrates the full graph from this JSON:

```python
# agents.py  L381-393
async def restore(self, snap: dict[str, Any]) -> None:
    async with self._lock:
        self.statuses = dict(snap.get("statuses", {}))
        self.parent_of = dict(snap.get("parent_of", {}))
        self.names = dict(snap.get("names", {}))
        ...
```

---

## Q4. How Do They Achieve the 4 Phases?

> **Key insight**: The "4 phases" are not hardcoded in Python. They are **instructions injected into the LLM's system prompt** via the scan mode skill. The LLM then decides how to execute each phase — which tools to use, which agents to spawn, in what order.

### Where the Phase Instructions Come From

**File**: [`strix/skills/scan_modes/deep.md`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/skills/scan_modes/deep.md) (full scan mode, 164 lines)

This markdown file is loaded as a skill and rendered into the root agent's system prompt. It contains all phase instructions. Here is the actual structure from the file:

```markdown
# deep.md  (L14-164)

## Phase 1: Exhaustive Reconnaissance
  - Map every file, module, and code path (whitebox)
  - Exhaustive subdomain enumeration, full port scanning (blackbox)
  - semgrep, ast-grep, gitleaks, trufflehog, trivy fs
  ...

## Phase 2: Business Logic Deep Dive
  - Map user flows, state machines, trust boundaries, invariants
  - Use every user type to understand full data lifecycle
  ...

## Phase 3: Comprehensive Attack Surface Testing
  - Input Handling: injection types, encoding bypasses, boundary conditions
  - Authentication & Session: JWT, OAuth, brute force, MFA bypass
  - Access Control: IDOR, HTTP method tampering
  - File Operations: upload bypass, path traversal, XXE
  - Business Logic: race conditions, workflow bypass, TOCTOU
  - Advanced: HTTP smuggling, cache poisoning, prototype pollution
  ...

## Phase 4: Vulnerability Chaining
  - Combine info disclosure with access control bypass
  - Chain SSRF to internal services
  - Cross component boundaries: user → admin, read → write
  ...

## Phase 5: Persistent Testing
  - When initial attempts fail: research bypasses, try alternatives
  ...

## Phase 6: Comprehensive Reporting
  - Document every confirmed vuln with full details
  - Include all severity levels (low findings may enable chains)
  ...

## Agent Strategy          ← THIS is how parallelism maps to phases
  After reconnaissance, decompose hierarchically:
  1. Component level  - Auth System, Payment Gateway, Admin Panel
  2. Feature level    - Login Form, Registration API, Password Reset
  3. Vulnerability level - SQLi Agent, XSS Agent, Auth Bypass Agent

  Spawn specialized agents at each level.
  Do NOT overload a single agent with multiple vulnerability types.
  Each agent focuses on one specific area or vulnerability type.
  Creates a massive parallel swarm covering every angle.
```

The quick scan mode ([`quick.md`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/skills/scan_modes/quick.md)) condenses this to 3 phases:

```markdown
## Phase 1: Rapid Orientation   → focus on recent git diffs, changed files only
## Phase 2: High-Impact Targets → auth bypass, IDOR, RCE, SQLi, SSRF, secrets (in priority order)
## Phase 3: Validation          → confirm exploitability with minimal PoC
```

### How the Phases Map to Agent Roles and Tools

This table shows how the LLM translates each phase instruction into concrete actions:

| Phase | What the LLM Decides | Concrete Actions |
|-------|---------------------|------------------|
| **Phase 1: Reconnaissance** | Run broad recon tools, map attack surface | Shell: `subfinder -d target.com`, `nmap -sS`, `katana`, `httpx`, `ffuf`, `semgrep`, `trufflehog`, `gitleaks`, `trivy fs` |
| **Phase 2: Vuln Discovery** | Spawn specialist children for parallel testing | `create_agent("XSS Specialist", skills=["xss"])`, `create_agent("SQLi Tester", skills=["sql_injection"])` |
| **Phase 3: Exploitation/Validation** | Write and run PoCs inside Docker sandbox | Shell: Python PoC scripts, `sqlmap`, `jwt_tool`; Browser: XSS validation; Proxy: `repeat_request` with payloads |
| **Phase 4: Reporting** | File each confirmed finding formally | `create_vulnerability_report(title=..., cvss_breakdown=..., poc_script_code=..., code_locations=...)` |

### The Actual Execution Flow During a Deep Scan

```
Root Agent starts with task: "Pentest https://target.com"
│
│  ← system prompt has deep.md skill injected
│
├── [Phase 1] Root does recon itself:
│   shell: subfinder, nmap, httpx, katana, ffuf
│   shell: semgrep, trufflehog (if source available)
│   → builds map of attack surface
│
├── [Phase 2] Root spawns specialists (LLM decides decomposition):
│   create_agent("Auth Specialist",    skills=["authentication_jwt", "idor"])
│   create_agent("Injection Tester",  skills=["sql_injection", "nosql_injection", "ssti"])
│   create_agent("XSS Specialist",    skills=["xss", "business_logic"])
│   create_agent("Recon Deep Dive",   skills=["asset_discovery"])
│   wait_for_message(timeout_seconds=600)   ← parks root, children run in parallel
│
├── [Phase 3] Each child runs its own exploit/validate loop:
│   Auth Specialist:
│     shell: jwt_tool -d token.jwt  (JWT decode/attack)
│     proxy: repeat_request with modified Authorization header
│     browser: test login bypass
│     create_vulnerability_report(...)    ← files finding if confirmed
│     agent_finish(result_summary=...)    ← sends report to root's inbox
│
│   XSS Specialist:
│     proxy: list_requests → find reflected params
│     browser: inject <script>alert(1)</script>
│     create_vulnerability_report(...)
│     agent_finish(...)
│
├── [Root wakes from wait_for_message, reads child completion reports]
│
├── [Phase 4] Root calls finish_scan:
│   finish_scan(
│       summary="Found 3 critical, 2 high vulnerabilities...",
│       ...
│   )
│   → Triggers: write executive_report.md, findings.sarif, vulnerabilities.csv
│   → Container teardown
```

### The Skill Injection Mechanism

Skills are loaded and rendered into the system prompt via Jinja2:

```python
# strix/agents/prompt.py  (simplified)
def render_system_prompt(
    skills: list[str] | None,
    scan_mode: str,
    ...
) -> str:
    loaded_skills = load_skills(skills)          # loads .md files from strix/skills/
    scan_mode_skill = load_skill(scan_mode)      # loads deep.md / standard.md / quick.md

    return jinja_template.render(
        skills=loaded_skills,
        scan_mode_skill=scan_mode_skill,
        is_root=is_root,
        is_whitebox=is_whitebox,
        ...
    )
```

For a child agent named "XSS Specialist" with `skills=["xss", "business_logic"]`, the injected
content comes from:
- [`strix/skills/vulnerabilities/xss.md`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/skills/vulnerabilities/xss.md) — XSS attack techniques, bypasses, payloads
- [`strix/skills/vulnerabilities/business_logic.md`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/skills/vulnerabilities/business_logic.md) — logic flaws, state manipulation, race conditions

This transforms the child from a generic LLM into a narrow specialist with deep, curated knowledge
for exactly those vulnerability types.

---

## Complete Picture: Answering All 4 Questions Together

```
                ┌────────────────────────────────────────┐
                │         build_strix_agent()            │
                │  factory.py L476  (ONE function)       │
                │                                        │
                │  is_root=True  →  gets finish_scan     │
                │  is_root=False →  gets agent_finish    │
                └─────────────────┬──────────────────────┘
                                  │
              ┌───────────────────┴───────────────────┐
              │                                       │
    [STATIC] runner.py L281            [DYNAMIC] agents_graph/tools.py L364
    root_agent = build_strix_agent(    create_agent tool called by LLM
        name="Strix",                  → spawner() → spawn_child_agent()
        is_root=True,                  → factory(name=..., skills=[...])
        skills=[],                     → build_strix_agent(is_root=False)
        scan_mode="deep",
    )

              │                                       │
              └─────────────────┬─────────────────────┘
                                │
                     AgentCoordinator                  [agents.py]
                     ┌──────────────────────────┐
                     │ parent_of = {             │
                     │   "a3f7c921": None,       │ ← root
                     │   "b12d4e88": "a3f7c921", │ ← child of root
                     │   "c9f20a11": "a3f7c921", │ ← child of root
                     │   "d441bb03": "c9f20a11", │ ← grandchild
                     │ }                         │
                     │                           │
                     │ send() → appends to       │
                     │  target's SQLite session  │ ← messages are LLM history items
                     │ wait_for_message() →      │
                     │  asyncio.Event.wait()     │ ← parking mechanism
                     └──────────────────────────┘
                                │
                     4 Phases driven by LLM
                     reading deep.md skill        [skills/scan_modes/deep.md]
                     injected into system prompt
                     ┌──────────────────────────────────────────┐
                     │ Phase 1: Recon (shell tools)             │
                     │ Phase 2: Spawn specialists (create_agent)│
                     │ Phase 3: Exploit/Validate (browser/proxy)│
                     │ Phase 4: Report (create_vulnerability_   │
                     │          report + finish_scan)           │
                     └──────────────────────────────────────────┘
```

---

## Key File Reference Map

| What | File | Lines |
|------|------|-------|
| Single factory for all agents | `strix/agents/factory.py` | L476–549 |
| Child factory closure | `strix/agents/factory.py` | L552–579 |
| Root agent creation | `strix/core/runner.py` | L281–300 |
| `create_agent` tool (dynamic child creation) | `strix/tools/agents_graph/tools.py` | L364–472 |
| `spawn_child_agent()` (actual child launch) | `strix/core/execution.py` | L217–278 |
| `AgentCoordinator` graph state | `strix/core/agents.py` | L37–421 |
| `register()` — adds node + edge to graph | `strix/core/agents.py` | L138–158 |
| `send()` — message delivery between agents | `strix/core/agents.py` | L203–236 |
| `graph_snapshot()` — read the graph | `strix/core/agents.py` | L328–337 |
| `view_agent_graph` tool — tree render | `strix/tools/agents_graph/tools.py` | L69–118 |
| `agent_finish` tool — child lifecycle end | `strix/tools/agents_graph/tools.py` | L475–589 |
| `stop_agent` tool — force-stop child | `strix/tools/agents_graph/tools.py` | L592–686 |
| Deep scan phase instructions (injected into LLM) | `strix/skills/scan_modes/deep.md` | L1–164 |
| Quick scan phase instructions | `strix/skills/scan_modes/quick.md` | L1–69 |
| Graph snapshot to disk (resume support) | `strix/core/agents.py` | L395–415 |
| Graph restore on `--resume` | `strix/core/agents.py` | L381–393 |
