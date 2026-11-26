# Multi-Agent Coding System (`Claude -> Agy -> Codex`)

A zero-dependency Python orchestrator that coordinates three locally installed AI coding CLIs in a closed-loop engineering pipeline:

1. **Claude (`claude`, model `claude-opus-5-5`) — Planner / Architect** (`agents/claude_agent.py`): Runs read-only (`--permission-mode plan`) to analyze the repository and produce a concrete implementation plan.
2. **Agy (`agy`, model `gemini-4-neon`) — Coder / Implementer** (`agents/gemini_agent.py`): Runs non-interactively (`--print --mode accept-edits`) to implement Claude's plan and fix any issues raised on subsequent iterations.
3. **Codex (`codex`, model `gpt-6-luna`) — Code Reviewer** (`agents/codex_agent.py`): Runs in strict read-only sandbox mode (`codex exec --sandbox read-only --output-schema ...`) to audit the full Git diff (tracked + untracked files) and automated test output, returning a structured JSON verdict (`approved`, `summary`, `issues`).

## Workflow Architecture

```text
User Task
   │
   ▼
[GitManager] Create isolated feature branch (multi-agent/<slug>-<timestamp>)
   │
   ▼
[ClaudeAgent] Read-only architectural plan (`claude -p --permission-mode plan`)
   │
   ▼
┌──────────────────── Iteration Loop (1..MAX_ITERATIONS) ────────────────────┐
│                                                                            │
│  [GeminiAgent / Agy] Implement plan (iter 1) or fix feedback (iter 2+)     │
│          │                                                                 │
│          ▼                                                                 │
│  [TestRunner] Auto-detect or run configured test suite                     │
│          │                                                                 │
│          ▼                                                                 │
│  [GitManager] Capture full diff (staged + unstaged + new untracked files)  │
│          │                                                                 │
│          ▼                                                                 │
│  [CodexAgent] Read-only JSON-schema code review (`codex exec`)             │
│          │                                                                 │
│          ├── Tests pass AND Codex approves (no critical/major) ──► DONE    │
│          └── Otherwise ──► feed failures + review issues back to Agy       │
└────────────────────────────────────────────────────────────────────────────┘
   │
   ▼
Persist complete JSON transcript to `<repo>/.multi-agent-runs/run-*.json`
```

## Project Layout

- `main.py` — CLI entrypoint (`--check`, `--dry-run`, `--repo`, `--test-cmd`, `--max-iterations`, `--auto-commit`, etc.)
- `.env` — Configuration for CLI binary paths, optional model/effort overrides, timeouts, and workflow defaults
- `orchestrator/state.py` — Dataclasses for config, agent outputs, test results, review verdicts, JSON persistence, and stdlib `.env` loader
- `orchestrator/workflow.py` — `MultiAgentWorkflow` closed-loop orchestrator
- `agents/base.py` — Shared Windows-safe subprocess runner, PATH resolution, and JSON extraction
- `agents/claude_agent.py` — Claude CLI planner wrapper
- `agents/gemini_agent.py` — Agy CLI coder wrapper (`GeminiAgent` / `AgyAgent`)
- `agents/codex_agent.py` — Codex CLI reviewer wrapper with enforced JSON schema
- `tools/git_manager.py` — Git branch isolation, repo snapshots, full diffs (including untracked files), and checkpoint commits
- `tools/test_runner.py` — Auto-detecting test runner (`pytest`, `unittest`, `npm test`, `cargo test`, `go test`)
- `tools/console.py` — ANSI colors (with Windows console support) and the purple AYB MAS banner
- `tools/auth.py` — Password gate (salted PBKDF2 hash, `MAS_PASSWORD` override)
- `pyproject.toml` — Packaging metadata that defines the `mas` command
- `tools/sandbox.py` — Builds the Docker image and runs each task in a fresh, locked-down container
- `docker/Dockerfile`, `docker/entrypoint.sh` — The sandbox image and its API-key login setup
- `tests/test_sandbox.py` — Unit tests for the `docker run` command (no Docker needed)
- `tests/test_system.py` — Automated unit tests (stdlib `unittest`, zero external dependencies)

