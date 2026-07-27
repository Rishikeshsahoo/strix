# How the Docker Container is Handed Over to an Agent

This document traces **the exact code path** from spinning up a Docker container to the AI agent executing shell commands inside it — with precise file paths and line numbers.

---

## The Core Insight: Separation of Concerns

The Docker container and the agent are built **completely independently** and only joined at the moment of execution. This is the central design:

```
┌─────────────────────┐          ┌─────────────────────┐
│   SandboxAgent       │          │  Docker Container    │
│  (pure blueprint)   │          │  (live process)      │
│  - system prompt    │          │  - Kali Linux        │
│  - tools list       │          │  - Caido proxy       │
│  - capabilities     │          │  - All sec tools     │
└──────────┬──────────┘          └──────────┬──────────┘
           │                                │
           └──────────────┬─────────────────┘
                          │
                 Runner.run_streamed()
                 (passes RunConfig + context)
                          │
                 SDK binds capabilities
                 to live Docker session
```

---

## Step-by-Step Code Trace

### Step 1 — `session_manager.create_or_reuse()` — Spin Up the Container

**File**: [`strix/runtime/session_manager.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/runtime/session_manager.py)  
**Lines**: 70–147

```python
# session_manager.py L70-85
async def create_or_reuse(
    scan_id: str,
    *,
    image: str,
    local_sources: list[dict[str, Any]],
) -> dict[str, Any]:
    cached = _SESSION_CACHE.get(scan_id)
    if cached is not None:
        logger.info("Reusing existing sandbox session for scan %s", scan_id)
        return cached      # ← same container reused if already running
    ...
```

This function builds a `Manifest` object that describes what should be inside the container — which files to copy, which env vars to set:

```python
# session_manager.py L94-107
container_caido_url = f"http://127.0.0.1:{_CONTAINER_CAIDO_PORT}"
manifest = Manifest(
    entries=entries,                       # ← local source code to copy in
    environment=Environment(
        value={
            "PYTHONUNBUFFERED": "1",
            "HOST_GATEWAY": "host.docker.internal",
            "http_proxy": container_caido_url,   # ← all HTTP traffic → Caido
            "https_proxy": container_caido_url,
            "ALL_PROXY": container_caido_url,
            "NO_PROXY": "localhost,127.0.0.1",
        },
    ),
)
```

Then it calls the runtime backend (always Docker) to actually create the container:

```python
# session_manager.py L118-124
client, session = await backend(
    image=image,                          # ← e.g. "ghcr.io/usestrix/strix-sandbox:1.0.0"
    manifest=manifest,
    exposed_ports=(_CONTAINER_CAIDO_PORT,),  # ← expose Caido on 48080
    bind_mounts=bind_mounts,
)
```

> **`backend()`** calls `StrixDockerSandboxClient.create()` which pulls the image if needed, runs `docker container create`, then `docker container start`.  
> See: [`strix/runtime/docker_client.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/runtime/docker_client.py) L156–253

After Caido starts inside the container, it is bootstrapped via the Python SDK:

```python
# session_manager.py L129-138
caido_endpoint = await session.resolve_exposed_port(_CONTAINER_CAIDO_PORT)
host_caido_url = f"{scheme}://{caido_endpoint.host}:{caido_endpoint.port}"

caido_client = await bootstrap_caido(
    session,
    host_url=host_caido_url,
    container_url=container_caido_url,
)
```

Everything is returned as a **bundle dict**:

```python
# session_manager.py L140-147
bundle = {
    "client": client,          # ← StrixDockerSandboxClient  (manages container lifecycle)
    "session": session,        # ← DockerSandboxSession       (executes inside container)
    "caido_client": caido_client,   # ← Caido Python SDK      (HTTP proxy control)
}
_SESSION_CACHE[scan_id] = bundle   # ← cached; reused if scan resumes
return bundle
```

---

### Step 2 — `run_strix_scan()` — Create the `RunConfig` and `context`

