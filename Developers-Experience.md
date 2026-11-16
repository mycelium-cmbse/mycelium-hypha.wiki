# Developers Experience

Contributions are welcome. Read the [contribution guidelines](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/.github/CONTRIBUTING.md), branch off `development`, keep the branch rebased, and open a pull request back into `development`. Never work directly on `development` or `main`. Commit subjects follow `[Verb] <summary>; fixes #<n>` (or `refs #<n>`).

## Solution layout

`mycelium-hypha.sln` is a classic solution (`net10.0`, NUnit) with five solution folders under `tools`, one per folder on disk, and ten projects:

```
tools/
├── metamodel-gen/   Hypha.Knowledge.Metamodel, Hypha.Knowledge.Metamodel.Tests
├── knowledge-gen/   Hypha.Knowledge, Hypha.Knowledge.Tests
├── hypha-mcp/       Hypha.Mcp, Hypha.Mcp.Tests                  the MCP server
├── hypha-cli/       Hypha.Tools, Hypha.Tools.Tests              the hypha command
└── hypha-launcher/  Hypha.Launcher, Hypha.Launcher.Tests        hypha-launch, NativeAOT
```

The dependencies run one way: `Hypha.Knowledge.Metamodel` and `Hypha.Mcp` reference `Hypha.Knowledge`, `Hypha.Tools` references all three, and `Hypha.Launcher` references nothing in the repository. `tools/spec-extract/` is a separate Python project, and `extensions/vscode/` a TypeScript one, neither part of the .NET solution.

## Build and test

**.NET**, from the repository root:

```sh
dotnet build mycelium-hypha.sln
dotnet test mycelium-hypha.sln
dotnet test mycelium-hypha.sln --filter "FullyQualifiedName~MetamodelClosureTests"   # one fixture or test
dotnet test mycelium-hypha.sln --filter "TestCategory=Live"   # [Explicit]: really fetches from GitHub
```

Nothing reaches the network in a normal run. `TestCategory=Live` is `[Explicit]`, so it never runs in CI; set `GITHUB_TOKEN` before running it yourself.

**Python**, from `tools/spec-extract/`: `uv sync --extra dev`, then `uv run --extra dev ruff check .` and `uv run --extra dev pytest` (see [[Generation Pipelines|Generation-Pipelines#tools-spec-extract]]).

**The VS Code extension**, from `extensions/vscode/`: `npm test` for the unit tests, `npm run test:host` to install the packaged VSIX in a real VS Code and check the server starts; see its [development guide](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/extensions/vscode/DEVELOPMENT.md).

**Running the built `hypha` by hand**: pass `--repository-root`, or set `HYPHA_HOME` to a scratch folder, so it never writes into your own per-user `hypha` folder.

## The CLI generates, the tests verify

Generation is driven by [[the `hypha` CLI|Hypha-CLI]] and the MCP server, never by the test runner. No test writes into `knowledge/`: running `dotnet test` leaves the working tree clean, and a test that dirties it is a bug. CI checks `git diff --exit-code` after the tests.

`KnowledgeRegenerationTests` proves the generators are deterministic without a committed baseline: it fetches a release and regenerates it twice into independent scratch folders, then compares the two runs **byte for byte**. The one "matches a known-good baseline" check left is `Hypha.Knowledge.Metamodel.Tests`' `Expected/` golden files, held against the committed XMI fixture and re-blessed by hand through its `[Explicit]` `Bless_expected_files` tests after an intended format change.

## Determinism

Anything generated must be byte-stable: collections sort with `StringComparer.Ordinal`, output is LF (`.gitattributes` pins `knowledge/** eol=lf`), and nothing includes timestamps, machine paths or culture-sensitive formatting. JSON uses `System.Text.Json` with fixed options, through a source-generated `JsonSerializerContext` per artifact.

## Conventions

- **Git workflow**: branch `GH<issue-number>` off `development`; PR back into `development`.
- **C#**: block-scoped namespaces with `using`s *inside* the namespace, one public type per file, full XML documentation on production code, NUnit, the classic `mycelium-hypha.sln`. Every source file opens with the Apache-2.0 `<copyright>` header (Starion Group S.A.).
- **Dependencies and DI**: prefer a maintained NuGet package over hand-rolling infrastructure. Services are registered through `Microsoft.Extensions.DependencyInjection` and resolved rather than constructed. Anything a caller can vary belongs on `HyphaKnowledgeOptions`; anything worth watching goes through `ILogger`, not `Console`.
- **Concurrent writers**: manifests and generated files are written through `ReaderSafeFile` (a temporary file renamed over the target), and an operation that changes releases takes the release-operation lock.
- **Python**: ruff-clean, standard-library-friendly; each file carries the `# Copyright … / # SPDX-License-Identifier: Apache-2.0` header.
- **Prose and documentation** use no en or em dash as punctuation: rewrite the sentence with a comma, a colon, parentheses, a semicolon or a full stop. Hyphens in compound words are fine.

## Continuous integration

**`build-test-sonar.yml`** runs on every pull-request commit and every push to `development` or `main`: the .NET build and tests with coverage, the clean-tree check, `ruff` and `pytest` for `spec-extract`, all in a SonarQube analysis (project `mycelium-cmbse_mycelium-hypha`), and the VS Code extension's tests and host test on Linux, Windows, Windows on Arm and macOS (Apple silicon and Intel).

See [[Build and Release|Build-And-Release]] for the workflows that run by hand.
