# Build and Release

Three things are released from this repository, each on a version line of its own (see [[Tools, Plugin and Extension|Tools-Plugin-And-Extension]]). The step-by-step procedure is [RELEASING.md](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/RELEASING.md); this page gives the shape of it.

| What | Tag | Released by |
| ---- | --- | ----------- |
| The tools (`hypha`, `Hypha.Tools`) | `tools-vX.Y.Z` | the **Release** workflow (`release.yml`) |
| The plugin | `vX.Y.Z` | a tag on the merged version bump, and its GitHub release |
| The VS Code extension | none | the **Publish VS Code extension** workflow (`publish-vscode.yml`) |

Every release workflow is started by hand; nothing is released on a push.

## The order of a release

The plugin and the extension depend on the tools: the plugin's launcher downloads the tools version `bin/hypha-launch.json` names, and the extension bundles one built from its `tools-v` tag. So:

1. **The tools**: run the Release workflow, review the draft release and publish it, keeping the `| asset | SHA256 |` table in its notes (the launcher checks every download against it). Then run **First start** with that version.
2. **The plugin**: set `version` and `hyphaVersion` in `manifest.source.json`, write every manifest from it (`dotnet test mycelium-hypha.sln --filter "FullyQualifiedName~PackageManifestTests.Bless_the_manifests"`), move the CHANGELOG's `[Unreleased]` under the new version, and merge that. Tag the merge commit `vX.Y.Z` and push the tag, then write and publish the GitHub release.
3. **The VS Code extension**: bump its version and CHANGELOG, merge, then run Publish VS Code extension with the tools version.

Before a tools release that clients download for the first time, a pre-release (`X.Y.Z-beta.N`) is published and verified in the clients first, from a plugin checkout whose `hyphaVersion` names it.

## The workflows

### `release.yml`: the tools

Started with a SemVer `version`; a `-` suffix makes it a pre-release.

1. Builds and runs the full test suite.
2. Packs `Hypha.Tools` as a `dotnet tool` and pushes it to nuget.org (skipped with a notice when `NUGET_API_KEY` is not configured). A pre-release goes to nuget.org too, marked as one; a version there can be unlisted but never deleted.
3. Publishes a self-contained, single-file `hypha` for `win-x64`, `linux-x64`, `linux-arm64`, `osx-x64` and `osx-arm64`, without ReadyToRun (measured: 230 ms faster to a first answer, for an executable half again as big).
4. **Smoke-tests** the `linux-x64` build: it fetches release 2026-05 and generates its knowledge, since a single-file bundle can fail in ways the in-process tests cannot see.
5. Generates `THIRD-PARTY-NOTICES.txt` for the bundled dependency closure, zips each platform with an SPDX SBOM, and lists each archive's SHA-256 in the release notes.
6. Tags `tools-vX.Y.Z` and opens a **draft** release with the archives and the package. A person publishes it.

### `first-start.yml`: the tools, as a client starts them

Started with a tools version after it is published. On `win-x64`, `linux-x64`, `linux-arm64`, `osx-arm64` and `osx-x64` it starts the committed launcher through the extensionless `bin/hypha-launch` with nothing cached, as a client does, and checks: an immediate answer while `hypha` downloads, the checksum and the handover, the real tools, `hypha_release_status`, an install and a query, and the exit.

### `launcher-binaries.yml`: the launcher

Started by hand after any change to `Hypha.Launcher`. Builds `hypha-launch` with NativeAOT on each platform's own runner and commits the binaries into `bin/` (`hypha-launch.exe`, and `<rid>/hypha-launch` for `linux-x64`, `linux-arm64`, `osx-x64` and `osx-arm64`). NativeAOT keeps it at a few MB, where a self-contained build would be about 90 MB. The plugin's `.mcpb` bundle carries the committed binaries, so run it before tagging a plugin release whose launcher changed.

### `desktop-bundle.yml`: the Claude Desktop bundle

Runs on a pushed plugin tag `vX.Y.Z`: packs `hypha-X.Y.Z.mcpb` from the tagged tree (`packaging/mcpb/manifest.json`, the launchers in `bin/` and an icon), refusing a tag whose version the manifest does not carry. Publishing the GitHub release runs it again, which attaches the bundle; it never creates a release itself.

### `publish-vscode.yml`: the VS Code extension

Started with the tools version the bundled `hypha` is built from, the targets (`win32-x64 linux-x64 linux-arm64` by default), whether it is a pre-release, and where to publish: the Visual Studio Marketplace and Open VSX, both through trusted publishing. It refuses when `tools/` or `sources/PrimitiveTypes.xmi` differs from that tools tag, since the bundled `hypha` would not be that release. It runs in the `vscode-marketplace` environment, which needs a reviewer's approval.

## Code quality

`build-test-sonar.yml` runs on every pull-request commit and every push to `development` or `main`; see [[Developers Experience|Developers-Experience#continuous-integration]].

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=coverage)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=mycelium-cmbse_mycelium-hypha&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=mycelium-cmbse_mycelium-hypha)
