# Architecture

Mycelium-Hypha is exposed in one aligned way for many AI clients as an MCP server. All knowledge (the metamodel, the grammar, the cross-references, the model library, the specification text) is generated on the user's own machine; nothing generated is distributed. [[Tools, Plugin and Extension|Tools-Plugin-And-Extension]] gives the short version; this page describes the design.

## Principles

1. **One binary**: a single `hypha` executable per platform holds the CLI verbs and the MCP server (`hypha serve`). Writes run in-process; there is no second process to provision or keep in sync.
2. **One interface for AI clients**: the MCP server. No client talks to the CLI or the files directly.
3. **Two portable layers**: the MCP server holds the capability (tools, resources, prompts); Agent Skills (`SKILL.md`) hold the procedure. Skills call MCP tools only.
4. **Read and write separated in code**: one `Hypha.Knowledge` library, with reading (layout, inventory, lookup, query API) kept apart from writing (fetch, generation, install, use, remove) by namespace. Reading code never calls the write path.
5. **Safe concurrent writers**: every client starts its own server, so writes to the shared folder go through one cross-process release-operation lock, and readers notice changes made by other processes.
6. **One knowledge location** per user, `HYPHA_HOME`, shared by every client.
7. **Shared contracts**: the generators and the readers use the same C# types for every JSON artifact.
8. **Clients are packaging only**: one repository carries every client's manifest over the same `skills/` and the same `hypha-launch`; no client has logic of its own.
9. **Tools first**: every capability works through the tools plus the server's `instructions`, because some clients never load skills, resources or prompts.
10. **Local only**: every client runs `hypha` on the user's machine over standard input and output. Web-only clients that need a remote server are out of scope.

**Why one binary**, and not a small ahead-of-time compiled server beside the CLI: an MCP server is started once per session, so AOT's main benefit, startup time, barely matters, and a self-contained single-file build needs no installed runtime either. The generators (uml4net, Handlebars) are not AOT-compatible and must run on the user's machine, so one non-AOT binary avoids a second process, a contract between the two and a version pin between them. The cost is a larger download, about 35 MB zipped per platform, which a user needs for a first release install anyway.

## Components

| Component | Kind | Role |
| --- | --- | --- |
| `Hypha.Knowledge` | Library | Reading: layout, inventory, contracts and typed readers, lookup, query API, search, grounding. Writing: discovery, fetch, generator orchestration, install, use and remove, the release-operation lock |
| `Hypha.Knowledge.Metamodel` | Library | XMI to the metamodel artifacts (uml4net, Handlebars), for releases and for the API's PIM |
| `Hypha.Mcp` | Library | The MCP tools, resources, prompts and instructions, over `Hypha.Knowledge` |
| `Hypha.Tools` | Executable `hypha` | Hosts everything: the CLI verbs and `hypha serve` |
| `Hypha.Launcher` | Executable `hypha-launch` (NativeAOT, a few MB) | The single entry point for every plugin format and the `.mcpb` bundle: downloads the matching `hypha` once, then runs `hypha serve` |
| `spec-extract` | Python | Specification PDFs to `spec/` text; run by `Hypha.Knowledge` through `uv` |
| Agent Skills | Markdown | Grounding discipline, version choice, when to cite and when to reason |
| Client packages | Packaging | The Claude plugin, the Agent Plugin, the Gemini extension, the Claude Desktop bundle, the VS Code extension |

The two knowledge libraries share the `Hypha.Knowledge` namespace root: `Hypha.Knowledge` reads, produces and manages the knowledge; `Hypha.Knowledge.Metamodel` generates the metamodel from XMI. Reading and writing are one library, not two, because every write-side component also reads (the installers read `versions.json`, the cross-reference generator reads the index), and no consumer needs the read side alone; they stay apart by namespace instead.

## Component diagram

