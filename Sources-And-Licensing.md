# Sources and Licensing

## Upstream sources

The [[knowledge base|Knowledge-Base]] is built from three upstream repositories, one release tag at a time, and one OMG document. A language release tag must resolve in both SysML-v2-Release and SysML-v2-Pilot-Implementation: the releases Hypha can offer are their intersection. A model's internal XMI URI (such as `…/SysML/20250201`) is not used as an identifier, since the same model can appear under several tags.

| Input | Upstream | Path | License |
| ----- | -------- | ---- | ------- |
| SysML v2 metamodel | [SysML-v2-Pilot-Implementation](https://github.com/Systems-Modeling/SysML-v2-Pilot-Implementation) | `org.omg.sysml/model/SysML_only_xmi.uml` | EPL-2.0, git-ignored |
| KerML metamodel | SysML-v2-Pilot-Implementation | `org.omg.sysml/model/KerML_only_xmi.uml` | EPL-2.0, git-ignored |
| Primitive types | (shared) | `sources/PrimitiveTypes.xmi` | OMG UML, **committed** |
| Specification PDFs | [SysML-v2-Release](https://github.com/Systems-Modeling/SysML-v2-Release) | `doc/*.pdf` | OMG, git-ignored, never redistributed |
| Textual grammar | SysML-v2-Release | `bnf/*.kebnf`, `*.kgbnf` | EPL-2.0, git-ignored |
| Textual examples | SysML-v2-Release | `kerml/`, `sysml/` | EPL-2.0, git-ignored |
| Standard model libraries | SysML-v2-Release | `sysml.library/**/*.sysml`, `*.kerml` | EPL-2.0, git-ignored |
| Systems Modeling API OpenAPI document | [SysML-v2-API-Services](https://github.com/Systems-Modeling/SysML-v2-API-Services) | at a tag that is also a release tag | git-ignored |
| Systems Modeling API PIM | the OMG document server | `ptc/25-02-29` | OMG, git-ignored |

Exact upstream sources, commits and licenses are recorded in `sources/README.md` and `NOTICE`.

## Committed vs. git-ignored

Nothing per-release is committed, for anything. Every release's inputs and generated knowledge live on the user's own machine, in `HYPHA_HOME` (or a source checkout's own `sources/` and `knowledge/`).

- **Git-ignored, per release**: `sources/<tag>/` and `knowledge/<tag>/`, `knowledge/api/<version>/`, and the manifests `knowledge/versions.json` and `knowledge/api/versions.json`. `.gitignore`'s `/sources/*/` and `/knowledge/*/` patterns are root-anchored, so they do not match the XMI test fixture under `tools/metamodel-gen/Hypha.Knowledge.Metamodel.Tests/Fixtures/`.
- **Committed, not per release**:
  - `knowledge/README.md` and the hand-written schemas in `knowledge/` (they describe a shape, not one release's content);
  - `sources/PrimitiveTypes.xmi`, the OMG UML primitives, shared and tag-independent;
  - the plugin's `bin/`: the NativeAOT launcher `hypha-launch.exe` and `<rid>/hypha-launch` per platform, its POSIX dispatch script `hypha-launch`, and `hypha-launch.json`, the `hypha` version it starts. These are the only compiled binaries the repository commits; `.gitignore` excludes `bin/` at every other depth.
- **Committed as a test fixture, not a distributed one**: `tools/metamodel-gen/Hypha.Knowledge.Metamodel.Tests/Fixtures/xmi/` holds one real release's XMI, so the tests have something real to work on without a network fetch.
- **Git-ignored and never committed, for any release**: `sources/<tag>/specs/*.pdf` and the generated `knowledge/<tag>/spec/`. They are full, verbatim OMG specification text, which the OMG license does not allow redistributing; `hypha` downloads the PDFs (by default) and extracts the text on the user's own machine.

## Licenses

- **This repository's own code and content**: Apache License 2.0; see [LICENSE](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/LICENSE).
- **The generated knowledge** (metamodel, textual notation) is a derivative "special purpose specification … based upon" the OMG specifications, used for informational purposes as the OMG specification license permits. The upstream OMG attributions and license text still apply, and are reproduced in [NOTICE](https://github.com/mycelium-cmbse/mycelium-hypha/blob/development/NOTICE).
- **The OMG specification PDFs are copyrighted and never committed or redistributed.** They can also be obtained directly from OMG: [KerML 1.0](https://www.omg.org/spec/KerML/1.0) (`formal/26-03-01`), [SysML 2.0](https://www.omg.org/spec/SysML/2.0) (`formal/26-03-02`), [Systems Modeling API & Services 1.0](https://www.omg.org/spec/SystemsModelingAPI/1.0) (`formal/26-03-04`).
- **The metamodel XMI and textual-notation sources** come from the SysML v2 submission team's repositories under the **Eclipse Public License 2.0**. `NOTICE` reproduces the full OMG specification license text and credits the contributing organizations (88solutions, Airbus, Boeing, Dassault Systèmes, IBM, Lockheed Martin, PTC, Siemens, The MathWorks, and others).
- **The self-contained `hypha` builds** bundle the .NET runtime and every transitive dependency; each release carries a generated `THIRD-PARTY-NOTICES.txt`.

## Provenance

Every fact an answer carries has one of three tiers (`NORMATIVE`, `MODEL`, `DERIVED`), so a reader can tell what was read verbatim from what was worked out. See [[Skills and the MCP Server|Skills-And-MCP-Server#provenance]].
