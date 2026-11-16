# Skills and the MCP Server

Hypha answers through an **MCP server**, `hypha serve` (project `tools/hypha-mcp`, hosted by the [[`hypha` CLI|Hypha-CLI]]). Every client gets the same server: the plugin starts it through its launcher, the VS Code extension from the `hypha` it bundles. On top of it, the plugin carries **skills** for the clients that read them. A client without skills still works: the server's own instructions say which tool answers what and how far each answer can be trusted.

## The server's tools

The read tools answer from the [[knowledge base|Knowledge-Base]] of a release, the default unless a `tag` names another. A tool that answers several kinds of question takes a `question` argument whose values are the `hypha query` verbs, so the CLI and the server answer the same questions the same way.

| Tool | Answers |
| ---- | ------- |
| `hypha_release_status` | Which releases and API versions are installed, which ones are the defaults, and which an earlier client installed in a format too old to copy over |
| `hypha_metaclass` | A metaclass: `element`, `ancestors`, `subclasses`, `specializes`, `neighbours`, `constraints`, `operations`, `literals`, `features`, `effective-features` |
| `hypha_feature` | A feature: `redefinitions`, `subsettings`, `opposite`, `feature-constraints`, `contributors` |
| `hypha_typed_by` | Features by their type: `classes-with-feature-typed`, `features-accepting`, `containers` |
| `hypha_package` | What a metamodel package holds |
| `hypha_syntax` | The textual notation: `cross-reference`, `feature-assignments`, `built-by`, `keyword` |
| `hypha_spec` | The specification text: `clause`, `elements-in-clause` |
| `hypha_search` | Metaclasses, model-library declarations and specification clauses by name |
| `hypha_search_spec` | The specification text, for a word or phrase |
| `hypha_lookup` | The page of a metamodel element, a model-library declaration or a worked example |
| `hypha_resolve` | The page a `hypha://` address names |
| `hypha_diff` | What changed in the metamodel between two releases |
| `hypha_api` | The Systems Modeling API: `pim-class`, `type`, `operation`, `schema`, `clause` |
| `hypha_check_releases` | What upstream offers that is not installed: releases and, unless told otherwise, API versions |
| `hypha_install_release` | Installs a release, or with `axis: "api"` an API version: fetches its sources and generates its knowledge, reporting progress |
| `hypha_use_release` | Switches the default release or API version |
| `hypha_remove_release` | Removes an installed release or API version; refuses the default, and the last release unless forced |

The three release-changing tools run under a lock that every hypha on the machine shares, so two clients never change releases at once; under `hypha serve` a call waits for another's change to finish, up to ten minutes.

## Resources and prompts

- **Resources**: every generated page has an address, `hypha://{tag}/{kind}/{name}`, which a client can read as a resource (and `hypha_resolve` reads as a tool).
- **Prompts**: guided flows that name the tools to use: `overview` (what Hypha can answer, with examples), `explain_metaclass`, `cite_specification`, `validate_notation` and `api_lookup`.

## Skills

The plugin's skills (`skills/`) are how a client that reads skills (Claude Code, the Agent Plugins clients, Gemini CLI) picks the right tools; each answers through the server.

| Skill | Triggers on |
| ----- | ----------- |
| `metamodel-lookup` | How a SysML v2 or KerML metaclass (`PartUsage`, `Feature`) is defined, or how elements relate |
| `model-library-lookup` | A qualified standard-library name (`ISQBase::mass`, `ScalarValues::Real`, `Parts::Part`) |
| `api-lookup` | The Systems Modeling API: its PIM classes, operations and schemas |
| `spec-citation` | The exact normative wording of the SysML v2 or KerML specification |
| `sysml-validation` | SysML v2 or KerML textual notation to check, against the grammar and the metamodel |
| `version-management` | What releases are available or installed, and installing, switching or removing one |

The plugin also carries one command, `/overview`, for Claude Code.

## Provenance

Every fact an answer carries has one of three **grounding tiers**, so a reader can tell what was read verbatim from what was worked out:

| Tier | Meaning |
| ---- | ------- |
| `NORMATIVE` | Verbatim, clause-anchored specification text: quote it, with its clause number |
| `MODEL` | Read from the metamodel XMI, the model library or the API documents |
| `DERIVED` | Computed by the generation or the query: inheritance closures, rankings, cross-references matched on a name |

Every answer names the release it came from. The tier definitions also travel with the data, in the `provenanceTiers` block of `cross-references.json`.
