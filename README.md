# AgentManager (agentmgr)

[![CI](https://github.com/kevinelliott/agentmanager/actions/workflows/ci.yml/badge.svg)](https://github.com/kevinelliott/agentmanager/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/kevinelliott/agentmanager)](https://github.com/kevinelliott/agentmanager/releases)
[![Go Version](https://img.shields.io/github/go-mod-go-version/kevinelliott/agentmanager)](https://go.dev/)
[![Go Report Card](https://goreportcard.com/badge/github.com/kevinelliott/agentmanager)](https://goreportcard.com/report/github.com/kevinelliott/agentmanager)
[![Go Reference](https://pkg.go.dev/badge/github.com/kevinelliott/agentmanager.svg)](https://pkg.go.dev/github.com/kevinelliott/agentmanager)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)](#installation)
[![Agents in Catalog](https://img.shields.io/badge/agents%20in%20catalog-433-blueviolet)](#supported-agents)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A comprehensive CLI/TUI/Library application for detecting, managing, installing, and updating AI development CLI agents across macOS, Linux, and Windows.

**Website:** [kevinelliott.github.io/agentmanager](https://kevinelliott.github.io/agentmanager/)

> **Catalog:** 433 agents and counting. See the full list in [Supported Agents](#supported-agents).

## Features

- **Agent Detection**: Automatically detect installed AI CLI agents (Claude Code, Amp, Aider, GitHub Copilot CLI, Gemini CLI, and more)
- **Version Management**: Check for updates from package registries (npm, PyPI, Homebrew) and manage agent versions
- **Multiple Installation Methods**: Support for npm, pip, pipx, uv, Homebrew, native installers, and more
- **Fast Parallel Checks**: Version checks for dozens of installed agents run concurrently (10–20× faster than sequential)
- **Offline-First Catalog**: A baseline catalog is embedded into the binary, so `agentmgr agent list` works on a fresh `go install` before the first remote refresh
- **Live Install Output**: Pass `-v` to `agent install` / `agent update` to stream live subprocess output (brew / npm / pip / native) instead of a silent spinner
- **Beautiful CLI Output**: Colored output with animated spinners and properly aligned tables (honors `NO_COLOR`, `TERM=dumb`, and non-TTY pipes)
- **Beautiful TUI**: Interactive terminal interface built with Bubble Tea
- **Background Helper**: System tray application with notifications for available updates
- **REST & gRPC APIs**: Expose agent management via HTTP and gRPC for integration
- **Structured Logs**: `cfg.Logging` drives `log/slog` level / format / file destination across both binaries
- **Cross-Platform**: Works on macOS, Linux, and Windows

## Installation

Pick whichever method fits your setup. After installing, verify with `agentmgr doctor`.

### Install script (macOS / Linux)

```bash
curl -fsSL https://kevinelliott.github.io/agentmanager/install.sh | sh
```

The script downloads the release archive for your OS and architecture, verifies its
SHA-256 against the release's `checksums.txt`, and installs `agentmgr` to
`/usr/local/bin` when that is writable, or `~/.local/bin` otherwise. It never calls
`sudo`. Re-run it at any time to move to the latest release.

```bash
# Install a specific release, or into a directory of your choice
curl -fsSL https://kevinelliott.github.io/agentmanager/install.sh | sh -s -- --version v1.6.0
curl -fsSL https://kevinelliott.github.io/agentmanager/install.sh | sh -s -- --dir ~/bin
```

Prefer to read it first? The script is [`install.sh`](install.sh) in this repository.

### Homebrew (macOS / Linux)

```bash
brew install kevinelliott/tap/agentmanager
```

Installs the prebuilt binary and shell completions. Upgrade with `brew upgrade agentmanager`.

### Go Install

Requires Go 1.25+. Installs the latest tagged release into `$(go env GOPATH)/bin`
(make sure that directory is on your `PATH`):

```bash
go install github.com/kevinelliott/agentmanager/cmd/agentmgr@latest
```

The CLI is pure Go, so no C compiler is needed.

### Prebuilt binaries and packages

Every [release](https://github.com/kevinelliott/agentmanager/releases/latest) ships
archives for macOS (Intel and Apple silicon), Linux (amd64 and arm64), and Windows
(amd64), plus `.deb`, `.rpm`, and `.apk` packages and a `checksums.txt`. On Windows,
download the `.zip` and put `agentmgr.exe` on your `PATH`.

### Desktop app

AgentManager also has a desktop app: a tray icon plus a window for browsing the
catalog and installing, updating and removing agents.

- **macOS**: download `AgentManager-<version>-macos-universal.dmg` from the release
  and drag AgentManager to Applications. It includes the `agentmgr` CLI, which you
  can install from Settings.
- **Windows**: the release `.zip` includes `agentmgr-helper.exe`. Run it to get the
  tray icon; the window opens in Edge or Chrome.
- **Linux**: the amd64 release archive includes `agentmgr-helper`. The window opens
  in Chrome or Chromium when installed, otherwise in your default browser.

With the app running, `agentmgr helper open` opens the window from a terminal.

### From Source

Requires Go 1.25+ and `make`. The system tray helper (`agentmgr-helper`) also needs
cgo, and on Linux the `libayatana-appindicator3-dev` package:

```bash
# Clone the repository (creates ./agentmanager)
git clone https://github.com/kevinelliott/agentmanager.git
cd agentmanager

# Build both binaries into ./bin
make build

# Install to PATH
make install
```

### Verify the install

```bash
agentmgr doctor          # Check system health and configuration
agentmgr catalog list    # Confirm the embedded catalog loads
```

> **Offline-first:** the catalog is embedded into the binary, so `agentmgr catalog list`
> and `agentmgr agent list` work immediately on a fresh install — no network required
> until you run `agentmgr catalog refresh`.

## Quick Start

```bash
# List all detected agents (shows installed version and latest available)
agentmgr agent list

# Install a new agent
agentmgr agent install claude-code

# Update all agents
agentmgr agent update --all

# Stream subprocess output during install/update (brew, npm, pip, native)
agentmgr agent update -v aider

# Launch the interactive TUI
agentmgr tui

# Disable colored output
agentmgr --no-color agent list
```

### Example Output

Catalog listings show tools supported on the selected platform; this example uses Linux.

```console
$ agentmgr catalog list --platform linux

ID                NAME                METHODS     DESCRIPTION
----------------- ------------------- ----------- ----------------------------------
abtop             abtop               cargo +2    htop-style TUI monitoring AI agent se…
aichat            AIChat              binary +3   All-in-one LLM CLI with shell assista…
aider             Aider               pip +2      AI pair programming in your terminal
claude-code       Claude Code         native +1   Anthropic's official CLI for Claude A…
codex             Codex               binary +2   Lightweight coding agent from OpenAI …
gptme             gptme               brew +3     Terminal AI agent with local tools: w…
jcode             jcode               binary +2   Terminal AI coding agent with semanti…
oh-my-pi          oh-my-pi            bun +3      Terminal AI coding agent with LSP, su…
open-interpreter  Open Interpreter    pip +2      Natural-language interface that write…
opencode          OpenCode            brew +4     The open source AI coding agent for y…
reasonix          DeepSeek-Reasonix   homebrew +1 DeepSeek-native AI coding agent for t…
smallcode         SmallCode           native +3   Terminal-native coding agent built to…
…

145 agents available
```

```console
$ agentmgr agent list

ID            AGENT               METHOD  VERSION              LATEST   STATUS
------------  ------------------  ------  -------------------  -------  ------
aider         Aider               pip     0.86.1               0.86.1   ●
amp           Amp                 npm     1.0.25               1.0.25   ●
blackbox-cli  Blackbox CLI        npm     0.0.9                0.8.1    ⬆
claude-code   Claude Code         npm     2.1.3                2.1.3    ●
claude-squad  Claude Squad        native  1.0.13               -        ●
continue-cli  Continue CLI        npm     1.5.29               1.5.29   ●
crush         Crush               native  0.24.0               -        ●
cursor-cli    Cursor CLI          native  2025.11.25           -        ●
gemini-cli    Gemini CLI          native  0.15.1               -        ●
copilot-cli   GitHub Copilot CLI  npm     0.0.340              0.0.377  ⬆
opencode      OpenCode            npm     1.0.119              1.1.10   ⬆
qoder-cli     Qoder CLI           native  0.1.15               -        ●
qwen-code     Qwen Code           npm     0.2.3                0.6.1    ⬆
tokscale      Tokscale            npm     1.0.22               1.0.22   ●
```

> **Legend:** ● = up to date, ⬆ = update available

## Commands

### Agent Management

```bash
agentmgr agent list              # List all detected agents (uses cache)
agentmgr agent list --refresh    # Force re-detection, ignore cache
agentmgr agent list --local      # List installations without remote version checks
agentmgr agent refresh           # Force re-detection and update cache
agentmgr agent install <name>    # Install an agent
agentmgr agent update <name>     # Update specific agent
agentmgr agent update --all      # Update all agents
agentmgr agent info <name>       # Show agent details
agentmgr agent remove <name>     # Remove an agent
```

> **Note:** Agent detection results are cached for 1 hour by default. Use `agent refresh` or `agent list --refresh` to force re-detection.

### Catalog Management

```bash
agentmgr catalog list            # List available agents
agentmgr catalog refresh         # Refresh from remote if cache is stale
agentmgr catalog search <query>  # Search catalog
agentmgr catalog show <name>     # Show agent details
```

### Configuration

```bash
agentmgr config show             # Show current config
agentmgr config set <key> <val>  # Set config value
agentmgr config path             # Show config file path
```

### Background Helper

```bash
agentmgr helper start            # Start systray helper
agentmgr helper stop             # Stop systray helper
agentmgr helper open             # Open the desktop window
agentmgr helper status           # Check helper status
```

### System Health

```bash
agentmgr doctor                  # Check system health and configuration
agentmgr doctor --verbose        # Show detailed output
```

### Self-Update

```bash
agentmgr upgrade                 # Check for and install updates
agentmgr upgrade --check         # Check for updates only
agentmgr upgrade --force         # Force reinstall
```

### Detection Plugins

```bash
agentmgr plugin list             # List installed plugins
agentmgr plugin create <name>    # Create a new plugin
agentmgr plugin validate <file>  # Validate plugin config
agentmgr plugin enable <name>    # Enable a plugin
agentmgr plugin disable <name>   # Disable a plugin
```

See [docs/plugins.md](docs/plugins.md) for detailed plugin documentation.

### API Documentation

```bash
agentmgr api docs                # Show REST API documentation
agentmgr api endpoints           # List all API endpoints
agentmgr api spec                # Output OpenAPI specification
```

### Global Options

```bash
--no-color        # Disable colored output (also respects NO_COLOR env var)
--config, -c      # Specify custom config file path
--verbose, -v     # Enable verbose output
--format, -f      # Output format (table, json, yaml)
```

## Supported Agents

The catalog ships with **433 agents**, embedded in the binary and refreshable from the
remote catalog with `agentmgr catalog refresh`. Use the `ID` with the agent commands,
e.g. `agentmgr agent install claude-code` or `agentmgr catalog show gptme`.

See [catalog research and update records](docs/catalog/README.md) for upstream
verification sources and installation/setup limits.

| Agent | ID | Installation Methods |
|-------|----|----------------------|
| abtop | `abtop` | cargo, native, powershell |
| ActPlane CLI | `actplane` | cargo |
| ADHDev Standalone CLI | `adhdev` | npm |
| AgenC CLI | `agenc` | npm |
| Agency Swarm CLI | `agency-swarm` | uv |
| Agent CLI | `agent-cli` | pip, pipx, uv |
| Agent Deck | `agent-deck` | brew, go, native |
| Agent Eval | `agent-eval` | npm |
| Agent Lightning Server CLI | `agent-lightning` | uv |
| Agent LSP CLI | `agent-lsp` | npm |
| Agent Manager | `agent-manager` | brew |
| Agent of Empires | `agent-of-empires` | brew, native |
| Agent Stack CLI | `agentstack` | uv |
| Agent Swarm CLI | `agent-swarm` | npm |
| agent-browser | `agent-browser` | brew, npm |
| agent-memory | `agent-memory` | native |
| AgentBox CLI | `agentbox` | npm |
| Agents CLI | `agents-cli` | pip, pipx, uv |
| AgentSight CLI | `agentsight` | brew |
| Agentty CLI | `agentty` | brew |
| AIChat | `aichat` | binary, brew, cargo, scoop |
| Aider | `aider` | pip, pipx, uv |
| Airtable MCP Server | `airtable-mcp` | npm |
| Alibaba Open Code Review | `open-code-review` | npm |
| Alysis Code CLI | `alysis-code` | uv |
| Amazon Q Developer CLI | `amazon-q` | brew, dmg, native |
| Amp | `amp` | brew, chocolatey, native, npm |
| Amplifier | `amplifier` | native |
| amux | `amux` | brew |
| Ante CLI | `ante` | native |
| Antigravity CLI | `antigravity-cli` | brew, native, powershell |
| apfel | `apfel` | brew |
| Apify CLI | `apify-cli` | npm |
| Apify MCP Client | `mcpc` | npm |
| Arcade MCP CLI | `arcade-mcp` | uv |
| Arize Phoenix CLI | `phoenix` | uv |
| Atomic Agent | `atomic-agent` | native, powershell |
| Auggie | `auggie` | npm |
| Autohand | `autohand` | npm |
| Autopilot CLI | `autopilot-ai` | npm |
| AWS AgentCore CLI | `aws-agentcore` | npm |
| AWS Documentation MCP | `aws-documentation-mcp` | uv |
| AWS Labs CLI Agent Orchestrator | `cli-agent-orchestrator` | uv |
| Azure MCP Server | `azure-mcp` | npm |
| Basic Memory CLI | `basic-memory` | uv |
| BB CLI | `bb` | npm |
| BBARIT Agent | `bbarit-agent` | native, powershell |
| Beads | `beads` | brew, native, npm |
| Beads Rust | `beads-rust` | brew |
| BentoML CLI | `bentoml` | uv |
| Bernstein | `bernstein` | native, pip, pipx, uv |
| Better Auth CLI | `better-auth` | npm |
| Blackbox CLI | `blackbox-cli` | native, npm, powershell |
| BMad Method CLI | `bmad-method` | npm |
| Brave Search MCP | `brave-search-mcp` | npm |
| Browser Use | `browser-use` | uv |
| Browserbase Browse | `browserbase-browse` | npm |
| BrowserSkill CLI | `browserskill` | native |
| BrowserTools MCP | `browser-tools-mcp` | npm |
| ByteRover CLI | `byterover-cli` | native, npm |
| CASS | `cass` | brew |
| Caveman Code | `caveman-code` | npm |
| CC Switch CLI | `cc-switch-cli` | brew |
| CCManager | `ccmanager` | npm |
| ccstatusline | `ccstatusline` | npm |
| ccusage | `ccusage` | brew, npm, npx |
| CECLI | `cecli` | uv |
| Charter | `charter` | native |
| Chroma CLI | `chroma` | uv |
| Chrome DevTools MCP | `chrome-devtools-mcp` | npm |
| Cisco MCP Scanner | `mcp-scanner` | uv |
| Cisco Skill Scanner | `skill-scanner` | uv |
| Claude Code | `claude-code` | native, npm |
| Claude Code Log | `claude-code-log` | uv |
| Claude Code Router | `claude-code-router` | brew, npm, npx |
| Claude Code Templates | `claude-code-templates` | npm |
| Claude Replay | `claude-replay` | npm |
| Claude Squad | `claude-squad` | brew, native |
| Claude-Codex Bridge | `claude-codex-bridge` | npm, npx |
| Claude-Mem CLI | `claude-mem` | npm |
| Claudexor CLI | `claudexor` | npm |
| Claurst CLI | `claurst` | npm |
| Claw Orchestrator | `claw-orchestrator` | native, npm |
| ClawCodex | `clawcodex` | native |
| ClawHub | `clawhub` | npm |
| ClickHouse MCP Server | `clickhouse-mcp` | uv |
| CLIDeck CLI | `clideck` | npm |
| Cline CLI | `cline-cli` | npm |
| Cloudflare cf | `cloudflare-cf` | npm |
| cmux | `cmux` | binary, brew |
| CocoIndex Code | `cocoindex-code` | pip, pipx, uv |
| Code2Prompt | `code2prompt` | brew |
| Codebuff | `codebuff` | binary, npm |
| Codeflash CLI | `codeflash` | uv |
| Coder CLI | `coder` | brew |
| CodeWhale | `codewhale` | cargo, npm |
| Codex | `codex` | binary, brew, npm |
| Codex Infinity CLI | `codex-infinity` | npm |
| Codex Profiles CLI | `codex-profile` | brew |
| CodexBar CLI | `codexbar` | brew |
| Codync Host CLI | `codync-host` | brew |
| Cognee CLI | `cognee` | uv |
| Command Code | `command-code` | npm |
| Concord CLI | `concord` | npm |
| Container Use CLI | `container-use` | brew |
| Context Mode | `context-mode` | npm |
| Context7 CLI | `context7` | npm |
| Continue CLI | `continue-cli` | npm |
| Convex CLI | `convex` | npm |
| CoreCoder | `corecoder` | pip, pipx, uv |
| Cortex Code | `cortex-code` | native |
| Crawl4AI CLI | `crawl4ai` | uv |
| CrewAI CLI | `crewai` | uv |
| Crush | `crush` | brew, go, npm, scoop, winget |
| Cursor CLI | `cursor-cli` | native |
| dao-code | `dao-code` | native, npm, npx |
| Datasette CLI | `datasette` | uv |
| DBHub | `dbhub` | npm |
| Deep Agents CLI | `deepagents-cli` | native, pip, uv |
| DeepCode CLI | `deepcode` | uv |
| DeepEval | `deepeval` | uv |
| DeepSeek CLI | `deepseek-cli` | npm |
| DeepSeek Harness | `deepseek-harness` | npm |
| DeepSeek-Reasonix | `reasonix` | homebrew, npm |
| Destructive Command Guard | `dcg` | brew |
| Dexter | `dexter` | git |
| Dexto CLI | `dexto` | npm |
| Dirac | `dirac` | npm |
| Docker Agent | `docker-agent` | brew |
| Docling CLI | `docling` | uv |
| Docling MCP Server | `docling-mcp` | uv |
| Docling Serve CLI | `docling-serve` | uv |
| Dodaios CLI | `dodaios` | uv |
| Droid | `droid` | brew, native, powershell |
| DSCODE | `dscode` | native |
| dstack CLI | `dstack` | brew |
| Dulus CLI | `dulus` | uv |
| Déjà Vu CLI | `deja-vu` | brew |
| E2B CLI | `e2b-cli` | npm |
| ElevenLabs CLI | `elevenlabs-cli` | npm |
| ElizaOS CLI | `elizaos` | npm |
| Engram | `engram` | brew |
| Entire CLI | `entire` | brew |
| Exa MCP Server | `exa-mcp` | npm |
| Fabric AI | `fabric` | brew |
| fast-agent | `fast-agent` | pip, pipx, uv |
| FastMCP CLI | `fastmcp` | uv |
| fauxnix | `fauxnix` | npm |
| fence | `fence` | brew, go, native |
| FetchCoder | `fetchcoder` | npm |
| Firecrawl CLI | `firecrawl-cli` | npm |
| Firecrawl MCP Server | `firecrawl-mcp` | npm |
| Flameox CLI | `flameox` | uv |
| Foremerge | `foremerge` | npm |
| Forge CLI | `forge-cli` | npm |
| ForgeCode | `forgecode` | native, npm |
| FrontierAgent | `frontier-agent` | native |
| Gajae Code | `gajae-code` | native |
| garak | `garak` | uv |
| Gas Town | `gastown` | brew |
| Gemini CLI | `gemini-cli` | npm |
| Gentle AI | `gentle-ai` | brew |
| Gentle Shell | `gentle-shell` | npm |
| Git AI CLI | `git-ai` | cargo |
| GitAgent CLI | `gitagent` | npm |
| GitHub Agentic Workflows CLI | `github-agentic-workflows` | native |
| GitHub Copilot CLI | `copilot-cli` | brew, npm, winget |
| GitHub MCP Server | `github-mcp` | brew |
| GitIngest | `gitingest` | uv |
| Gitleaks CLI | `gitleaks` | brew |
| Google ADK CLI | `google-adk` | uv |
| Google Agent Executor CLI | `google-ax` | native |
| Google Workspace CLI | `gws` | npm |
| Goose | `goose` | brew, brew-cask, native, powershell |
| Goose Owner | `goose-owner` | brew |
| gptme | `gptme` | brew, pip, pipx, uv |
| GPUStack CLI | `gpustack` | uv |
| Gradio CLI | `gradio` | uv |
| Grafana MCP Server | `grafana-mcp` | brew |
| grepai | `grepai` | brew |
| GridBash TUI | `gridbash` | npm |
| Grok Build | `grok-build` | native |
| Grok CLI | `grok-cli` | bun, npm |
| HAPI CLI | `hapi` | npm |
| Happier CLI | `happier` | npm |
| Happy | `happy` | npm |
| Harbor Agent Evaluation CLI | `harbor` | uv |
| Hax CLI | `hax` | brew |
| Hayhooks | `hayhooks` | uv |
| HCOM CLI | `hcom` | uv |
| Headroom CLI | `headroom` | uv |
| Herdr | `herdr` | binary, brew, native, nix |
| Hermes Agent | `hermes-agent` | native, source |
| HOL Guard CLI | `hol-guard` | uv |
| Hugging Face CLI | `huggingface-cli` | uv |
| HumanLayer CLI | `humanlayer` | npm |
| Hunk | `hunk` | brew, native, npm |
| IBM ContextForge Gateway | `contextforge` | uv |
| IBM watsonx Orchestrate ADK | `watsonx-orchestrate` | uv |
| iCode | `icode` | uv |
| Inspect AI | `inspect-ai` | uv |
| Instructor CLI | `instructor` | uv |
| IronClaw | `ironclaw` | native |
| Janus CLI | `janus` | npm |
| jcode | `jcode` | binary, brew, native |
| jevgrep | `jevgrep` | npm |
| Jumbo CLI | `jumbo` | npm |
| Junie CLI | `junie-cli` | brew, native, npm |
| Juno Code | `juno-code` | npm |
| Jupyter MCP Server | `jupyter-mcp` | uv |
| Kilocode CLI | `kilocode-cli` | npm |
| Kimchi | `kimchi` | brew, native |
| Kimi Code | `kimi-code` | binary, native, pip, pipx, uv |
| Kiro CLI | `kiro-cli` | brew, native |
| KlaatCode | `klaatcode` | brew, native, npm, npx |
| Kode CLI | `kode-cli` | npm |
| kubectl-ai | `kubectl-ai` | krew, native, nix |
| Kubernetes MCP Server | `kubernetes-mcp` | npm |
| Langflow CLI | `langflow` | uv |
| LangGraph CLI | `langgraph-cli` | uv |
| late | `late-cli` | binary, brew, native |
| Letta Code | `letta-code` | npm |
| Leviathan | `leviathan` | cargo |
| LightRAG Server | `lightrag` | uv |
| LiteLLM CLI | `litellm` | uv |
| LitServe CLI | `litserve` | uv |
| little-coder | `little-coder` | native, npm |
| llama-swap | `llama-swap` | brew |
| llama.cpp CLI | `llama-cpp` | brew |
| LLM | `llm` | uv |
| llmfit | `llmfit` | brew |
| Localix CLI | `localix` | npm |
| Loki Mode | `loki-mode` | npm |
| LoopTroop CLI | `looptroop` | npm |
| macOS Harness | `macos-harness` | uv |
| Magentic UI CLI | `magentic-ui` | uv |
| Maki TUI | `maki` | brew |
| MarkItDown | `markitdown` | uv |
| Martin Loop CLI | `martin-loop` | npm |
| Marvin CLI | `marvin` | uv |
| Mastra Code | `mastracode` | npm |
| MCO | `mco` | npm |
| MCP Atlassian | `mcp-atlassian` | uv |
| MCP Filesystem Server | `mcp-filesystem` | npm |
| MCP for Blender | `mcp-for-blender` | uv |
| MCP Inspector | `mcp-inspector` | npm |
| MCP Proxy | `mcp-proxy` | uv |
| MCP Publisher | `mcp-publisher` | brew |
| MCP Python Development CLI | `mcp-python` | uv |
| MCP Remote | `mcp-remote` | npm |
| MCP Toolbox for Databases | `mcp-toolbox` | brew |
| mcp-use CLI | `mcp-use` | npm |
| mcp2cli | `mcp2cli` | pip, uv |
| MCPJam Inspector | `mcpjam-inspector` | npm |
| MCPJungle CLI | `mcpjungle` | brew |
| MCPM | `mcpm` | uv |
| MCPorter | `mcporter` | npm |
| Meta Muse Code | `muse-code` | native |
| Microsoft Agent Package Manager | `apm` | uv |
| Microsoft Conductor CLI | `conductor` | native |
| Microsoft GraphRAG CLI | `graphrag` | uv |
| MiMoCode CLI | `mimo-code` | npm |
| MinerU CLI | `mineru` | uv |
| Mini Kode CLI | `mini-kode` | npm |
| Mini SWE Agent | `mini-swe-agent` | uv |
| MiniMax Code | `minimax-code` | native, powershell |
| Mistral Vibe | `mistral-vibe` | brew, native, pip, uv |
| MLflow CLI | `mlflow` | uv |
| MLX LM | `mlx-lm` | uv |
| Modal CLI | `modal` | uv |
| Moltis | `moltis` | brew |
| MongoDB MCP Server | `mongodb-mcp` | npm |
| MotherDuck and DuckDB MCP | `motherduck-mcp` | uv |
| Mu CLI | `mu-agent` | npm |
| MulmoTerminal CLI | `mulmoterminal` | npm |
| Multica CLI | `multica` | brew |
| n8n CLI | `n8n` | npm |
| Nanobot | `nanobot` | uv |
| Nanocoder | `nanocoder` | brew, npm |
| Neo4j MCP Server | `neo4j-mcp` | brew |
| Neon MCP Server | `neon-mcp` | npm |
| nono | `nono` | brew, cargo |
| Nori CLI | `nori-cli` | npm |
| NTM | `ntm` | brew |
| NullClaw | `nullclaw` | brew |
| Numbat CLI | `numbat` | native |
| Octomind CLI | `octomind` | brew |
| Oh My Agent CLI | `oh-my-agent` | npm |
| Oh My ClaudeCode | `oh-my-claudecode` | npm |
| Oh My Codex | `oh-my-codex` | npm |
| oh-my-pi | `oh-my-pi` | bun, native, npm, powershell |
| Ollama CLI | `ollama` | brew |
| Omnigent | `omnigent` | brew, native, pipx, uv |
| OmO | `omo` | npm |
| Ona | `ona` | binary, brew |
| Only CLI / oc | `only-cli` | npm |
| Open Interpreter | `open-interpreter` | pip, pipx, uv |
| Open Multi-Agent Kit CLI | `omk` | npm |
| Open Walnut CLI | `open-walnut` | brew |
| Open WebUI CLI | `open-webui` | uv |
| open_scion | `open-scion` | native |
| OpenAgents Control | `openagents-control` | npm |
| OpenAgents Launcher | `openagents-launcher` | npm |
| openclaude | `openclaude` | npm, npx |
| OpenClaw | `openclaw` | brew, native, npm |
| OpenCode | `opencode` | brew, chocolatey, curl, npm, scoop |
| OpenHands CLI | `openhands` | native, pip, pipx, uv |
| OpenQodex | `openqodex` | npm |
| OpenSandbox CLI | `opensandbox-cli` | uv |
| OpenSpec | `openspec` | brew, npm |
| OpenViking | `openviking` | uv |
| OpenWiki CLI | `openwiki` | npm |
| Opik CLI | `opik` | uv |
| OptiLLM | `optillm` | uv |
| Oracle | `oracle` | npm |
| Orca CLI | `orca` | brew |
| ORCH CLI | `orch` | npm |
| Ordewell CLI | `ordewell` | npm |
| Ouroboros | `ouroboros` | native, pip, pipx, uv |
| Paperclip | `paperclip` | npm, npx |
| Paradev CLI | `paradev` | brew |
| Paseo CLI | `paseo` | npm |
| Peekaboo | `peekaboo` | brew |
| Penguin Harness | `penguin-harness` | native, npm, npx |
| Perplexity MCP | `perplexity-mcp` | npm |
| Pi Agent Rust | `pi-agent-rust` | binary, native |
| Pi Coding Agent | `pi-coding-agent` | binary, npm |
| PicoClaw | `picoclaw` | brew |
| Plandex | `plandex` | native |
| Plannotator TUI | `plannotator-tui` | brew |
| Playwright CLI | `playwright-cli` | npm |
| Playwright MCP | `playwright-mcp` | npm |
| Playwright Test CLI | `playwright-test` | npm |
| Pochi | `pochi` | npm |
| PR-Agent CLI | `pr-agent` | uv |
| PraisonAI CLI | `praisonai` | uv |
| Prefect CLI | `prefect` | uv |
| prek CLI | `prek` | brew |
| Prime Agent | `prime-agent` | native |
| PromptFlow CLI | `promptflow` | uv |
| Promptfoo | `promptfoo` | npm |
| Pydantic AI CLI | `pydantic-clai` | uv |
| Pydantic Deep CLI | `pydantic-deep` | uv |
| Pydantic Logfire CLI | `logfire` | uv |
| Qdrant MCP Server | `qdrant-mcp` | uv |
| QMD | `qmd` | npm |
| Qoder CLI | `qoder-cli` | binary |
| Qwen Audio Agent CLI | `qwen-audio-agent` | npm |
| Qwen Code | `qwen-code` | brew, npm |
| RA.Aid | `ra-aid` | brew, pip, pipx, uv |
| Rallies CLI | `rallies-cli` | pip, pipx |
| Ralph Orchestrator | `ralph-orchestrator` | npm |
| Ralph TUI | `ralph-tui` | bun, bunx |
| Ralphex | `ralphex` | brew |
| RamaLama CLI | `ramalama` | brew |
| Redis MCP Server | `redis-mcp` | uv |
| ReevesAgents TUI | `reevesagents` | npm |
| Reflex CLI | `reflex` | uv |
| Repomix | `repomix` | npm |
| Resend MCP Server | `resend-mcp` | npm |
| rmux | `rmux` | brew, cargo |
| Roo Code CLI | `roo-code-cli` | native |
| Rove TUI | `rove` | npm |
| RPI CLI | `pi-rust-rpi` | npm |
| rtk | `rtk` | binary, brew, cargo, native |
| Ruff CLI | `ruff` | brew |
| Ruflo | `ruflo` | native, npm, npx |
| RunPod CLI | `runpodctl` | brew |
| RuVector CLI | `ruvector` | npm |
| SafeDep vet CLI | `vet` | brew |
| San CLI | `san` | brew |
| Semgrep CLI | `semgrep` | brew |
| Sentry CLI | `sentry-cli` | npm |
| Serena | `serena` | uv |
| skills | `skills` | npm, npx |
| Skillshare CLI | `skillshare` | brew |
| Skyvern CLI | `skyvern` | uv |
| SmallCode | `smallcode` | native, npm, npx, powershell |
| Sno Station | `sno-station` | native |
| Snyk Agent Scan | `snyk-agent-scan` | uv |
| Socket CLI | `socket` | npm |
| Spec Kit | `spec-kit` | uv |
| SpineCodex CLI | `spine-codex` | npm |
| Summarize | `summarize` | npm |
| Supabase MCP Server | `supabase-mcp` | npm |
| Supergateway | `supergateway` | npm |
| Surplus | `surplus` | npm |
| SWE-ReX Remote Runtime | `swe-rex` | uv |
| Symphony | `symphony` | native |
| Tabnine CLI | `tabnine-cli` | native |
| Tau CLI | `tau` | uv |
| Tavily MCP | `tavily-mcp` | npm |
| Tenere | `tenere` | brew, cargo, nix |
| Tensorlake CLI | `tensorlake` | native |
| Terraform MCP Server | `terraform-mcp` | brew |
| TokenTracker | `tokentracker` | npm, npx |
| Tokscale | `tokscale` | bun, npm |
| ToolHive CLI | `toolhive` | brew |
| TOON CLI | `toon-cli` | npm |
| Tracekit CLI | `tracekit` | uv |
| Trae Agent | `trae-agent` | source |
| Trigger.dev CLI | `trigger-dev` | npm |
| tsk | `tsk` | brew, native |
| tuicr | `tuicr` | brew |
| TUIOS | `tuios` | brew, native |
| TunaCode CLI | `tunacode-cli` | pip, pipx, uv |
| Turso Database CLI | `tursodb` | brew |
| ty Python Type Checker | `ty` | brew |
| Unreal Agent | `unreal-agent` | brew, native |
| Valyu CLI | `valyu-cli` | npm |
| Vast.ai CLI | `vastai` | uv |
| Vestige CLI | `vestige` | brew |
| Veto | `veto` | brew |
| Vibe Kanban | `vibe-kanban` | npm |
| VibeMux | `vibemux` | binary, native |
| VibePod CLI | `vibepod` | uv |
| Vicoa CLI | `vicoa` | npm |
| vLLM CLI | `vllm` | uv |
| VT Code | `vtcode` | brew, native |
| Waveloom CLI | `waveloom` | brew |
| wcgw | `wcgw` | uv |
| Weave Router CLI | `weave-router` | npm |
| Weights and Biases CLI | `wandb` | uv |
| WhipCode | `whipcode` | native |
| Workmux | `workmux` | brew |
| Worktrunk | `worktrunk` | brew |
| YYLO | `yylo` | npm |
| ZCode | `zcode` | native |
| ZenML CLI | `zenml` | uv |
| zero | `zero` | native, npm |
| ZeroClaw | `zeroclaw` | native |
| Zeroshot | `zeroshot` | npm |
| zerostack | `zerostack` | cargo, native |

YYLO currently supports macOS and Linux and requires Bash.

For agent-browser, npm and Homebrew installs also download Chrome. On Linux, if
Chrome reports missing system libraries, run `agent-browser install --with-deps`
in an interactive terminal with the required privileges.

> Don't see your agent? [Contributions are welcome](CONTRIBUTING.md#adding-new-agents-to-the-catalog) — adding one is a single entry in `catalog.json`.

## Architecture

AgentManager consists of two binaries:

1. **`agentmgr`** - Main CLI/TUI application for interactive use
2. **`agentmgr-helper`** - Background systray helper with a desktop window and notifications

### Library Usage

AgentManager can be used as a Go library:

```go
import (
    "github.com/kevinelliott/agentmanager/pkg/detector"
    "github.com/kevinelliott/agentmanager/pkg/catalog"
    "github.com/kevinelliott/agentmanager/pkg/installer"
)

// Create a detector
d := detector.New(platform.Current())

// Detect all installed agents
installations, err := d.DetectAll(ctx, agentDefs)

// Install an agent
mgr := installer.NewManager(platform.Current())
result, err := mgr.Install(ctx, agentDef, method, false)
```

## Configuration

Configuration is stored in:
- macOS: `~/Library/Preferences/AgentManager/config.yaml`
- Linux: `~/.config/agentmgr/config.yaml`
- Windows: `%APPDATA%\AgentManager\config.yaml`

Example configuration:

```yaml
catalog:
  refresh_interval: 24h
  github_token: ""  # Optional: for higher rate limits

detection:
  cache_duration: 1h              # How long to cache detected agents
  update_check_cache_duration: 15m # How long to cache update check results
  cache_enabled: true             # Set to false to always detect fresh

updates:
  check_interval: 6h
  auto_check: true
  notify: true

ui:
  theme: auto
  compact: false
  use_colors: true  # Set to false to disable colored output

logging:
  level: info
  file: ""
```

## Development

### Prerequisites

- Go 1.25+
- Make
- golangci-lint (for linting)

### Building

```bash
# Build all binaries
make build

# Run tests
make test

# Run linter
make lint

# Run all checks (fmt, vet, lint, test)
make check

# Run tests with coverage
make test-coverage
```

To build the macOS app locally:

```bash
make build-macos-app          # bin/AgentManager.app for this Mac
./scripts/package-macos.sh    # universal app + dist/*.dmg
go run ./scripts/genicons     # regenerate the app, tray and window icons
```

`package-macos.sh` signs with the Developer ID named in `MACOS_SIGN_IDENTITY` and
notarizes with an App Store Connect API key when `APPLE_API_KEY_PATH` (the
`.p8` file), `APPLE_API_KEY_ID` and `APPLE_API_ISSUER_ID` are also set; without
them it produces an ad-hoc signed build for local use. The release workflow
reads `MACOS_CERTIFICATE_P12` (the base64 of the exported certificate),
`MACOS_CERTIFICATE_PASSWORD`, `APPLE_TEAM_ID`, `APPLE_API_KEY_P8` (the base64 of
the `.p8` file), `APPLE_API_KEY_ID` and `APPLE_API_ISSUER_ID` from repository
secrets. `scripts/set-notarization-secrets.sh` stores the three API key
secrets. A release fails rather than publish an app that is not notarized.

### Performance checks

```bash
make benchmark-performance
agentmgr -v agent list --refresh   # Log time spent in each detection and version-check phase
```

The benchmarks cover local inventory subprocesses, cold and warm SQLite caches,
expired version metadata, and catalog rendering. CI saves benchmark results as
an artifact. Compare results on the same machine and Go version.

The TUI displays installations before remote version checks finish. Its catalog
shows a page of agents; use the up and down arrows to scroll.

### Project Structure

```
agentmgr/
├── cmd/
│   ├── agentmgr/           # CLI/TUI binary
│   └── agentmgr-helper/    # Systray binary
├── pkg/                    # Public library packages
│   ├── agent/              # Agent types, versions
│   ├── catalog/            # Catalog management
│   ├── detector/           # Agent detection
│   ├── installer/          # Installation management
│   ├── storage/            # SQLite storage
│   ├── config/             # Configuration
│   ├── ipc/                # IPC communication
│   ├── api/                # gRPC & REST APIs
│   └── platform/           # Platform abstraction
├── internal/
│   ├── cli/                # CLI commands
│   ├── tui/                # TUI interface
│   └── systray/            # Systray helper
└── catalog.json            # Default agent catalog
```

## License

MIT License - see [LICENSE](LICENSE) for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request
