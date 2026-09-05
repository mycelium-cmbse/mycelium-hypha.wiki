## Introduction

**Hypha** is the AI agent of the Mycelium ecosystem, a connecting filament between engineers and the OMG **SysML v2** / **KerML** specifications. It ships as a **Claude Code plugin** – skills and subagents that give grounded answers about the KerML and SysML v2 metamodel, the standard model library, the normative specification text and SysML v2 textual-notation validation.

This repository is two things in one:

1. **The `hypha` Claude plugin** – `.claude-plugin/`, `skills/`, `agents/`, `commands/`, `hooks/`: the conversational surface a user installs. It reads a knowledge base that is fetched and generated on the user's own machine, on request; nothing per-release ships in the plugin itself.
2. **The generation pipelines** (`tools/`) that build that knowledge base from the upstream OMG sources. These are not part of the installed plugin, see [[Developers Experience|Developers-Experience]] if you want to work on them.

```
mycelium-hypha/
├── .claude-plugin/   Plugin + marketplace manifests
├── hooks/            SessionStart hook – checks installed releases against upstream
├── skills/           Conversational workflows (metamodel lookup, spec citation, validation, ...)
├── agents/           Subagents backing those skills
├── commands/         Slash commands (/overview)
├── knowledge/        Knowledge base – fetched and generated locally, one folder per release tag
├── sources/          Raw OMG inputs – fetched locally, one folder per release tag
└── tools/            Generation pipelines (not part of the installed plugin)
```

## Using Hypha

- **[[Getting Started|Getting-Started]]** – installing the plugin, fetching your first release, example prompts.
- **[[Skills and Agents|Skills-And-Agents]]** – what each skill and subagent does, and the provenance model behind every answer.
- **[[The Knowledge Base|Knowledge-Base]]** – the on-disk shape of everything Hypha reads from: metamodel, spec text, textual notation, cross-references.
- **[[Hypha CLI|Hypha-CLI]]** – the `hypha` command line tool that fetches sources and generates the knowledge base, driven conversationally by the version-management` skill or run by hand.

## Building Hypha

- **[[Generation Pipelines|Generation-Pipelines]]** – the three pipelines under `tools/` that turn upstream OMG sources into the generated knowledge base (`metamodel-gen`, `knowledge-gen`,`spec-extract`).
- **[[Developers Experience|Developers-Experience]]** – development environment, build & test commands, contribution workflow.
- **[[Build and Release|Build-And-Release]]** – continuous integration and the release pipeline for the `hypha` CLI and hook binaries.
- **[[Sources and Licensing|Sources-And-Licensing]]** – the upstream OMG repositories this project tracks, and how their licenses shape what is committed versus generated locally.

## Code Quality

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=coverage)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)

## Sources

The knowledge base comes from two upstream OMG repositories, one release tag at a time:

- [Systems-Modeling/SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation) – the metamodel XMI.
- [Systems-Modeling/SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release) – the specification PDFs, the textual-notation grammar, and the example models.

See [[Sources and Licensing|Sources-And-Licensing]] for exact tracked commits and how each input's license shapes what is committed to this repository.

## License

This repository's own code and content are licensed under **Apache-2.0** – see [LICENSE](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/LICENSE) and [NOTICE](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/NOTICE).

## Contributions

Contributions are welcome – see [[Developers Experience|Developers-Experience]] and the [Contribution guidelines](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/.github/CONTRIBUTING.md) for this project.