## Install as the `mas` command

The project installs as a command-line tool named `mas` with [uv](https://docs.astral.sh/uv/). It is an editable install, so code changes apply immediately without reinstalling:

```powershell
uv tool install --editable C:\multi-agent-system --python 3.15
```

`mas` then works from any `cmd` or PowerShell window. Settings are always read from the `.env` in this project folder, and `--repo` defaults to the folder you run `mas` from.

To uninstall: `uv tool uninstall ayb-mas`

### Password

Every command except `mas --help` asks for the access password. Only a salted hash is stored, in `tools/auth.py`; the docstring there shows how to change it. For scripts, set the `MAS_PASSWORD` environment variable to skip the prompt.

### Colors

On launch `mas` prints a purple **AYB MAS** banner, and the command name is shown in purple in help, usage and error output. Colors are only used in an interactive terminal. Set `NO_COLOR=1` to disable them, or `FORCE_COLOR=1` to force them.

### Docker sandbox

Add `--docker` to any command to run it inside a container instead of directly on your PC:

```powershell
mas "Add rate limiting" --docker
mas --check --docker
```

- **Isolation.** The container only sees the target repo (read-write), the `.env` settings file and the task file (both read-only). It runs as a non-root user with all Linux capabilities dropped, `no-new-privileges`, and CPU, memory and process limits. It cannot see your home folder, SSH keys or agent logins.
- **Syscall filter.** `docker/seccomp.json` is Docker's default seccomp profile (from `moby/profiles` tag `seccomp/v0.1.0`) plus one rule allowing `clone`, `unshare`, `setns`, `mount`, `umount2` and `pivot_root`. Codex needs these to build its own read-only sandbox for the reviewer; with Docker's stock profile that sandbox cannot start and every review would fail. Everything else the stock profile blocks, such as eBPF, kernel modules and ptrace, stays blocked.
- **Fresh environment for every task.** Each run starts a new container and deletes it when the run ends (`docker run --rm`).
- **Same setup everywhere.** `docker/Dockerfile` builds one image with Python, git, Node, Claude Code and Codex at pinned versions, plus Antigravity. The Antigravity installer has no documented way to pin a version, so to make every machine identical, build the image once and share it with `docker save` / `docker load` or a registry.

The image builds automatically on first use. Rebuild it after changing the code or the pinned versions:

```powershell
mas --docker-build
```

Inside the container the agents log in with API keys, never with your personal sign-ins. Set them in your environment or the `.env` file; they are passed to the container by name, so they never appear on a command line:

```
ANTHROPIC_API_KEY=...   # Claude Code
OPENAI_API_KEY=...      # Codex
GEMINI_API_KEY=...      # Antigravity (the container also switches it to API-key mode)
```

Optional overrides: `MAS_DOCKER_IMAGE` (default `ayb-mas:latest`), `MAS_DOCKER_CPUS` (default `2`), `MAS_DOCKER_MEMORY` (default `4g`), `MAS_DOCKER_PIDS` (default `512`). Your host git name and email are passed in so `--auto-commit` works. The container needs internet access to reach the model services. The image includes Python and pytest only, so a target repo's own dependencies are not installed.

## Usage

Run `mas --help` for all options, examples and tips.

### 1. Check Environment Readiness
```powershell
mas --check --repo C:\path\to\target-project
```

### 2. Dry-Run (Verify Wiring Without Calling CLIs or Modifying Files)
```powershell
mas "Add a healthcheck endpoint" --repo C:\path\to\target-project --dry-run --verbose
```

### 3. Run a Live Multi-Agent Task
```powershell
cd C:\path\to\target-project
mas "Implement CSV export with unit tests" --verbose
```

### 4. Custom Test Command & Checkpoint Commits
```powershell
mas --task-file task.md --repo C:\path\to\target-project --test-cmd "pytest -q" --auto-commit
```

### 5. Run the Orchestrator's Own Test Suite
```powershell
python3.15 -m unittest discover -s tests -v
```
#   a y b _ m a s  
 