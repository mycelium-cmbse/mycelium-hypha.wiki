## Introduction

**Hypha** is the AI agent of the Mycelium ecosystem, a connecting filament between engineers and the OMG **SysML v2** and **KerML** specifications. It gives grounded answers about the KerML and SysML v2 metamodel, the standard model library, the Systems Modeling API, the normative specification text and SysML v2 textual-notation validation, every one saying which release it came from and how far it can be trusted.

Hypha answers through an **MCP server**, `hypha serve`, so it works in any AI client that starts one: Claude Code, Claude Desktop, VS Code with GitHub Copilot, Cursor, Codex, Gemini CLI, JetBrains Junie, Devin Desktop, Zed and Cline. The knowledge it answers from is fetched and generated on your own machine, on request, into one folder every client shares.

The repository ships three things, each with a version of its own: the **tools** (the `hypha` program), the **plugin** (what an AI client installs) and the **VS Code extension**. [[Tools, Plugin and Extension|Tools-Plugin-And-Extension]] explains how they fit together.

```
mycelium-hypha/
├── .claude-plugin/    The Claude Code plugin and marketplace manifests
├── bin/               The MCP server's launcher: starts the hypha server, downloading it the first time
├── skills/            Conversational workflows (metamodel lookup, API lookup, spec citation, validation, ...)
├── packaging/mcpb/    The Claude Desktop bundle's manifest
├── extensions/vscode/ The VS Code extension for GitHub Copilot
├── knowledge/         The knowledge base's schemas; a source checkout generates releases here
├── sources/           The raw OMG inputs a source checkout fetches, one folder per release tag
└── tools/             The hypha tools: the CLI, the MCP server, the launcher and the knowledge generation
```

## Using Hypha

- **[[Getting Started|Getting-Started]]**: installing Hypha in your client, installing your first release, example prompts.
- **[[Tools, Plugin and Extension|Tools-Plugin-And-Extension]]**: the three things the repository ships, and how they depend on each other.
- **[[Architecture]]**: the design: its principles, the components and their dependencies, the runtime flows, the launcher, `HYPHA_HOME`, the contracts, the packaging and every client.
- **[[Skills and the MCP Server|Skills-And-MCP-Server]]**: the server's tools, resources and prompts, the skills that use them, and the provenance model behind every answer.
- **[[The Knowledge Base|Knowledge-Base]]**: what Hypha answers from: the metamodel, the specification text, the textual notation, the model library, the Systems Modeling API and the cross-references.
- **[[Hypha CLI|Hypha-CLI]]**: the `hypha` command, for scripts, CI and anyone who would rather run it by hand.

## Building Hypha

- **[[Generation Pipelines|Generation-Pipelines]]**: how the upstream OMG sources become the knowledge base (`metamodel-gen`, `knowledge-gen`, `spec-extract`).
- **[[Developers Experience|Developers-Experience]]**: the solution, build and test commands, conventions and contribution workflow.
- **[[Build and Release|Build-And-Release]]**: continuous integration, and how the tools, the plugin and the extension are released.
- **[[Sources and Licensing|Sources-And-Licensing]]**: the upstream repositories, and how their licenses shape what is committed and what is generated locally.

## Code Quality

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=coverage)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)

## Sources

The knowledge base comes from three upstream repositories, one release tag at a time, and one OMG document:

- [Systems-Modeling/SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation): the metamodel XMI.
- [Systems-Modeling/SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release): the specification PDFs, the textual-notation grammar, the example models and the standard model library.
- [Systems-Modeling/SysML-v2-API-Services](https://github.com/Systems-Modeling/SysML-v2-API-Services): the OpenAPI document of the Systems Modeling API.
- The Systems Modeling API's platform-independent model (PIM), from the OMG document server.

See [[Sources and Licensing|Sources-And-Licensing]] for how each input's license shapes what is committed to this repository.

## License

This repository's own code and content are licensed under **Apache-2.0**: see [LICENSE](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/LICENSE) and [NOTICE](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/NOTICE).

## Contributions

Contributions are welcome: see [[Developers Experience|Developers-Experience]] and the [contribution guidelines](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/.github/CONTRIBUTING.md).