**File**: [`strix/core/runner.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/core/runner.py)  
**Lines**: 217–333

The bundle is received and the two critical structures are built:

#### 2a — `RunConfig` wraps the container for the OpenAI Agents SDK

```python
# runner.py L217-260
bundle = await session_manager.create_or_reuse(
    scan_id,
    image=image,
    local_sources=local_sources or [],
)

...

run_config = RunConfig(
    model=resolved_model,               # ← e.g. "openai/gpt-5.4"
    model_provider=StrixProvider(),
    model_settings=model_settings,
    sandbox=SandboxRunConfig(           # ← THIS is the Docker handover
        client=bundle["client"],        # ← StrixDockerSandboxClient
        session=bundle["session"],      # ← DockerSandboxSession
    ),
    trace_include_sensitive_data=False,
)
```

> `RunConfig` is the OpenAI Agents SDK's per-run configuration object. The `SandboxRunConfig` inside it is **the exact hook** the SDK uses to bind `Shell` and `Filesystem` capabilities to a live container. Without this, the SDK does not know where to execute commands.

#### 2b — `context` dict gives custom tools direct access

```python
# runner.py L324-333
context: dict[str, Any] = {
    "coordinator": coordinator,
    "sandbox_session": bundle["session"],    # ← DockerSandboxSession (direct ref)
    "caido_client": bundle["caido_client"],  # ← for proxy tools
    "agent_id": root_id,
    "parent_id": None,
    "interactive": interactive,
    "spawn_child_agent": spawn_child_agent,
    "max_context_images": settings.runtime.max_context_images,
}
```

> Every `@function_tool` decorated tool function receives the `context` dict via `RunContextWrapper`. Proxy tools (`list_requests`, `repeat_request`, etc.) read `context["caido_client"]` to talk to Caido. Shell-level tools use `context["sandbox_session"]` directly.

---

### Step 3 — `build_strix_agent()` — Build the Agent (No Container Inside)

**File**: [`strix/agents/factory.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/agents/factory.py)  
**Lines**: 476–549

The agent is constructed entirely **without** a reference to the container:

```python
# factory.py L531-549
return SandboxAgent(
    name=name,
    instructions=instructions,    # ← rendered Jinja2 system prompt
    tools=tools,                  # ← 30+ function_tool decorated functions
    tool_use_behavior=_finish_tool_use_behavior,
    model=None,                   # ← model comes from RunConfig at runtime, not here
    capabilities=[
        Filesystem(               # ← DECLARES "I need filesystem tools"
            configure_tools=_make_filesystem_configurator(
                chat_completions=chat_completions_tools,
            ),
        ),
        Shell(                    # ← DECLARES "I need shell tools"
            configure_tools=_make_shell_configurator(
                chat_completions=chat_completions_tools,
            ),
        ),
    ],
)
```

`Filesystem` and `Shell` are **capability declarations**, not live connections. They tell the SDK: _"when you run this agent, inject filesystem and shell tools backed by whatever sandbox session is in `RunConfig`."_

> The `configure_tools` callbacks (via `_make_filesystem_configurator` and `_make_shell_configurator`) adjust tool parameters (strict JSON schema, output limits) but don't touch the underlying container connection.

The root agent is built at runner.py L281–291:

```python
# runner.py L281-291
root_agent = build_strix_agent(
    name="Strix",
    skills=skills,
    is_root=True,
    scan_mode=scan_mode,
    is_whitebox=is_whitebox,
    interactive=interactive,
    chat_completions_tools=chat_completions_tools,
    system_prompt_context=root_context,
    instructions_override=root_instructions,
)
```

Child agents are built via a **factory closure** captured at runner.py L302–308:

```python
# runner.py L302-308
child_agent_builder = make_child_factory(
    scan_mode=scan_mode,
    is_whitebox=is_whitebox,
    interactive=interactive,
    chat_completions_tools=chat_completions_tools,
    system_prompt_context=scope_context,
)
```

