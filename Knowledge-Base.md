# The Knowledge Base

Everything the [[MCP server|Skills-And-MCP-Server]] answers from is generated per release tag, on your own machine, by the pipelines in [[Generation Pipelines|Generation-Pipelines]]. Nothing per-release is committed to this repository (see [[Sources and Licensing|Sources-And-Licensing]] for why). Do not hand-edit generated files: regenerate them.

## Where it lives

The knowledge lives in the per-user `HYPHA_HOME` folder, which every client shares: by default `hypha` in the per-user application data folder (`%LOCALAPPDATA%` on Windows, `$XDG_DATA_HOME` or `~/.local/share` on Linux, `~/Library/Application Support` on macOS), or wherever `HYPHA_HOME` points (an absolute path). It holds `sources/` (the fetched inputs), `knowledge/` (what is generated from them), `bin/` (the `hypha` the launcher downloaded) and `toolchain/` (`uv`, its Python and the specification extractor).

In a source checkout, the CLI uses the checkout's own `sources/` and `knowledge/` instead; `--repository-root` names a folder explicitly. `hypha serve` never takes the folder an AI client happens to start it in.

## Layout

```
knowledge/
├── versions.json                     the installed releases and the default
├── <tag>/
│   ├── metamodel/
│   │   ├── index.md, index.json
│   │   ├── metamodel.json            the structural graph (schema 2.1.0)
│   │   ├── diagrams/
│   │   └── elements/<Name>.md
│   ├── textual-notation/
│   │   ├── index.md                  the release's keyword reference, linking every example
│   │   ├── grammar-{kerml,sysml,graphical}.md
│   │   ├── keywords.json             (schema 1.1.0)
│   │   └── examples/                 one page per model, with index.json (schema 1.0.0)
│   ├── model-library/
│   │   ├── index.json
│   │   └── packages/<slug>.md
│   ├── spec/{kerml,sysml2}/          only once the OMG PDFs were fetched
│   └── cross-references.json
└── api/
    ├── versions.json                 the installed Systems Modeling API versions and the default
    └── <version>/
        ├── pim/                      the platform-independent model, as the metamodel is generated
        ├── openapi/                  the REST/HTTP PSM, one page per path and schema
        ├── spec/                     the API specification text
        └── cross-references.json
```

The schemas that describe these files are committed in `knowledge/`: `metamodel.schema.json`, `cross-references.schema.json`, `model-library.schema.json`, `keywords.schema.json`, `examples.schema.json` and `api-cross-references.schema.json`.

## Metamodel

`elements/<Name>.md` has one page per metaclass, enumeration or primitive type: front matter, generalizations and specializations, **owned features**, an **inherited features** table giving the full effective feature set, **operations** (signature and `bodyCondition` OCL) and constraints (OCL). `index.md` and `index.json` resolve a name to an element.

`metamodel.json` is the same content as a structural graph. The UML semantics are computed by the generator, with uml4net, and written down: inheritance closures (`allAncestors`, `allDescendants`), inherited members, the owner of a redefined or subsetted feature, opposite ends, and what redefines a member in a metaclass's context. The query API only reads those facts; it never works them out again. A multiplicity upper bound of `-1` means unbounded. Schema 2.1.0 gives every member its `xmiId`, so a diff between two releases recognizes a renamed one; a document generated in an older schema is refused with advice to regenerate.

## Specification text

`spec/{kerml,sysml2}/<clause>.md` holds the verbatim clause text with front matter (`clause`, `title`, `document`, `version`, `pages`, `normative`), plus `index.md` and `index.json`. It is extracted from the OMG specification PDFs, which are copyrighted and never committed, so it exists only once a release's PDFs have been fetched (by default) and its `spec` artifact has run. Without it, every other answer still works, and a citation can still name the governing clause through `cross-references.json`, but not quote it.

## Textual notation

`grammar-{kerml,sysml,graphical}.md` holds every production, grouped by specification clause, with the metaclass it builds, the clause it is defined in and the metamodel features it populates: all three stated by the grammar, never matched on a name. `keywords.json` gives, per grammar, each keyword and operator with the productions that write it and the metaclasses whose syntax includes it. `examples/` holds one page per model the release ships, each code block a byte-exact copy of the upstream model, with front matter naming its upstream path and the metaclasses it declares.

## Model library

`model-library/index.json` resolves a qualified name (`ISQBase::mass`, `ScalarValues::Real`) to its declaration, and `packages/<slug>.md` holds the verbatim declaration source of each standard-library package.

## Cross-references

`cross-references.json` links each metamodel element to its specification clause **identifier**, its grammar production, the metamodel features its syntax populates, and worked examples. Every edge carries its [[grounding tier|Skills-And-MCP-Server#provenance]] and the method that produced it. It never contains clause text: that decides what an answer may quote and what it may only cite.

## The Systems Modeling API

The Systems Modeling API & Services is a second version axis, parallel to the language releases. A version is a tag of `SysML-v2-API-Services` that is also a language release tag, not older than `2025-02`. Its knowledge combines the PIM (from the OMG document server), the OpenAPI document (API-Services), the API specification PDF (SysML-v2-Release) and the KerML model the PIM refers to (Pilot-Implementation). Its `cross-references.json` carries identifiers only, and prefers a link the specification or the OpenAPI document states (`mapping-table`, `type-constant`) over one matched on a name (`same-name`).
