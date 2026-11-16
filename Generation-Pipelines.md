# Generation Pipelines

The pipelines under `tools/` turn the raw OMG sources in `sources/<tag>/` into the [[knowledge base|Knowledge-Base]] under `knowledge/<tag>/`. They run on the user's own machine, inside `hypha`: when a client installs a release, the MCP server fetches its sources and runs every generator. They are driven by [[the `hypha` CLI|Hypha-CLI]] and the server, never by the test runner: no test writes into `knowledge/`, so `dotnet test` and `pytest` leave the working tree clean.

## Generation order {#order}

Each artifact is an `IKnowledgeGenerator` (`Artifact`, `Order`, `GenerateAsync(tag)`), registered as a collection, so a full run is a loop over `Order`. That loop is `IKnowledgeBuilder<TGenerator>`, shared by `hypha generate`, `move-window` and the server's install. The Systems Modeling API has a collection of its own, `IApiKnowledgeGenerator`, run over API versions instead of releases.

| Order | Release artifact | Generator |
| ----- | ---------------- | --------- |
| 10 | `metamodel` | `MetamodelGenerator` (`tools/metamodel-gen`) |
| 20 | `grammar-references` | `GrammarReferenceGenerator` |
| 30 | `textual-notation` | `TextualNotationGenerator` |
| 33 | `keywords` | `KeywordGenerator` |
| 35 | `model-library` | `ModelLibraryGenerator` |
| 37 | `spec` | `SpecGenerator` (needs the OMG PDFs; runs `spec-extract` through `uv`) |
| 40 | `cross-references` | `CrossReferenceGenerator` (last: it reads the index, the grammars, the generated examples and, when present, the specification catalogs) |

| Order | API artifact | Generator |
| ----- | ------------ | --------- |
| 10 | `pim` | `PimGenerator` (`tools/metamodel-gen`, the metamodel generators over the PIM) |
| 20 | `openapi` | `OpenApiGenerator` |
| 30 | `spec` | `ApiSpecGenerator` |
| 40 | `cross-references` | `ApiCrossReferenceGenerator` |

A generator whose inputs are absent returns `Skipped` with a reason, so CI stays green without the copyrighted or optional inputs (the specification PDFs above all). A generator whose inputs are present but would yield *wrong* output throws instead: a missing metamodel index, a clause title reaching the cross-references, a slug collision. Every artifact is byte-stable: collections sort ordinally, output is LF, and nothing carries a timestamp, a machine path or culture-sensitive formatting.

Progress is one record, `KnowledgeProgress`, reported per file or document by the installers and per artifact by the builder; the CLI shows it as a live display, the server sends it as MCP progress notifications.

## `tools/metamodel-gen`

Reads the combined KerML and SysML v2 XMI and writes `knowledge/<tag>/metamodel/`: a page per element, `index.json` and `metamodel.json`. The same generators write the API's PIM under `knowledge/api/<version>/pim/`.

- **Projects**: `Hypha.Knowledge.Metamodel` and `Hypha.Knowledge.Metamodel.Tests` (NUnit). It references `Hypha.Knowledge`, never the reverse, so uml4net and Handlebars stay out of the knowledge library.
- **uml4net computes the UML semantics; the query API only reads them.** Inheritance closures, inherited members, the owner of a redefined or subsetted feature, opposite ends and what redefines a member in a metaclass's context are computed here, with [`uml4net.xmi`](https://www.nuget.org/packages/uml4net.xmi), and written to `metamodel.json`. A question that needs a fact the JSON does not hold is a generator change first.
- **Test fixtures**: `Hypha.Knowledge.Metamodel.Tests/Fixtures/xmi/` holds one real release's XMI (`TestModel.FixtureTag`), committed as a test fixture under `tools/`, so the tests have something real to work on without a network fetch.
- **Golden files**: `Expected/` is the one "matches a known-good baseline" check, generated from that fixture and re-blessed by hand after an intended format change, through the `[Explicit]` `Bless_expected_files` tests.
- "Interesting" metaclasses are discovered through `ModelInspector`, never hardcoded.

