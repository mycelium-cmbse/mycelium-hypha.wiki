# Getting Started

> This page covers using Hypha from an AI client. To run the `hypha` command yourself, see [[Hypha CLI|Hypha-CLI]]; to work on Hypha, see [[Developers Experience|Developers-Experience]].

Nothing else needs installing: no .NET, Python, Git or `jq`. The first time a client starts Hypha's server, the launcher downloads the matching `hypha` (a few seconds, about 35 MB) and keeps it in the per-user `hypha` folder, `HYPHA_HOME`. Every client on the machine shares that folder, so a release installed from one answers in all of them.

## Install

### Claude Code

```
/plugin marketplace add mycelium-cmbse/mycelium-hypha
/plugin install hypha@mycelium
```

The plugin registers the server as `hypha`; `/mcp` shows it once a session has started. `/overview` shows what Hypha can do, with example prompts.

### VS Code with GitHub Copilot

Install **Hypha – SysML v2 and KerML** from the Extensions view, or from its [Marketplace page](https://marketplace.visualstudio.com/items?itemName=mycelium-cmbse.mycelium-hypha). It is published for Windows x64 and Linux x64/arm64, which also covers WSL and SSH remotes, and needs VS Code 1.101 or later. VSCodium, Cursor and the other editors that install from [Open VSX](https://open-vsx.org/extension/mycelium-cmbse/mycelium-hypha) find it there. It bundles its own `hypha`, so it downloads nothing. Use Copilot Chat in Agent mode: the hypha tools are in its tools picker.

### Claude Desktop

Download `hypha-<version>.mcpb` from the newest plugin [release](https://github.com/mycelium-cmbse/mycelium-hypha/releases) and open it: Claude Desktop installs it as an extension.

### Other clients

Copilot, Cursor and Codex read the plugin as an Agent Plugin, and Gemini CLI as an extension. JetBrains Junie, Devin Desktop, Zed and Cline start the server from a configuration file you write once: [docs/other-clients.md](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/docs/other-clients.md) gives it for each.

## First use

1. Ask, for example, *"what SysML v2 releases are available?"* The server reports that nothing is installed yet, names what is offered upstream and asks which release to install.
2. Ask it to install one. `hypha_install_release` downloads the release's sources and generates its knowledge, reporting progress; it takes a few minutes, most of it the specification text. The release becomes the default once it is generated.
3. Ask your real question. Every answer names the release it came from, and answers from the default unless you name another.

**GitHub's rate limit.** Without a token, GitHub allows 60 API requests an hour; a check costs about three and an install about five. When few are left, the answers carry a notice; set `GITHUB_TOKEN` (or `GH_TOKEN`) to a GitHub token, which needs no scopes, where the client starts the server to raise the limit to 5,000.

**Coming from an earlier Hypha.** The first start copies the releases the Claude plugin and the VS Code extension installed in their own folders into `HYPHA_HOME`, once. A release generated in an older format is left out, because it would answer wrongly: `hypha_release_status` names each one it left out, and installing it again fixes it.

## Example prompts

- **Metamodel**: "What features does `PartUsage` own and inherit?", "Which metaclasses specialize `Feature`?", "How does `ConnectionUsage` relate to `ConnectionDefinition`?"
- **Model library**: "What does `ISQBase::mass` look like?", "Where is `ScalarValues::Real` defined?"
- **Systems Modeling API**: "Which operation creates a project?", "What does the `Commit` schema hold?"
- **Specification**: "What does the SysML v2 spec say about conformance?", "Quote the normative rule for redefinition."
- **Validation**: "Is this valid SysML v2? `part def Vehicle { attribute mass : Real[2..1]; }`"
- **Releases**: "What releases are available?", "Install the newest", "Switch to 2026-04", "Remove 2026-03", "What changed between 2026-04 and 2026-05?"

## Releases

KerML and SysML v2 are released on a rolling tag cadence (`YYYY-MM`), and Hypha generates its knowledge **per release tag**; the Systems Modeling API is a version axis of its own. Nothing is pre-installed. Ask in plain language, and the server's release tools (`hypha_check_releases`, `hypha_install_release`, `hypha_use_release`, `hypha_remove_release`) do it; installing and removing ask first, since one takes real time and bandwidth and the other deletes that release's files for good.
