# Tools, Plugin and Extension

mycelium-hypha ships three things, each with a version and a release of its own. The plugin and the extension both run the tools. [[Architecture]] gives the design behind it.

## The tools: the `hypha` program

`hypha` is where everything that knows about SysML v2 and KerML lives. It fetches the OMG sources of a release from GitHub, generates the knowledge from them (the metamodel, the grammar, the standard model library, the specification text and the cross-references) into the `HYPHA_HOME` folder, and answers from it. Its verbs (`hypha query`, `hypha lookup`, `hypha list`, ...) answer on the command line; `hypha serve` runs it as an MCP server, whose tools an AI client calls.

- **Code**: `tools/`: the CLI (`hypha-cli`), the MCP server (`hypha-mcp`) and the knowledge generation (`knowledge-gen`, `metamodel-gen`, `spec-extract`).
- **Released** as a `tools-vX.Y.Z` tag: a `dotnet tool` on [NuGet](https://www.nuget.org/packages/Hypha.Tools) (`Hypha.Tools`), and a self-contained executable per platform (`win-x64`, `linux-x64`, `linux-arm64`, `osx-x64`, `osx-arm64`) attached to the GitHub release.
- **Used directly** by developers, scripts and CI; everyone else gets it through the plugin or the extension. See [[Hypha CLI|Hypha-CLI]].

## The plugin: what an AI client installs

The plugin holds almost no logic of its own:

- `skills/`: how to answer SysML v2 questions with hypha's tools (see [[Skills and the MCP Server|Skills-And-MCP-Server]]).
- `bin/hypha-launch`: a small native launcher (`tools/hypha-launcher`), committed per platform, since a plugin is a git repository or a zip.
- The manifests every kind of client reads, all rendered from `manifest.source.json`: `.claude-plugin/` (Claude Code), `plugin.json` and `mcp.json` (Agent Plugins: Copilot, Cursor, Codex), `gemini-extension.json` (Gemini CLI) and `packaging/mcpb/` (the Claude Desktop bundle).

When a client starts it, the launcher reads the tools version `bin/hypha-launch.json` names, downloads that `hypha` from its `tools-v` release once, checks it against the checksums in the release notes, keeps it in `HYPHA_HOME` and hands the client over to `hypha serve`. On a first start it answers the client at once and tells it the tools have changed once the download is done, so the client never waits; if there is no `hypha` to start, its one tool `hypha_status` says why. The plugin is the tools, delivered and started for you.

It is released as a `vX.Y.Z` tag, through the marketplace in `.claude-plugin/marketplace.json`, with the `.mcpb` bundle for Claude Desktop attached to its GitHub release.

## The VS Code extension: the same server for GitHub Copilot

The extension (`extensions/vscode/`) registers `hypha serve` as an MCP server for Copilot, and has no tools, commands or storage of its own. Unlike the plugin it does not download `hypha`: each platform's VSIX bundles one, built from a `tools-v` tag. It is published to the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=mycelium-cmbse.mycelium-hypha) and to [Open VSX](https://open-vsx.org/extension/mycelium-cmbse/mycelium-hypha) (for VSCodium, Cursor and the other editors that install from it), marked as a preview, for Windows x64 and Linux x64/arm64.

## How they fit together

```
                  tools: hypha (CLI, MCP server, knowledge generation)
                 /                                                  \
 plugin: downloads it on first start                  extension: bundles it in its VSIX
 (launcher, skills, manifests)                        (registers it for Copilot)
        |                                                           |
 Claude Code, Claude Desktop, Copilot, Cursor,                VS Code with Copilot
 Codex, Gemini CLI, Junie, Zed, ...
                 \                                                  /
         one shared HYPHA_HOME: a release installed once answers in every client
```

- **One shared folder.** Every client's server uses `HYPHA_HOME` (by default `hypha` in the per-user application data folder: `%LOCALAPPDATA%` on Windows, `$XDG_DATA_HOME` or `~/.local/share` on Linux, `~/Library/Application Support` on macOS), so a release installed from one client answers in all of them. Several servers can run at once: a release change takes a lock, and under `hypha serve` waits for another's to finish.
- **The tools are released first.** A plugin or an extension that names a tools version cannot start before that version is published. See [[Build and Release|Build-And-Release]].
- **Their versions move on their own.** The tools take a major version when what they generate or read changes incompatibly; the plugin when what it gives a client is removed or changed; the extension by its own rule (an odd minor is a Marketplace pre-release).