```mermaid
flowchart TB
    subgraph Clients["AI clients"]
        CC["Claude Code<br/>(Claude plugin)"]
        AP["Copilot · Cursor · Codex · Kiro<br/>(Agent Plugin)"]
        GE["Gemini CLI<br/>(extension)"]
        CD["Claude Desktop<br/>(.mcpb)"]
        MC["Junie · Devin Desktop · Zed · Cline<br/>(manual config)"]
        VS["VS Code + Copilot<br/>(VS Code extension)"]
    end

    SK["Agent Skills<br/>SKILL.md"]
    L["hypha-launch<br/>(NativeAOT, a few MB)"]

    subgraph H["hypha (self-contained, single file)"]
        CLI["CLI verbs<br/>discover · fetch · generate · list · lookup · query · use · remove · check · migrate · api · move-window"]
        SRV["hypha serve<br/>Hypha.Mcp"]
        K["Hypha.Knowledge"]
        MG["Hypha.Knowledge.Metamodel"]
    end

    SE["spec-extract<br/>(Python via uv)"]
    HH[("HYPHA_HOME<br/>knowledge/ · sources/ · bin/ · toolchain/")]
    UP[("Upstream<br/>OMG / GitHub")]
    GR[("GitHub releases<br/>hypha binaries")]

    CC & AP & GE & CD & MC -- "start (stdio)" --> L
    L -- "download once" --> GR
    L -- "runs" --> SRV
    VS -- "starts its bundled hypha" --> SRV
    CC & AP & GE -. "load" .-> SK
    SK -. "names tools" .-> SRV

    SRV --> K
    CLI --> K
    K -- "runs generators" --> MG
    K --> SE
    K -- "read" --> HH
    K -- "fetch" --> UP
    K & MG & SE -- "write (lock)" --> HH
```

## Project dependencies

```mermaid
flowchart LR
    Know["Hypha.Knowledge"]
    MG["Hypha.Knowledge.Metamodel"]
    Mcp["Hypha.Mcp"]
    Tools["Hypha.Tools<br/>(exe: hypha)"]
    Launch["Hypha.Launcher<br/>(AOT exe)"]

    MG --> Know
    Mcp --> Know
    Mcp --> SDK["ModelContextProtocol"]
    Tools --> Mcp
    Tools --> Know
    Tools --> MG
    MG --> UML["uml4net"]
```

- `Hypha.Knowledge` depends on nothing in the repository, and on neither uml4net nor Handlebars. `Hypha.Knowledge.Metamodel` references it (for `IKnowledgeGenerator`, the layout and the metamodel contracts), never the reverse; `Hypha.Tools` registers the metamodel generators into the same collection at startup.
- Inside `Hypha.Knowledge`, reading code (layout, inventory, lookup, query API) makes no network calls and never calls the write path.
- `Hypha.Mcp` is a library, hosted by `hypha`. The CLI verbs and the MCP tools call the same `Hypha.Knowledge` methods, so they return the same answers by construction.
- `Hypha.Launcher` references nothing else in the repository.

## Runtime flows

**A read (most requests)**

```mermaid
sequenceDiagram
    participant A as AI client
    participant S as hypha serve
    participant Q as Knowledge (query API)
    participant H as HYPHA_HOME
    A->>S: tools/call hypha_metaclass {question: "subclasses", name: "Usage", concrete: true}
    S->>Q: Subclasses("Usage", concrete: true, tag: default)
    Q->>H: load metamodel.json (once per release, cached)
    Q-->>S: result + grounding (DERIVED, release, source)
    S-->>A: result
```

**A write (installing a release), in-process**

```mermaid
sequenceDiagram
    participant A as AI client
    participant S as hypha serve
    participant K as Knowledge
    participant H as HYPHA_HOME
    A->>S: tools/call hypha_install_release {tag: "2026-05"}
    S->>K: Install("2026-05", progress)
    K->>H: acquire the release-operation lock
    K->>H: fetch sources/, generate knowledge/ (spec-extract via uv)
    K-->>S: progress events → MCP progress notifications
    K->>H: update versions.json (the default last, once generated), release the lock
    S-->>A: installed, default = 2026-05, artifacts generated
```

**Another client changed the knowledge.** A second server (VS Code while Claude Code is open, say) installs or switches a release. Nothing needs telling: the query API reads the version manifests on every call, and reads a generated file again once its size or write time changes, so no cached answer outlives a change.

