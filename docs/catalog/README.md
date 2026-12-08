# Catalog research and update records

AgentManager ships with 429 catalog entries in catalog version 1.0.95. The
[root catalog](../../catalog.json) and [embedded catalog](../../pkg/catalog/catalog.json)
contain the same definitions. The [supported agents table](../../README.md#supported-agents)
lists each entry's ID and installation methods.

Use `agentmgr catalog refresh --force` to fetch the published catalog, then
`agentmgr catalog show ID` to inspect a tool's installation methods, supported
platforms and setup notes before installing it.

## Research evidence

Each research record captures the canonical GitHub repository and repository ID,
star count and verification time, recent activity evidence, upstream installation
source, distribution version, executable names, supported platforms and relevance.
The batches below required at least 100 stars and recent upstream activity. Star counts and distribution versions are snapshots.

| Issue | Added | Catalog version | Evidence |
|-------|-------|-----------------|----------|
| ENGIN-2 | 24 | 1.0.81 | [October 16 research](research-2026-10-16.csv) |
| ENGIN-3 | 20 | 1.0.82 | [October 18 research](research-2026-10-18.csv) |
| ENGIN-4 | 20 | 1.0.83 | [October 18 follow-up research](research-2026-10-18-engin-4.csv) |
| ENGIN-5 | 20 | 1.0.84 | [October 18 additional research](research-2026-10-18-engin-5.csv) |
| ENGIN-6 | 20 | 1.0.85 | [October 18 latest research](research-2026-10-18-engin-6.csv) |
| ENGIN-7 | 20 | 1.0.86 | [October 18 expanded research](research-2026-10-18-engin-7.csv) |
| ENGIN-8 | 20 | 1.0.87 | [October 18 MCP and CLI research](research-2026-10-18-engin-8.csv) |
| ENGIN-9 | 20 | 1.0.88 | [October 18 evaluation and MCP research](research-2026-10-18-engin-9.csv) |
| ENGIN-10 | 20 | 1.0.89 | [October 18 runtime and workflow research](research-2026-10-18-engin-10.csv) |
| ENGIN-11 | 20 | 1.0.90 | [December 5 agent tooling research](research-2026-12-05-engin-11.csv) |
| ENGIN-12 | 20 | 1.0.91 | [December 5 orchestration and infrastructure research](research-2026-12-05-engin-12.csv) |
| ENGIN-13 | 20 | 1.0.92 | [December 8 terminal tool research](research-2026-12-08-engin-13.csv) |
| ENGIN-14 | 20 | 1.0.93 | [December 8 follow-up terminal tool research](research-2026-12-08-engin-14.csv) |
| December 8 terminal tools | 20 | 1.0.94 | [Terminal tools research](research-2026-12-08-terminal-tools.csv) |
| December 8 terminal workflows | 20 | 1.0.95 | [Terminal workflow research](research-2026-12-08-terminal-workflows.csv) |

Recent activity is identified as a default-branch commit or a repository push in
the CSV. A push record does not imply that the default branch changed recently.
Installation evidence includes package metadata, published executable mappings
and upstream Homebrew formulas where applicable.

## Installation and setup

Catalog platform lists describe the available installation method. Architecture,
OS version and runtime restrictions appear in each entry's `metadata.notes` and
research record. For example, Peekaboo requires macOS 15+, and the current CASS
Homebrew formula supports Apple Silicon macOS and x64/arm64 Linux.

Installing a CLI does not complete its account authentication, project
initialization, session indexing, browser downloads, MCP client configuration or
optional agent hooks. Follow the linked upstream documentation for these steps.
CodexBar here is the CLI formula; Playwright CLI, Playwright MCP and Playwright Test are separate
tools; Beads Rust supplies `br` and is separate from Beads.

Amplifier uses the upstream Git distribution through a native uv adapter on
macOS/Linux. Its source installation has no automatic release checks; use
`agentmgr agent update amplifier --force` to pull upstream changes. FastMCP 4
uses uv with `with_executables_from` installation metadata to expose the
`fastmcp-slim` dependency's CLI while retaining normal package inventory, update
checks and removal. Commands that might start an application are omitted from
automatic version probing.

For uv catalog methods, `metadata.with_executables_from` accepts uv's
comma-separated package list and is passed as a single installation argument.
Keep `package` set to the main distribution. uv retains the executable setting
for subsequent `tool upgrade` operations; inventory and removal also use the
main distribution name. See the [uv tool documentation](https://docs.astral.sh/uv/concepts/tools/#installing-executables-from-additional-packages).
This support was introduced with ENGIN-4. Older AgentManager binaries must be
upgraded or rebuilt before installing FastMCP, Langflow or PromptFlow through these methods;
refreshing the catalog alone does not update the application. Until a binary
release includes it, use the [source build instructions](../../README.md#from-source)
with the latest main branch.

The ENGIN-5 batch uses published npm/uv packages and Homebrew formulas:

- Context7 CLI is `ctx7`; E2B CLI is `@e2b/cli`; OpenAgents Launcher is
  `@openagents-org/agent-launcher` and runs as `agn`. These are distinct from
  their SDKs, desktop applications or separate MCP server packages.
- LangGraph installs its base CLI. Container workflows need Docker, while
  `langgraph dev` needs the optional `inmem` extra and Python 3.11+.
  MarkItDown also installs its base CLI; additional formats need optional extras
  and sometimes external converters.
- OpenViking's verified wheels require macOS 14+ on arm64 or 15+ on x64,
  glibc 2.31+ on Linux x64/arm64, or Windows x64. Serena's upstream quick start
  selects Python 3.13; set `UV_PYTHON=3.13` in the environment to choose it when
  installing through AgentManager, then initialize its backend separately.
- Autohand's npm package also publishes generic `agent` and `ah` aliases;
  check for conflicts with other CLIs. AgentManager detects it as `autohand`.
- Ollama and llama.cpp install local model tools. Model downloads, server
  startup and optional services remain explicit steps, as do Crawl4AI browser
  setup, sandbox provisioning and evaluation runs.

The ENGIN-6 batch adds MCP management, evaluation, context and session tools:

- TOON CLI uses `@toon-format/cli` and requires Node 24+. MCPJam Inspector
  uses `@mcpjam/inspector` and runs as `inspector`; it is distinct from the
  official `mcp-inspector`. Use a current Node runtime for SDK dependencies.
- MCO uses `@tt-a1i/mco`, whose wrapper needs `python3` (Python 3.10+) on
  PATH. Its bundled Python sources are separate from the unrelated `mco`
  PyPI distribution. This catalog method supports macOS/Linux.
- Skillshare uses the Homebrew CLI formula. amux uses the upstream
  `andyrewlee/amux/amux` formula, builds with Go, and requires Git and
  tmux 3.2+. Synchronizing skills, creating workspaces and starting agents
  are separate operations.
- RuVector needs a working native backend for persistent vector storage.
  Its core binaries cover macOS x64/arm64, glibc Linux x64/arm64 and Windows
  x64. Check `ruvector info`; semantic commands download an embedding model
  on first use. Cisco Skill Scanner wheels require CPython 3.11–3.14 and
  support glibc Linux x64/arm64, macOS 14+ x64/arm64 and Windows x64; source
  builds on other platforms need Go 1.27.1+.
- Context Mode's upstream npm postinstall can repair existing Claude plugin
  registries/settings and normalize hooks during installation or updates.
  Agent adapter and MCP registration still need separate configuration.
- Snyk Agent Scan uses the `snyk-agent-scan` Python package and needs an
  account/token. Scans can start configured MCP commands, contact servers
  and submit component metadata for analysis; follow upstream consent and
  data-handling guidance. Model-backed evaluations, Firecrawl requests and
  Sentry AI features also require explicit configuration and service access.
- Sentry CLI here is npm `sentry` from `getsentry/toolkit`, distinct from
  `@sentry/cli` and its `sentry-cli` executable. Claude Code Log and Claude
  Replay generate artifacts containing session content; review before sharing.

The ENGIN-7 batch adds code context, browser/MCP tools and agent workflows:

- Code2Prompt and grepai prepare and retrieve repository context. grepai uses
  `yoanbernabeu/tap/grepai` with x64/arm64 macOS/Linux binaries and needs an
  embedding provider. Configure it and index selected repositories explicitly.
- Fabric uses Homebrew `fabric-ai`, including the executable name `fabric-ai`.
  It is distinct from the Python Fabric SSH tool. Browserbase Browse uses npm
  `browse` from the Stagehand repository, distinct from the SDK and legacy
  `bb` CLI. Its pinned Stagehand dependency requires Node 22.18+. Configure
  a local browser or cloud credentials separately.
- Pydantic AI CLI uses `clai` (Python 3.11+) on the upstream POSIX terminal
  platforms. Cisco MCP Scanner uses `cisco-ai-mcp-scanner`; upstream selects
  Python 3.13, which can be chosen with `UV_PYTHON=3.13`. Live-server scanning
  can start configured commands or contact servers; select targets and engines
  explicitly. The official MCP Filesystem Server also needs explicit allowed
  directories and client configuration before use.
- Langflow requires Python 3.10–3.14. Its `langflow` metapackage exposes the
  `langflow-base` dependency's CLI with `with_executables_from`, preserving
  package inventory, upgrades and removal. Older binaries need the source
  build or a release containing the ENGIN-4 uv metadata support described above.
- MLX LM's base method targets Apple silicon macOS 14+ and Python 3.11+.
  Linux CPU/CUDA extras are separate. Magentic UI's current MagenticLite release
  tests macOS arm64 and Windows x64 in WSL2; native Linux x64 is expected but
  untested upstream. Run its Linux method inside WSL on Windows, and configure
  the Quicksand VM, Linux KVM access and model credentials separately.
- Chroma's `chromadb` package supplies `chroma`; native wheels cover macOS
  x64/arm64, glibc Linux x64/arm64 and Windows x64. Dependencies can impose
  stricter OS/runtime requirements. Phoenix uses `arize-phoenix` and Python
  3.11–3.14; Hayhooks uses Python 3.10–3.14. Storage, data ingestion, tracing
  instrumentation, pipeline dependencies and server startup are explicit steps.
- n8n requires Node 24+. OpenAgents Control needs Bash, Git and OpenCode
  (Git Bash or WSL on Windows); the npm wrapper does not install its agent
  patterns until invoked. Apify also publishes `actor` and `apify-cli` aliases.
  Its `which` 7 dependency requires Node 22.22.2+ on 22.x, 24.15+ on 24.x,
  or 26+, despite the CLI's broader declared Node 20+ requirement.
  Select workflow activation, project setup, cloud deployment and model or
  browser downloads explicitly; installation does not run these operations.

The ENGIN-8 batch adds browser verification, research and service MCP tools:

- Playwright Test uses `@playwright/test` and supplies `playwright`; browser
  downloads, Linux libraries and project tests require separate setup. Chrome
  DevTools MCP requires a supported Chrome browser. Its usage statistics are
  enabled upstream by default; start it with `--no-usage-statistics` to opt out.
- Tavily, Exa, Brave Search, Perplexity and Firecrawl MCP need their provider
  credentials and MCP client configuration. Service requests can consume credits.
  Firecrawl MCP is separate from Firecrawl CLI. Use a current Node LTS runtime;
  Firecrawl and Neon require Node 22+, Azure requires Node 22+, and DBHub
  requires Node 22.5+. MongoDB supports Node 20.19+, 22.13+, or 24+.
- DBHub uses `@bytebase/dbhub`, not the unrelated unscoped package. Supabase's
  canonical source is `supabase/mcp`. Azure (`azmcp`) and Kubernetes use native
  optional npm packages for macOS/Linux/Windows x64 and arm64; retain optional
  dependencies and satisfy upstream OS library requirements.
- Hugging Face uses Python `huggingface-hub` and the `hf` executable. AWS
  Documentation MCP uses the normalized uv package name
  `awslabs-aws-documentation-mcp-server` while its executable retains dots:
  `awslabs.aws-documentation-mcp-server`. An isolated Python 3.12 installation
  verified this inventory mapping. Both require Python 3.10+.
- Redis and Qdrant also publish Python 3.10+ distributions. Qdrant needs a
  supported native embedding runtime; first use can download an embedding model.
  Configure endpoints, collections, database permissions and model choices
  separately. GitHub, Terraform and Grafana use macOS/Linux Homebrew formulas.
- Set account/project/cluster scope, authentication, read-only settings and tool
  selection before starting service MCP servers. Enabled tools may modify
  resources. Installing a package does not register an MCP client, authenticate,
  start services, provision resources or perform database operations.

The ENGIN-9 batch adds evaluation, observability, notebooks and service tools:

- Harbor uses Python `harbor` from `harbor-framework/harbor`, the Terminal-Bench
  creators' agent evaluation framework. It needs Python 3.12+ and also publishes
  `hb` and `hr`. SWE-ReX installs `swe-rex` and exposes `swerex-remote`, a remote
  shell runtime rather than an agent. These methods target macOS/Linux; Windows
  users can use WSL. Select Docker/cloud environments and credentials explicitly.
- BrowserTools MCP uses `@agentdeskai/browser-tools-mcp` and Node 22.19+.
  Version 2 includes its connector; load the Chrome DevTools extension and
  configure the MCP client separately. Capture begins when DevTools opens on
  a selected session. MCP for Blender is now `mcp-for-blender` from
  `ahujasid/mcp-for-blender`. Install and enable the Blender addon separately.
  Setup commands can edit client/addon files. Minimal anonymous usage telemetry
  is enabled by default; content collection requires opt-in. Set
  `DISABLE_TELEMETRY=true` to disable all telemetry.
- MCP Toolbox uses Homebrew `mcp-toolbox` but runs as `toolbox`; check for
  conflicts such as KaHIP. Neo4j uses Homebrew `neo4j-mcp`; current bottles cover
  Apple silicon macOS and x64/arm64 Linux, with source builds on other supported
  Homebrew hosts. Configure database access, toolsets and read-only settings.
- ClickHouse installs its base integration; embedded chDB needs the optional
  `chdb` extra. MotherDuck MCP also supports local DuckDB and defaults to
  read-only file connections. The community MCP Atlassian server is distinct
  from Atlassian's hosted remote service. Airtable and Resend need scoped
  credentials and explicit client configuration; enabled tools can modify data
  or send email. Resend uses `resend-mcp` and Node 22+.
- ContextForge uses `mcp-contextforge-gateway` and the `mcpgateway` command.
  It needs Python 3.12–3.13 and this method targets macOS/Linux (WSL on Windows).
  Generate secrets and configure authentication, storage and upstream access
  before starting it. Jupyter MCP uses normalized `jupyter-mcp-server`, also
  supplying `jupyter-mcp`; notebook extensions, server authentication, kernels
  and optional sandbox provider extras require separate setup.
- Open WebUI uses the Python `open-webui` distribution and Python 3.11–3.12;
  select a compatible interpreter with `UV_PYTHON=3.12`. Configure storage,
  authentication and model/tool providers before startup. First use may download
  embedding models. LitServe installs `litserve` plus a `lightning` alias;
  define services and install their model/framework dependencies separately.
- Logfire's `logfire` package includes the CLI; `logfire-sdk` alone does not.
  Opik, MLflow and Weights and Biases install their base CLIs. Configure tracing
  destinations, projects, authentication/offline modes and instrumentation
  explicitly. MLflow MCP/GenAI extras are separate, and `wandb` also installs
  `wb`. Prefect's published package supports Python 3.10–3.14 while current
  development requires 3.11+. Optional integrations, worker startup, flow runs,
  evaluations, artifact uploads and service deployment remain explicit steps.

The ENGIN-10 batch adds agent runtimes, compute, memory and workflow tools:

- PromptFlow installs the `promptflow` metapackage with
  `with_executables_from=promptflow-devkit`, exposing `pf` while preserving
  inventory, upgrades and removal. An isolated Python 3.12 uv installation
  verified this mapping. Older binaries need the ENGIN-4 metadata support
  described above. Flow tools, provider connections and Azure integrations are
  separate. Docling's published metapackage already exposes its own CLI and
  installs `docling-slim` with standard conversion features; it needs no override.
- Docling, Docling Serve and Docling MCP install distinct conversion, API-service
  and MCP CLIs. The latter uses `docling-mcp-server`. Choose compatible native
  dependencies, OCR/model backends and local/remote conversion before use.
  First conversion can download model weights; MCP registration, service
  authentication and document processing are explicit steps.
- Agent Stack uses `agentstack-cli` from `i-am-bee/agentstack`, distinct from the
  unrelated `agentstack` distribution. It requires Python 3.14, selectable with
  `UV_PYTHON=3.14`. Run `agentstack self install` separately to install its
  Lima VM/Kubernetes platform; Linux needs QEMU. On Windows the CLI runs
  natively in PowerShell with WSL2 available, rather than from inside WSL.
- GPUStack's Python method requires Python 3.10–3.12 and targets Linux; select
  `UV_PYTHON=3.12`. Current workers need Linux (WSL2 on Windows); macOS workers
  are unsupported upstream. Configure Docker, GPU/container drivers, workers,
  authentication and model backends separately. RamaLama and dstack use
  Homebrew-managed runtimes; current bottles cover Apple silicon macOS and
  x64/arm64 Linux, with source builds on other supported Homebrew hosts.
- Modal uses Python `modal`; Vast.ai uses `vastai` from `vast-ai/vast-cli`.
  RunPod uses `runpod/runpodctl/runpodctl` with universal macOS and x64/arm64
  Linux binaries. Configure account scope, credentials, workload images and
  storage before remote execution. `RUNPOD_NO_UPDATE_CHECK=1` disables the
  upstream CLI's own update check. OpenSandbox uses `opensandbox-cli` and `osb`,
  also publishing `opensandbox`; configure its separately deployed server.
- AWS AgentCore uses npm `@aws/agentcore` and Node 20+. Its postinstall detects
  older Python toolkit installations and may warn. Apify MCP Client uses
  `@apify/mcpc`, requires Node 22.12+ and publishes `mcpc`/`mcpc-bridge`.
  BMad uses the stable 6.12 npm installer, distinct from the v7 preview source;
  setup/scripts also need Python and uv. Installing its wrapper does not write
  project skills until its project install command is invoked.
- Trigger.dev uses npm `trigger.dev` and the `trigger` executable. Its wrapper
  declares Node 18.20+, while its PostHog dependency requires Node
  20.20+ on 20.x or 22.22+; use a current Node LTS runtime. Set
  `TRIGGER_TELEMETRY_DISABLED` to disable upstream telemetry. Configure projects,
  secrets, development workers and deployment explicitly.
- DeepCode uses `deepcode-hku` with Python 3.12+; starting a client can launch
  a persistent local service. Codeflash optimization can edit code, run tests
  and submit selected code to its service. Cognee uses `cognee-cli`; select
  datasets, storage and embedding/model providers before ingestion. ZenML
  integrations and stacks also require explicit configuration. Package
  installation does not run agent tasks, pull models or provision compute.

The ENGIN-11 batch adds agent memory, application tools and verification CLIs:

- MiMoCode uses npm `@mimo-ai/cli` and `mimo`. Its launcher downloads the native
  binary during postinstall or first launch on supported x64/arm64 platforms;
  the npm version identifies the launcher. Jumbo uses `jumbo-cli`; its Ink and
  native SQLite dependencies require a newer runtime than its wrapper declares.
  Node 22.13+ on 22.x or 24.x meets the verified floors; native builds may need
  compiler tooling. Initialize projects and agent instructions separately.
- Claude-Mem's global npm package supplies its launcher/library. The explicit
  install flow registers hooks and sets up its Bun worker and providers; it
  can install Bun and start services. Anonymous analytics are on by default;
  `claude-mem telemetry disable` opts out. Cloud sync is opt-in. Basic Memory
  1.0 installs without the older prerelease flag. Configure projects and MCP
  clients separately; `auto_update=false` disables its own updates and
  `BASIC_MEMORY_NO_PROMOS=1` disables promos and telemetry.
- Microsoft Agent Package Manager uses `apm-cli` and `apm`, distinct from
  unrelated package tools. Arcade MCP uses `arcade-mcp` and `arcade`, also
  supplying `arcade-mcp`. Instructor's canonical source is now
  `567-labs/instructor`. PraisonAI installs its base CLI and agent dependency;
  optional web/API/UI endpoints and framework adapters need separate extras.
- MinerU requires Python 3.11–3.14 and compatible native dependencies. An
  isolated Python 3.12 install verified its base CLI/help. Select document
  inputs, local/API backends, optional model features and weights explicitly.
  Agency Swarm requires Python 3.12+; agent/tool definitions, provider access
  and optional project/UI dependencies are separate setup steps.
- Gradio and Reflex provide application CLIs, not preconfigured agent apps.
  Select application code, provider credentials, authentication and network
  binding before starting or sharing a server. Reflex initialization can
  download frontend tooling and create files. Datasette installs its stable
  SQLite exploration/query API CLI; LLM/MCP integrations are separate plugins.
- Socket uses npm `socket` and publishes additional package-manager wrappers.
  Select account/project scope and dependencies explicitly; service-backed
  scans can send package metadata. Semgrep, SafeDep vet and Gitleaks provide
  security checks for agent-generated changes. Select rules, scan scope,
  reporting/redaction and any remote analysis before running them.
- Ruff, ty and prek provide lint, format, type and hook verification. Their
  methods and the security formulas target macOS/Linux Homebrew platforms.
  Hook execution can run configured third-party commands; fixes/formatting
  can change files. Package installation does not register hooks, scan code,
  run agents, import sessions or expose a service.

The ENGIN-12 batch adds orchestration, retrieval, MCP and agent infrastructure:

- MCP Python, LightRAG and LiteLLM use uv's `with_executables_from` metadata
  to select the main package's `cli`, `api` and `proxy` extras, respectively.
  The base distribution remains the inventory, update and removal identity.
  An isolated MCP install and subsequent upgrade verified that uv retains the
  extra and its executable. Older binaries need the uv metadata support
  described above. LightRAG storage/providers and LiteLLM routing/authentication
  need explicit configuration before serving requests.
- Skyvern installs the base CLI for configured remote workflows. Embedded
  local/server modes need extra dependencies, browsers and services. GraphRAG
  requires Python 3.11–3.13 and native scientific/NLP dependencies; choose input
  documents, model providers and storage before indexing.
- Microsoft Conductor installs directly from its Git source through uv, with
  Python 3.12+ and Git. Git AI builds its official Git source with Cargo and a
  current Rust/native toolchain. These methods avoid unrelated distributions
  with the same names. Source methods have no automatic release checks; use
  `agentmgr agent update conductor --force` or
  `agentmgr agent update git-ai --force`. Configure providers and agent hooks
  separately; a Cargo install does not run Git AI's hook installer.
- HumanLayer uses npm `@humanlayer/cli` and optional native binaries for
  macOS/Linux x64/arm64 or Windows x64. Configure account access and providers
  before starting a daemon. ElizaOS uses the published `@elizaos/cli` 1.x line
  and needs Bun on PATH; it has a Bun shebang and native database dependencies.
  Its current source branch may be newer than the published CLI.
- Entire and ToolHive use their upstream Homebrew casks on macOS/Linux.
  Entire also installs `git-remote-entire`; choose repository enablement, hooks
  and capture/sharing settings separately. ToolHive needs a container runtime
  and can conflict with its desktop-managed CLI. Its anonymous metrics can be
  disabled with `thv config usage-metrics disable`. MCPJungle uses its upstream
  Homebrew formula; deploy/configure the gateway and access control separately.
- Tensorlake installs its standalone CLI and `tl` alias into `~/.local/bin`
  through the checksum-verifying upstream installer, without changing shell
  profiles. Downloads must succeed before the temporary installer runs, and
  temporary files are cleaned up after success or failure. Put that directory
  on PATH. This method supports Linux x64/arm64
  and Apple silicon macOS; the installer has no Intel macOS artifact. The
  Python SDK does not supply this CLI. Use
  `agentmgr agent update tensorlake --force` for updates; sandbox/image
  provisioning requires separate authentication and explicit commands.
- Convex requires Node 22+. Better Auth uses the current npm `auth` package
  and Node 22.12+; it supplies both `better-auth` and the generic `auth` alias.
  Check command conflicts and choose project/database targets before running
  code generation, migrations or deployment. Coder workspace provisioning and
  IBM watsonx Orchestrate environments also require separate service setup.
- Homebrew `turso` supplies the local `tursodb` database shell and optional MCP
  mode. It is separate from the cloud-service CLI; current bottles cover Apple
  silicon macOS and x64/arm64 Linux. Agent Lightning supplies `agl-server` and
  `agl-controller` with Python 3.12+. vLLM's method targets Linux and standard
  NVIDIA CUDA wheels with Python 3.11–3.14; verify drivers, architecture and
  accelerator requirements upstream. Model weights, services and workloads
  remain separate setup steps.

The ENGIN-13 batch prioritizes GitHub stars among recently active terminal
tools. Every selection had a default-branch commit since November 1, 2026.
The research CSV records the repository creation date and star count alongside
the pinned activity and package evidence.

- Paseo, Paradev, Codync Host and Happier manage coding-agent sessions.
  Configure the host or daemon, client access and supported agent CLIs before
  launching sessions. Paradev also installs the legacy Superset executable
  names.
- Gentle AI configures supported agent harnesses. Gentle Shell is published as
  npm `gentle-pi` and runs as `gentle-shell`. Its npm postinstall can fetch or
  build the companion Gentle AI binary. OpenWiki generates project
  documentation and needs Node 22.22 or newer.
- Headroom uses uv with the `proxy` extra. Set `UV_PYTHON=3.13` to use the
  upstream recommended Python version. Pydantic Deep uses the `cli` extra.
  Both use the existing uv metadata support described above. HCOM ships
  platform-specific wheels containing its native executable.
- The npm launchers for Claurst, Alibaba Open Code Review and Ralph
  Orchestrator can download native executables during installation. Loki Mode
  can install Bun as an optional dependency. Select model credentials, project
  scope and permissions before starting agent workflows.
- Déjà Vu uses Homebrew formula `deja-vu` and executable `deja`. Choose which
  local session transcripts to index. Maki and Hax use their Homebrew
  distributions. Tau and Dulus use isolated uv environments. Qwen Audio Agent
  requires a compatible Node runtime, audio setup and a model provider.

ENGIN-14 adds 20 more tools with default-branch commits since November 1.
The follow-up research records GitHub stars, creation dates, pinned activity
and evidence for the actual terminal distribution.

- The Orca cask installs the CLI alongside its desktop runtime on macOS 13.4
  or newer. Container Use installs a CLI and its older `cu` alias. Configure
  the container runtime and MCP client explicitly.
- Prime Agent uses its upstream installer. Ensure `~/.local/bin` is on PATH
  and use a forced AgentManager update to fetch the current release. The
  installer can migrate an older installation. Removal unlinks the launcher
  and leaves its payload and session data on disk. Agent LSP requires separate
  language servers and explicit MCP configuration.
- PR-Agent uses its GitHub provider extra through uv. Select provider access
  and a pull request before starting a review. AWS Labs CLI Agent Orchestrator
  uses published macOS arm64 and Linux x64 wheels and needs tmux plus a
  supported agent CLI. Follow each entry's setup notes for model credentials,
  native dependencies and optional remote access.

Catalog 1.0.94 adds 20 more terminal tools selected for popularity and
default-branch activity since November 1. The research CSV records GitHub
stars, repository creation dates and package or release evidence.

- Multica, Ordewell, LoopTroop, CLIDeck, Open Walnut, MulmoTerminal and
  GridBash manage or present coding-agent sessions. Install the agent
  backends and choose workspace, daemon and remote-access settings separately.
- BrowserSkill's CLI needs its companion browser extension. Ante and
  BrowserSkill use their upstream installers. Ensure `~/.local/bin` is on
  PATH. Use a forced update for these tools and the Go-installed Numbat CLI.
  Numbat hook setup and AgentSight tracing require separate configuration.
- Oh My Agent needs Bun. RPI and GridBash use npm launchers for native
  platform binaries. Check each entry's runtime and platform notes before
  installing. Vibepod requires a container runtime, and Flameox profiling
  backends can have separate dependencies.

Catalog 1.0.95 adds 20 terminal tools with default-branch activity since
November 1. The evidence file records stars, repository dates, published
distribution versions, executable names and platform limits.

- Google Agent Executor uses the upstream shell installer and places `ax`
  in `~/.local/bin`. Configure its local or Kubernetes backend separately.
  ActPlane uses Cargo on Linux and needs a compatible kernel for eBPF
  policy enforcement. Use a forced update for either tool.
- Agent Swarm requires Bun. Claude Code Tools supplies session utilities
  and aliases that can overlap other installations. Agent Swarm onboarding
  and ADHDev remote access are separate
  operations. See the entry notes for Node version and platform requirements.
- HOL Guard and Tracekit supply local policy and trace commands. Choose
  capture scope and configure hooks explicitly. Codex Infinity is a
  separate terminal tool whose npm distribution targets x64 Linux and Windows.

## Inclusion announcements

The catalog update pull request records upstream announcements with links and
per-repository outcomes. Announcements use an appropriate upstream discussion
category or existing thread, identify the included tool, and link to
[AgentManager](https://github.com/kevinelliott/agentmanager). Existing announcements
are retained without duplicates. Repositories without a suitable venue are
recorded as skipped; unrelated bug reports are not used for announcements.

The initial ENGIN-2 outreach record is on
[PR #67](https://github.com/kevinelliott/agentmanager/pull/67#issuecomment-6216845583).
The [ENGIN-4 completion record](https://github.com/kevinelliott/agentmanager/pull/69#issuecomment-6247777800)
covers its 64 recent additions. The [ENGIN-5 record](https://github.com/kevinelliott/agentmanager/pull/70#issuecomment-6248132465)
covers 84 additions. The [ENGIN-6 record](https://github.com/kevinelliott/agentmanager/pull/71#issuecomment-6248466338)
covers 104 additions. The [ENGIN-7 record](https://github.com/kevinelliott/agentmanager/pull/72#issuecomment-6248707616)
covers 124 additions. The [ENGIN-8 record](https://github.com/kevinelliott/agentmanager/pull/73#issuecomment-6248942295)
covers 144 additions. The [ENGIN-9 record](https://github.com/kevinelliott/agentmanager/pull/74#issuecomment-6249319742)
covers 164 additions. The ENGIN-10 update expanded the October audit to 184 additions
across ENGIN-2 through ENGIN-10, preserving existing notices without duplicates.
The update PR records new announcements, unsuitable venues and any denied
posting permissions.

The [ENGIN-10 completion record](https://github.com/kevinelliott/agentmanager/pull/75#issuecomment-6249573388)
preserves that historical audit. ENGIN-11 uses the actual December 3–5 window:
its 20 new additions were the only catalog additions in that audit. ENGIN-12
expands the December 3–5 audit to 40 additions across ENGIN-11 and ENGIN-12,
checking prior notices directly and retaining them without duplicates. Its
update PR records new notices, unavailable venues and denied permissions.
The October notices remain historical records and are not reposted.
