# Hypha CLI (`tools/hypha-cli`)

**`hypha`** is the command-line tool that fetches the upstream OMG sources, generates the [[knowledge base|Knowledge-Base]], answers from it, and runs the [[MCP server|Skills-And-MCP-Server]] (`hypha serve`) that every AI client uses. The plugin's launcher and the VS Code extension run it for you; it is also a normal command you can run yourself, from scripts or CI. The full reference, with every option, is [tools/hypha-cli/README.md](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/tools/hypha-cli/README.md).

## Installation

- **dotnet tool** (needs the .NET 10 SDK):

  ```
  dotnet tool install --global Hypha.Tools
  ```

- **Self-contained executable**: download the archive for your platform (`win-x64`, `linux-x64`, `linux-arm64`, `osx-x64`, `osx-arm64`; about 90 MB unpacked, the runtime included) from the `tools-v` [releases](https://github.com/mycelium-cmbse/mycelium-hypha/releases). Each archive's SHA-256 is in the release notes.
- **In a source checkout**, without installing anything:

  ```
  dotnet run --project tools/hypha-cli/Hypha.Tools -- <verb>
  ```

Outside a source checkout, and without `--repository-root`, the knowledge goes into `HYPHA_HOME`, the folder every client shares (see [[The Knowledge Base|Knowledge-Base#where-it-lives]]).

## Verbs

Every verb takes `--repository-root`, `--token`, `--toolchain-cache-root`, `--log-level` and `--no-logo`.

| Verb | Does |
| ---- | ---- |
| `hypha discover [--limit N]` | Lists the releases both upstream repositories offer, the newest 10 unless `--limit` says otherwise (`0` lists them all) |
| `hypha fetch --tag <tag> [--no-specs] [--force] [--no-default]` | Downloads a release's XMI, textual sources and (by default) specification PDFs into `sources/<tag>/`, records it, and makes it the default unless `--no-default` |
| `hypha generate [artifact] [--tag <tag>] [--output <dir>]` | Generates the knowledge: every artifact for every installed release, or one artifact, one or more tags (`--tag` repeats), into another folder |
| `hypha list [--json]` | The installed releases, the default, what has been generated, and the releases an earlier client installed in a format too old to copy over |
| `hypha lookup --kind <metamodel\|model-library\|examples> --name <name> [--json]` | Prints one generated page |
| `hypha query <question> ... [--json]` | Answers a structural question, the same ones the MCP server's tools answer (`ancestors`, `features`, `subclasses`, `opposite`, `keyword`, `search-specification`, `diff`, `api operation`, ...) |
| `hypha use --tag <release>` | Switches the default among installed releases |
| `hypha remove --tag <release> [--force]` | Removes one release's `sources/` and `knowledge/`; refuses the default, and the last remaining release without `--force` |
| `hypha check [--json]` | Compares what is installed with what upstream offers; read-only |
| `hypha serve` | Runs the MCP server over standard input and output, for an AI client to start |
| `hypha migrate [--from <folder>]` | Copies the releases the Claude plugin and the VS Code extension installed in their own folders into `HYPHA_HOME`; the first verb against an empty `HYPHA_HOME` does it once on its own |
| `hypha api discover\|fetch\|generate\|list\|use\|remove` | The same verbs for the Systems Modeling API versions |
| `hypha move-window --tag <release> [--keep N]` | **Maintainer only, in a source checkout**: fetch, regenerate, re-extract the specification text, re-bless the `Hypha.Knowledge.Metamodel.Tests` `Expected/` fixtures, prune the releases outside `--keep` (default 2), then a final self-consistency check |

The artifacts `generate` knows are the registered generators', never hardcoded, so adding a generator adds its artifact (see [[Generation Pipelines|Generation-Pipelines#order]]). `spec` needs the OMG PDFs and, the first time, fetches `uv`, which provides the Python the extraction needs.

### Examples

```sh
hypha discover
hypha fetch --tag 2026-05
hypha generate --tag 2026-05
hypha query ancestors --class PartUsage --json
hypha lookup --kind metamodel --name PartUsage
hypha api fetch --tag 2026-04 && hypha api generate --tag 2026-04
hypha check --json
```

## Exit codes

| Code | Meaning |
| ---- | ------- |
| 0 | Success |
| 1 | Nothing to do, a generator refused, or a failure: an upstream that cannot be reached, a knowledge file that cannot be read, a question `lookup` or `query` cannot answer |
| 2 | A usage error: an artifact no generator produces, a tag that is not a release or is not installed, a release `remove` refuses |
| 130 | Cancelled |

## Rate limits

Without a token, GitHub allows 60 API requests an hour; with one, 5,000. The file downloads themselves come from `raw.githubusercontent.com` and do not count. A check costs about three requests, an install of the newest release about five. `hypha serve` keeps the tags it read for ten minutes and each tag's commit for as long as it runs, and with 20 or fewer anonymous requests left its check and install answers carry a `notice`. Set `--token`, `GITHUB_TOKEN` or `GH_TOKEN` (a token needs no scopes) to raise the limit.

## Building and testing

```sh
dotnet build mycelium-hypha.sln
dotnet test tools/hypha-cli/Hypha.Tools.Tests/Hypha.Tools.Tests.csproj
dotnet publish tools/hypha-cli/Hypha.Tools -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o publish/win-x64
```

`KnowledgeRegenerationTests` fetches a release into a scratch folder, regenerates it twice into two more, and compares the two runs byte for byte: proof the generators are deterministic, without touching a tracked file. It is `[Explicit]` and `TestCategory=Live`, since it reaches GitHub. The self-contained build is not ReadyToRun: measured, it answered the first query 230 ms sooner but made the executable half again as big (see `RELEASING.md`).