The factory closure (`factory.py L567-578`) builds a new `SandboxAgent` for every child on demand, with the **same `run_config`** (same container) passed through to `spawn_child_agent`:

```python
# factory.py L567-578
def _factory(*, name: str, skills: list[str]) -> SandboxAgent[Any]:
    return build_strix_agent(
        name=name,
        skills=skills,
        is_root=False,          # ← child agent gets agent_finish not finish_scan
        scan_mode=scan_mode,
        is_whitebox=is_whitebox,
        interactive=interactive,
        chat_completions_tools=chat_completions_tools,
        system_prompt_context=system_prompt_context,
    )
```

---

### Step 4 — `run_agent_loop()` → `_run_cycle()` — Binding Happens Here

**File**: [`strix/core/execution.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/core/execution.py)

#### 4a — `run_agent_loop()` dispatches to interactive or non-interactive cycle

```python
# execution.py L154-181 (simplified)
if interactive:
    result = await _run_cycle(
        agent,
        coordinator,
        agent_id,
        input_data=initial_input,
        run_config=run_config,      # ← RunConfig with Docker session
        context=context,            # ← context dict with sandbox_session
        ...
    )
else:
    result = await _run_noninteractive_until_lifecycle(
        agent,
        coordinator,
        agent_id,
        initial_input=initial_input,
        run_config=run_config,      # ← same
        context=context,            # ← same
        ...
    )
```

#### 4b — `_run_cycle()` calls `Runner.run_streamed()` — The Binding Moment

```python
# execution.py L465-473
stream = Runner.run_streamed(
    agent,              # ← the SandboxAgent blueprint
    input=input_data,
    run_config=run_config,   # ← RunConfig containing DockerSandboxSession
    context=context,         # ← dict with sandbox_session, caido_client
    max_turns=max_turns,
    session=session,         # ← SQLite history session (NOT Docker — this is LLM history)
    hooks=hooks,
)
```

> This is the exact moment the container is bound to the agent.  
> `Runner.run_streamed()` is from the **OpenAI Agents SDK** (`agents.run`). Internally, it:  
> 1. Sees `Filesystem` and `Shell` in `agent.capabilities`  
> 2. Reads `run_config.sandbox` → `SandboxRunConfig(client=..., session=...)`  
> 3. Instantiates actual tool implementations (e.g., `exec_command`, `read_file`, `write_file`) backed by the live `DockerSandboxSession`  
> 4. Merges those SDK tools with `agent.tools` (the custom `@function_tool` ones)  
> 5. Starts the LLM ↔ tool execution loop, streaming events back  

The event loop then runs:

```python
# execution.py L476-484
async for event in stream.stream_events():
    if event_sink is not None:
        event_sink(agent_id, event)   # ← routes events to TUI/CLI display

if stream.run_loop_exception is not None:
    raise stream.run_loop_exception
```

---

### Step 5 — Child Agent Spawning — Same Container, New Agent

**File**: [`strix/core/execution.py`](file:///Users/rishikeshsahoo/Desktop/work/strix/strix/core/execution.py)  
**Lines**: 217–278

When the root agent calls the `create_agent` tool, `spawn_child_agent()` runs:

```python
# execution.py L238-270
child_id = uuid.uuid4().hex[:8]
child_agent = factory(name=name, skills=skills)   # ← builds fresh SandboxAgent
await coordinator.register(child_id, name, parent_id, task=task, skills=skills)

await _start_child_runner(
    parent_ctx=parent_ctx,       # ← parent's context (contains sandbox_session)
    coordinator=coordinator,
    agents_db_path=agents_db_path,
    sessions_to_close=sessions_to_close,
    run_config=run_config,       # ← SAME RunConfig as root → same Docker container
    max_turns=max_turns,
    ...
)
```

**The same `run_config` is passed to every child agent.** All agents — root and children — share the **same Docker container**. They each get their own:
- Fresh `SandboxAgent` object (built by the factory closure)
- Own `SQLiteSession` for LLM history (a new row in `agents.db`)
- Own `asyncio.Task` running their `run_agent_loop()` in parallel

But they all call `Runner.run_streamed(agent, run_config=run_config, ...)` with the same `run_config`, which means they all execute inside the same Kali Linux container.

---

## Complete Flow Diagram

```
run_strix_scan()                             [runner.py L108]
│
├── session_manager.create_or_reuse()        [session_manager.py L70]
│   ├── build Manifest (files + env vars)    [session_manager.py L95-107]
│   ├── backend() → StrixDockerSandboxClient [docker_client.py L156]
│   │   └── _create_container()
│   │       ├── pull image if missing
│   │       ├── docker container create
│   │       │   ├── cap_add: NET_ADMIN, NET_RAW
│   │       │   ├── extra_hosts: host.docker.internal
│   │       │   └── command: ["tail", "-f", "/dev/null"]
│   │       └── docker container start
│   │           └── docker-entrypoint.sh runs:
│   │               ├── starts caido-cli on :48080
│   │               ├── configures system-wide proxy
│   │               └── adds CA cert to browser trust
│   ├── bootstrap_caido()                    [caido_bootstrap.py]
│   └── returns bundle {client, session, caido_client}
│
├── RunConfig(sandbox=SandboxRunConfig(      [runner.py L254-260]
│       client=bundle["client"],
│       session=bundle["session"]
│   ))
│
├── context = {sandbox_session, caido_client, ...} [runner.py L324-333]
│
├── build_strix_agent()                      [factory.py L476]
│   └── SandboxAgent(                        [factory.py L531]
│       capabilities=[Filesystem(), Shell()] ← no live connection yet
│   )
│
└── run_agent_loop()                         [execution.py L99]
    └── _run_cycle()                         [execution.py L434]
        └── Runner.run_streamed(             [execution.py L465]
                agent,                      ← the blueprint
                run_config=run_config,      ← SDK reads SandboxRunConfig here
                context=context,            ← custom tools read caido_client here
            )
            └── SDK BINDS capabilities to session ← THE ACTUAL HANDOVER
                ├── Shell tools → session.exec()
                └── Filesystem tools → session.read/write()
```

---

## Why This Design Works

| Property | Result |
|----------|--------|
| Agent is a stateless blueprint | Can be rebuilt identically for `--resume` without re-creating the container |
| Container ref lives only in `RunConfig` | Swapping the container (e.g., replacing a crashed one) doesn't touch the agent object |
| Context dict provides custom tool access | Proxy tools, Caido tools, and inter-agent tools all access the container session via `ctx.context["sandbox_session"]` without going through the SDK's `SandboxRunConfig` |
| All agents share one `run_config` | Root + all children all execute in the **same** Docker container, sharing the Caido proxy's traffic history and the `/workspace` filesystem |
| `_SESSION_CACHE` in `session_manager.py` | The container is created **once** and reused across the full lifetime of the scan — including after a resume |

---

## Key File Reference Map

| What | File | Lines |
|------|------|-------|
| Container creation | `strix/runtime/session_manager.py` | L70–147 |
| Custom Docker client (capabilities/caps) | `strix/runtime/docker_client.py` | L156–253 |
| Container entrypoint (Caido startup) | `containers/docker-entrypoint.sh` | L1–116 |
| `RunConfig` + `SandboxRunConfig` assembly | `strix/core/runner.py` | L254–260 |
| `context` dict assembly | `strix/core/runner.py` | L324–333 |
| `SandboxAgent` declaration (no container) | `strix/agents/factory.py` | L531–549 |
| Child agent factory closure | `strix/agents/factory.py` | L552–580 |
| `run_agent_loop()` dispatch | `strix/core/execution.py` | L99–215 |
| `_run_cycle()` + `Runner.run_streamed()` | `strix/core/execution.py` | L434–589 |
| Child agent spawning | `strix/core/execution.py` | L217–278 |