**A session starts.** The client starts the server, through `hypha-launch` or directly. At `initialize` the server sends its `instructions`, the grounding rules. The first time a server reads an empty `HYPHA_HOME`, it copies in what the plugin and the VS Code extension installed in their own folders, once, beside answering. The model calls `hypha_release_status` when a skill or the user needs it; if nothing is installed, it offers `hypha_install_release`, and `hypha_check_releases` tells it when a newer release is offered.

## Reading and writing in `Hypha.Knowledge`

Reading is read-only, makes no network calls, uses source-generated JSON, is thread-safe, and loads each release lazily once:

1. **Layout and path resolution** (`Layout/`), including which folder is `HYPHA_HOME`.
2. **Release inventory**: `knowledge/versions.json` and `knowledge/api/versions.json`, the installed releases and API versions, the defaults, which artifacts are generated; changes by other processes are noticed.
3. **Typed contracts and readers** for `metamodel.json`, `cross-references.json`, `keywords.json`, the model-library and worked-example indexes, and the API's cross-references, OpenAPI index and PIM. The generators write these same types.
4. **Paged lookup** (`Lookup/`).
5. **The query API**: subclasses, classes with a feature typed by a type, the origin of an inherited attribute, redefinitions, the clauses, grammar productions and feature assignments of an element, from a feature to its productions, model-library declarations, API types and operations.
6. **Specification text** for citation, with an explicit "not generated" status.
7. **Search and addressing**: search by name and kind over metaclasses, library declarations, clauses and worked examples; `hypha://{tag}/{kind}/{name}` built, parsed and resolved only through the index.
8. **Grounding** on every result: `NORMATIVE`, `MODEL` or `DERIVED`, with the release and the source.

Validation reasoning stays in the skill; the query API supplies the facts. Writing adds what reading leaves out: discovery, fetch, generation, install, use and remove. Its operations report progress through one `IProgress<KnowledgeProgress>`, which the CLI shows as a live display and the MCP server sends as progress notifications.

## The MCP server, `hypha serve`

The official `ModelContextProtocol` C# SDK, over standard input and output, registering its tools, resources and prompts explicitly. It logs to standard error only.

- **Tools**, the primary surface, since every client supports them: all prefixed `hypha_`, and kept under 20, since a client may cap the tools of all its servers combined (Windsurf, now Devin Desktop, capped them at 100). The query tools group related questions behind a `question` argument whose values are the `hypha query` verb names, and the three release-changing tools take an `axis` argument, `release` or `api`, so the Systems Modeling API adds no tools. See [[Skills and the MCP Server|Skills-And-MCP-Server]] for each one.
- **Resources**: the template `hypha://{tag}/{kind}/{name}` over the generated pages. An address names its page exactly, and every address in a JSON answer carries its `uri`. Everything is also reachable through a tool, since client support for resources is uneven.
- **Prompts**: guided flows: `overview`, `explain_metaclass`, `cite_specification`, `validate_notation`, `api_lookup`.
- **`instructions`**: the grounding rules and a short "which tool when" guide. It is the only guidance a client without skills (Claude Desktop, or a manual-config client whose skills were not copied) gets, so it is written to be enough on its own.

## The `hypha` executable

- **Verbs**: `discover`, `fetch`, `generate`, `list`, `lookup`, `query` (one verb per question), `use`, `remove`, `check`, `serve`, `migrate`, `api` and `move-window`.
- **Build**: self-contained, single file, per platform (`win-x64`, `linux-x64`, `linux-arm64`, `osx-x64`, `osx-arm64`). Not trimmed, because uml4net and Handlebars use reflection, and not ReadyToRun: measured, it would answer a first query 230 ms sooner, for an executable half again as big.
- Also published as a .NET tool, `Hypha.Tools`.

## The launcher, `hypha-launch`

The single entry point every client package starts. A package is a git repository or a zip archive, so it can carry a small launcher but not a `hypha` of tens of MB per platform.