## `tools/knowledge-gen`

The knowledge library, `Hypha.Knowledge`: the layout and manifests, the contracts every generated artifact is written in (each with a source-generated `JsonSerializerContext` the generator and its readers share), looking names up and querying, and release discovery, fetching, generation and install, use and remove.

| Folder | Covers |
| ------ | ------ |
| `Layout/` | `KnowledgeLayout`, `HyphaHome`: where `sources/` and `knowledge/` are, and which folder is `HYPHA_HOME` |
| `Releases/` | Discovery, fetching, installing, removing and selecting releases, the release-operation lock, GitHub's rate limit |
| `Api/` | The same for Systems Modeling API versions, and the API generators |
| `Generation/` | `IKnowledgeGenerator`, `IKnowledgeBuilder<TGenerator>` and the release generators |
| `Grammar/`, `Keywords/`, `TextualNotation/` | The release's BNF, its keywords and its examples |
| `ModelLibrary/` | The standard library's `.sysml` and `.kerml` declarations |
| `CrossReferences/` | The edges between elements, clauses, productions and examples, with their provenance |
| `Query/`, `Lookup/` | `IKnowledgeQuery` and `IKnowledgeLookup`, which the CLI and the MCP server answer through |
| `Metamodel/`, `Specification/` | The contracts of `metamodel.json`, `index.json` and the specification indexes, which the generators write and the queries read |
| `Migration/` | The one-time copy of what earlier clients installed into `HYPHA_HOME` |
| `Progress/` | `KnowledgeProgress`, the one progress record |
| `Toolchain/` | `uv`, and the copy of `spec-extract` embedded in the library |
| `Hosting/` | Running and probing processes (`uv`, a release lock's holder) |

`Hypha.Knowledge.Tests` covers it with NUnit, including `[Explicit]` `TestCategory=Live` fixtures that really talk to GitHub, opt-in only.

## `tools/spec-extract` {#tools-spec-extract}

The one Python component (Python 3.12 or later), scoped to turning the OMG specification PDFs into markdown clauses. It reads `sources/<tag>/specs/*.pdf` and writes `knowledge/<tag>/spec/{kerml,sysml2}/`, both git-ignored, since the OMG license forbids redistributing the PDFs or their extracted text (see [[Sources and Licensing|Sources-And-Licensing]]).

`hypha generate spec` runs it: `SpecGenerator` fetches and caches [`uv`](https://docs.astral.sh/uv/), which resolves or fetches a matching Python and the project's dependencies itself, and runs `python -m spec_extract` through it. A source checkout runs its own `tools/spec-extract`; anywhere else, `hypha` unpacks the copy embedded in `Hypha.Knowledge` into `HYPHA_HOME`'s `toolchain/spec-extract/`. So nothing has to be installed by hand.

Each layer is a pure function, unit-tested on synthetic data, with one skip-if-absent test on the real PDF:

| Layer | Responsibility |
| ----- | -------------- |
| `pdf_reader` | `pdfplumber`'s positioned characters |
| `layout` | Reading-ordered lines from positioned characters: multi-column ordering, running header, footer and page-number stripping |
| `clauses` | Headings found by a successor-numbering rule (skipping table-of-contents entries and stray numbers), with body text and page ranges |
| `normative` | Normative prose apart from informative NOTE and EXAMPLE blocks, losslessly |
| `markdown` | One clause as deterministic markdown, front matter and body |
| `pipeline` | `extract_document(pdf, DocMeta)` to clauses, `write_clauses(clauses, out_dir)` to files |

`pdfplumber` (MIT) was chosen over PyMuPDF (AGPL-3.0 or commercial) for a clean Apache-2.0 fit, and because it exposes the positioned characters the clause detection needs.

```sh
cd tools/spec-extract
uv sync --extra dev            # the versions CI and hypha generate use
uv run --extra dev ruff check .
uv run --extra dev pytest
```

Freezing the environment into a distributable binary was considered and rejected: about 104 MB of native wheels, at exactly the weight PyInstaller and Nuitka are least reliable. Fetching the interpreter through `uv` instead sidesteps that weight.