- **On start**: make sure the `hypha` version the package names (`bin/hypha-launch.json`) is in `HYPHA_HOME/bin/<version>/<rid>/`, downloading it and checking it against the release's checksum table the first time, then run `hypha serve` with standard input and output passed through. The launcher and `hypha` come from the same release, so the only contract between them is "start this exact version".
- **A first start keeps no client waiting**: the launcher answers at once, downloads meanwhile, then hands over to `hypha serve` and tells the client its tools, resources and prompts changed.
- **One path on every platform**: a client's configuration names one command, with no switch on the operating system. `bin/hypha-launch.exe` is found from the extensionless path on Windows; on macOS and Linux, `bin/hypha-launch` is a POSIX script that execs `bin/<rid>/hypha-launch`.
- **No client path variables**: it resolves its own location and `HYPHA_HOME` itself, never `${CLAUDE_PLUGIN_ROOT}` or the like.
- **Failures the model can see**: if the download is blocked (offline, a proxy, a client sandbox such as Codex's `network_access`), the launcher serves a minimal MCP server itself, whose one tool, `hypha_status`, says what is wrong and how to fix it.
- It honours `HTTPS_PROXY`, `GITHUB_TOKEN` and `GH_TOKEN`, and `HYPHA_BIN`, an installed `hypha` to start instead, for offline or locked-down machines.

## Data: `HYPHA_HOME`

One per-user folder, which `HYPHA_HOME` can move (to an absolute path):

```
HYPHA_HOME/
├── knowledge/
│   ├── versions.json            the default and the installed language releases
│   ├── <tag>/                   metamodel/, textual-notation/, model-library/, spec/, cross-references.json
│   └── api/
│       ├── versions.json
│       └── <version>/
├── sources/                     the fetched upstream inputs
├── bin/<version>/<rid>/         the hypha binaries hypha-launch provisioned
├── toolchain/                   uv, its Python, and the specification extractor
└── .release-operation.lock      the release-operation lock
```

The schemas of the generated JSON stay committed in the repository's `knowledge/`. See [[The Knowledge Base|Knowledge-Base]].

## Contracts

| Contract | Between | Defined in |
| --- | --- | --- |
| The knowledge artifacts' JSON and schemas | Generators and readers | `Hypha.Knowledge`'s types and their source-generated contexts, and `knowledge/*.schema.json` |
| MCP tool names, arguments and results | The server, and AI clients and skills | `Hypha.Mcp` |
| `hypha://{tag}/{kind}/{name}` | Resources, search results | `Hypha.Knowledge` |
| Grounding tiers | Every answer | The query API's result types; the rules in `instructions` and the skills |
| The CLI's `--json` output | `hypha` and scripts | `Hypha.Knowledge`'s result types |
| The `hypha` version the launcher starts | `hypha-launch` and `hypha` | `hyphaVersion` in `manifest.source.json`, rendered into `bin/hypha-launch.json` |
| Client manifests | The repository and each client | Rendered from `manifest.source.json` |

## Packaging: one repository, every manifest

Agent Plugins is the portable packaging standard (a root `plugin.json` with `$schema`, `skills/`, `mcp.json`); Claude Code and Gemini CLI keep formats of their own. Every manifest shares the same `skills/` and `bin/hypha-launch`.

```
mycelium-hypha/
├── plugin.json                  Agent Plugins manifest
├── mcp.json                     Agent Plugins MCP configuration → bin/hypha-launch
├── .claude-plugin/
│   ├── plugin.json              Claude Code manifest (mcpServers → bin/hypha-launch)
│   └── marketplace.json         (also read by Copilot CLI)
├── gemini-extension.json        Gemini CLI manifest (mcpServers → bin/hypha-launch)
├── packaging/mcpb/manifest.json the Claude Desktop bundle's manifest
├── skills/                      the shared Agent Skills
└── bin/
    ├── hypha-launch             POSIX dispatch script
    ├── hypha-launch.exe         Windows launcher
    ├── hypha-launch.json        the hypha version the launcher starts
    └── <rid>/hypha-launch       macOS and Linux launchers
```

Every manifest is rendered from one source, `manifest.source.json` (name, version, description, the server's command, `hyphaVersion`), and a test fails the build when one drifts. Release assets are not committed: a tools release attaches the self-contained `hypha` per platform; a plugin release attaches one `hypha-<version>.mcpb` for Claude Desktop, which holds the committed `bin/` folder as `server/` and so serves every platform through the same dispatch script. Claude Code's server entry is in its manifest, not in a root `.mcp.json`, which Claude Code would also load as this repository's own project configuration.

**The VS Code extension** is the one package that does not use the launcher: it bundles a `hypha` built from a `tools-v` tag in each platform's VSIX, and hands it to Copilot through `vscode.lm.registerMcpServerDefinitionProvider`. It has no tools, commands or storage of its own, and passes no `--repository-root`, so it reads `HYPHA_HOME` like every other client.

## Clients

| Client | Package | Install | Skills | Notes |
| --- | --- | --- | --- | --- |
| Claude Code | Claude plugin | `/plugin marketplace add` + install | Yes | Not an Agent Plugins client |
| VS Code + Copilot | VS Code extension, or the Agent Plugin | Marketplace | Agent Plugin: yes | |
| Copilot CLI / Copilot app | Agent Plugin | `copilot plugin install` | Yes | |
| Copilot cloud agent | Agent Plugin | `enabledPlugins` in `.github/copilot/settings.json` | Yes | A fresh environment per run: the first install runs every time |
| Cursor | Agent Plugin | Marketplace or team marketplace | Yes | |
| OpenAI Codex (CLI, IDE, ChatGPT desktop) | Agent Plugin | `/plugins` | Yes | Its sandbox may block the network; check `network_access` |
| AWS Kiro | Agent Plugin | Plugin install | Yes | |
| Gemini CLI | Gemini extension | `gemini extensions install <repo url>` | Yes | |
| Claude Desktop | `.mcpb` bundle | Open the file | No | Relies on `instructions` |
| JetBrains Junie / AI Assistant | Manual configuration | `~/.junie/mcp/mcp.json`, skills in `~/.junie/skills/` | Yes (copied) | |
| Devin Desktop (formerly Windsurf) | Manual configuration | `~/.config/devin/mcp_config.json`, skills in `~/.config/devin/skills/` or `~/.agents/skills/` | Yes (copied) | Windsurf capped all servers at 100 tools |
| Zed | Manual configuration | `context_servers` in `settings.json`, skills in `~/.agents/skills/` | Yes (copied) | Skills for the Zed Agent only |
| Cline | Manual configuration | `cline_mcp_settings.json`, skills in `~/.cline/skills/` | Yes (copied) | |
| Roo Code | n/a | n/a | n/a | **Left out**: discontinued in May 2026 |
| claude.ai web, ChatGPT web | n/a | n/a | n/a | **Out of scope**: remote servers only |

Client support was checked in November 2026. The formats move fast, so check a client's own documentation before relying on its row.

A manual-configuration client gets a snippet ([docs/other-clients.md](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/docs/other-clients.md)) pointing at the launcher in a clone of the plugin's release tag, which also holds the skills to copy. No client contains tools, agents or hooks of its own.

## Alignment and verification

- **Two version lines in one file**: `manifest.source.json` holds the package version of the plugin and every client manifest, and the `hypha` version the launcher downloads. A skill or wording fix can ship as a package release without a new `hypha` build.
- **Manifest drift check**: every manifest matches its single source.
- **Tool-name lint**: every tool name a skill or prompt mentions exists in the server, by its bare name. Clients add their own prefix (Claude Code shows `mcp__<server>__hypha_metaclass`), so skills name tools bare.
- **Stdio integration tests**: an SDK client against a real `hypha serve` over a fixture knowledge base, including a default switch and progress for a call that carries a token.
- **Concurrency**: the release-operation lock refuses a second holder, or under `hypha serve` waits for it, and recovers a lock its holder left behind; generated files are written through a temporary file renamed over the target, so a reader in another process sees the old file or the new one, never half of one.
- **First start, on every platform**: the **First start** workflow starts the committed launcher as a client does against a published tools release, on Windows, Linux and macOS (x64 and arm64), through to an install and a query.
- `dotnet test` leaves the working tree clean.

## If the single binary becomes a problem

Should `hypha` turn out too large to download or too slow to start, the way out is an AOT-compiled `hypha serve` for reads only, with every write delegated to the full binary. That read-only server would also be the first consumer to justify splitting `Hypha.Knowledge` into a read project and a write project; until one exists, they stay one library, apart by namespace.
