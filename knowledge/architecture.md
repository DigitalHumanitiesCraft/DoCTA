---
title: Architecture
project:
  name: DoCTA
  repository: https://github.com/DigitalHumanitiesCraft/DoCTA
method:
  name: Promptotyping
  url: https://dhcraft.org/Promptotyping/
status: complete
language: en
version: "1.0"
created: 2026-02-18
updated: 2026-11-10
authors: [Christopher Pollin]
generated-with: Claude Code (Claude Fable 5)
template:
  name: Vorlage Architecture
  version: 0.4
  url: https://dhcraft.org/Promptotyping/promptotyping-document/architecture
  alias: https://dhcraft.org/Promptotyping/#promptotyping-document-architecture
related: [INDEX, specification, design, data]
---

# Architecture

## Constraint

The site is static and served by GitHub Pages from `docs/` on `main`. It uses vanilla JavaScript with ES6 modules, no build process and no package manager at runtime. External dependencies are vendored in `docs/lib/`.

### Local editing service

`pipeline/local_editor.py` serves the same `docs/` tree on loopback and exposes a same-origin API. `viewer-local.js` discovers this service through its response header and session capability. GitHub Pages and ordinary static preview servers retain the export workflow. Local transcription requests bypass IndexedDB and read the effective register text. Each page with a review run carries `changedLines`, the count of lines whose effective text differs from the export or machine reading, computed in `build_register.effective_transcription_from_pages`. The static projection under `docs/data/pipeline/transcriptions/` is written through the same function, so the status pill states the same line count in local and static mode without the base lines being served. Drafts carry the loaded revision, and a save against a changed revision fails visibly.

The working guide uses the same service detection. Its direct local exercise link appears only after the write service is identified, preserving the current origin and port. Static readers are directed to start the application and reopen Guide there. The operator selected cloning through GitHub Desktop as the sole onboarding route. The compact guide explains account creation, cloning and an installed-Python workflow in the VS Code terminal. A venv isolates the editor dependencies, installed with pip from requirements.txt, the runtime-only export of uv.lock. Cloning downloads this dependency list; the one-time pip command installs the listed packages. The file belongs to DoCTA rather than the Python installer. Regenerate the export when the lock changes. uv remains available to maintainers and is not part of editorial onboarding. Detailed Git operations and recovery remain in the README. Live Server cannot substitute for the editor's write API. The working steps distinguish register-entry creation from occurrence saving, without requiring a transcription change. The GitHub Desktop instructions distinguish local saves, commits, remote transfer and public visibility. Editorial work stays on `main`, as explicitly selected by the operator. Pushing exposes research data and history in the public repository, while changes under `docs/` also update Pages. Transfer scope requires agreement before uploading. Updates use Fetch and Pull on `main` after saving, committing and backing up local work.

For assisted recovery of unpushed work into a fresh clone with an unchanged data contract and unchanged source texts, preserve the previous stopped project and copy the contents of `pipeline/pages`, `pipeline/reviews`, `pipeline/registry` and `pipeline/annotations` into the corresponding folders of the new project, where present. Locally edited files take precedence over same-named distributed files. Keep additional new files. Startup does not replay review events, so `pages` and `reviews` must both travel. Program files and `.venv` come from the new installation. Browser drafts are outside this folder backup and must be saved first. Verify a known correction and register occurrence before continuing in the new copy. Changed source texts or incompatible future data contracts require their own migration instructions.

The browser keeps pending corrections until an explicit save succeeds. The backend records the review under `pipeline/reviews/` and updates `pipeline/pages/`. The event stores the server UTC timestamp in `exported`, its `reviewId`, the document and page identities, the reviewer and each line's `original` and `corrected` text. Schema version 2 transfers `exported` into the human run as its timezone-aware `timestamp`. The effective reading selects the newest review run by UTC instant. Existing local runs without that field retain their immutable IDs, whose final twelve-digit `HHMMSSffffff` suffix supplies the save time independently of reviewer initials. The page register keeps earlier runs, and a later review uses the newest effective text as its base. Original Transkribus files and recognition runs remain unchanged. `viewer-review.js` records text corrections without time tracking or page approval controls. Existing review statuses and historical effort fields remain readable for compatibility. A new correction sends a null decision; the ingest layer retains its legacy `gesichtet` state with reason `text-corrected`, while the interface labels the factual change as `Corrected locally`. Earlier curation sidecars under `pipeline/annotations/` remain keyed by extraction identity and source-line digest. The current viewer does not load their editing interface.

The explicit local build takes an edition date and a document selection to check. It rebuilds the complete connected TEI set, including the shared entity register, because document references and the common date must remain consistent. It applies annotation decisions to TEI and graph, rejects stale source digests, validates generated TEI and updates the static text projections. It writes `docs/data/pipeline/transcriptions/<docId>.json` through `build_register.site_transcription` with the title from `pipeline/documents.json`, the same path `build_register.py --project` takes, so the two projections cannot drift apart. Failed file replacement restores the preceding output set. Saved work, generated files, a local commit and publication remain separate operations. The loopback server neither commits nor pushes.

Every API failure is answered as JSON with an `error` field. Invalid input gives 400, an untrusted host or a failed write token 403, an unknown path or document 404, a stale revision or conflicting write 409, and a body outside the size limit 413. Stored state the server cannot read gives 500 with a message naming the problem. Any other unexpected failure gives 500 with the generic message `internal error`, while the traceback goes to the server log only. A save writes its review event first and then the register. If the register write fails, the event is removed again, because startup replays no events and an orphaned event would record a save that never took effect. `--root` selects an isolated repository copy for end-to-end tests. Before the server starts, the source readers are bound to that same root, so viewing, anchor checks and TEI generation cannot silently use the original checkout's text or metadata.

Register rebuilding and editorial saves share the process and file lock in `io_paths.py`; `apply_review.review_lock` remains a compatibility import. Rebuilding holds the lock while carrying existing corrections and replacing the register. New correction runs retain a digest of their event, so an identical replay preserves newer verification and changed content under an existing identity is refused. Historical correction runs without a digest are checked against their predecessors and remain unchanged.

Legacy status-only imports cannot override a later correction or verification. Same-day chronology uses recorded event times, including the timestamp retained in schema version 2 verification. An ambiguous same-day approval is refused instead of silently accepting changed text.

The browser persists a changed, still-focused correction before its unload warning, while Escape cancels only the active input. TEI cache invalidation advances a separate generation so a response begun before an edition rebuild cannot restore old XML or an old failure state.

The TEI header reports incomplete source coverage independently of correction status. A saved correction cannot remove the notice that pages are absent from the export. Review entries with reason `text-corrected` describe text correction, without asserting that every line on the page was reviewed. The legacy `partly-reviewed` stream value remains compatible with existing consumers and is qualified by the declaration and revision log. The generator preserves the effective register reading; it does not certify diplomatic fidelity or resolve abbreviations. A synthetic line correction on the silver inventory's edition page is replayed in the TEI regression suite to verify these boundaries.

The retained machine-proposal pipeline continues to apply accepted normalizations to the generated TEI register and graph. Rejected occurrences are excluded, and undecided proposals retain machine provenance. Authority URIs enter the graph. The closed inventory TEI schema does not permit them on register entries, so no external authority pointer is claimed in that TEI representation. Introducing one requires a deliberate encoding change. The current working viewer does not display these machine proposals. It exposes only the separate editor-owned register described below.

Hersch's direct file writing provided a comparison for canonical data and their site mirrors. Its sequential writes do not supply the conflict check required here. The [SZD HTR pipeline save handler](https://github.com/chpollin/szd-htr-ocr-pipeline/blob/1caf45127071ea8adf849922cb169c519a88e77b/pipeline/serve.py) preserves the first machine text in `transcription_llm` and appends previous readings with reviewer provenance to `edit_history`. Its [browser save flow](https://github.com/chpollin/szd-htr-ocr-pipeline/blob/1caf45127071ea8adf849922cb169c519a88e77b/docs/app.js) does not await the write response. The server writes the result JSON directly after replacing one backup, without a revision precondition or shared lock, and an edit defaults to approved. Site projections require a separate rebuild. This comparison was inspected on 2026-09-21 and informs provenance design, but supplies no verified persistence implementation to reuse unchanged.

DoCTA retains immutable recognition runs and explicit review records. It checks the loaded revision and original readings, serializes writes, replaces files atomically and reopens review after a correction. The validated edition build keeps the connected projections consistent. These checks address the observed failure cases without claiming a crash-safe transaction across every output file.

### Removed research-tag backend

The separate tagging interface was retired on 2026-09-21. Its backend, `local_tags.py` with the `/api/tags` endpoints and the sidecars under `pipeline/tags/<docId>.json`, was removed on 2026-10-20 because no sidecar data existed and the editor started work after the retirement. The editor answers `/api/tags` with 404 like any unknown route. Vocabulary assignments use the source-bound annotation field and editorial register.

### Vendored versions (from the file headers in `docs/lib/`)

| Library | Vendored | File |
|---------|----------|------|
| Bootstrap | 5.3.3 | `lib/bootstrap.min.css`, `lib/bootstrap.bundle.min.js` |
| D3 | 7.9.0 | `lib/d3.v7.min.js` |
| OpenSeadragon | 4.1.1 | `lib/openseadragon.min.js` |

D3 comes from `https://cdn.jsdelivr.net/npm/d3@7.9.0/dist/d3.min.js`, the single-file UMD dist build of the release, vendored on 2026-08-28 and licensed ISC. Cytoscape.js 3.30.4 was vendored until the same day, when the network view moved to D3 and `lib/cytoscape.esm.min.mjs` was deleted. `lib/marked.min.js` (marked 15.0.12) is still in the folder as a remnant of the knowledge page removed on 28.08.2026, and no page loads it.

The pins lag behind upstream. That is deliberate. The versions are frozen since they worked, and without a package manager an upgrade means editing files by hand and retesting every page.

## Site pages

| Page | Purpose |
|------|---------|
| `index.html` | Source catalogue with search, category and availability filters, source attribution and links to accessible text or first images |
| `viewer.html` | Source explorer. OpenSeadragon facsimile beside the transcription, with a line overlay coupling image and text, line corrections and editor-owned source annotations, plus a reading mode over the whole document text |
| `register.html` | Editor-owned Index with persons, places, controlled terms and links to source occurrences |
| `guide.html` | Installation and working guide for correction, source annotation and local versioning. It includes fetching and pulling the latest version before each session and states that annotation is available only in the local working edition |
| `exploration.html` | Workbench over the extracted content layer, a D3 network over `data/graph.jsonld` and a sortable entity table per source |
| `benchmark.html` | Results of the versioned prompt benchmark, read from `data/benchmark/` |
| `about.html` | About the project, data sources, imprint |

Navigation is generated centrally in `js/app.js`, so a page added to the site is registered in one place. The operator decided on 2026-10-20 that every page, the guide included, is English. Source text and quoted source wording stay as they are. The German data vocabulary stays German in the data, and `vocabLabel` in `js/utils.js` maps it to English labels for display. `js/strings.js` holds the wording that is itself a requirement, the provenance statements and the draft badge, and the browser tests import it so that they assert the shipped wording. On static hosting the viewer shows a persistent read-only hint (`#readonly-hint`) linking to `guide.html#launch`. The knowledge base itself has no page on the site since 28.08.2026; it lives as Markdown under `knowledge/` at the repository root, outside the published `docs/` tree and addresses agents and repository readers, while the About page links to it on GitHub.

`js/sources.js` controls source selection. The shared `js/source-images.js` validates the recorded collection URL and constructs only its known first-page image. The viewer chooses this read-only path for explicitly image-only documents before contacting the local document API. Errors for documents known to carry transcription remain errors. A collection page total never generates fictitious image pages, and text editing controls stay unavailable for image-only documents.

## Network visualisation: D3

### Why D3

The network view on `exploration.html` reads `data/graph.jsonld`, the aggregated graph over every document that carries an entity extraction. It draws entity and document nodes with two kinds of edge, attestation of an entity in a document and co-occurrence of two entities in one transcription line.

Cytoscape.js held this view until August 2026 and was replaced. The demo file it read was hand-made, and its default styling put a label on every edge, which made the canvas unreadable at a few dozen nodes. The requirement that replaced it is readability under a filter, so what the layout needs is direct control over force parameters, node shapes, label rules and hit areas. D3 gives that control in one force simulation with an SVG scene graph; the built-in graph algorithms of Cytoscape were never used.

| Library | Renderer | Node ceiling | Control over layout and marks | Graph algorithms |
|---------|----------|--------------|-------------------------------|------------------|
| **D3 7** | SVG (Canvas possible) | Some thousands with SVG | Full, forces and marks are written out | None built in |
| Cytoscape.js | Canvas, WebGL from 3.31 | High, with WebGL | Through a style sheet and layout presets | Yes (BFS, PageRank, betweenness, communities) |
| Sigma.js v3 | WebGL native | High | Through graphology | Through graphology |
| vis.js | Canvas | Low | Low | No |

Loading it as a classic script keeps the runtime free of a bundler, because the pinned single-file dist build is UMD:

```html
<script src="lib/d3.v7.min.js"></script>
```

The view code lives in `js/network.js` as an ES module and reads the global `d3`.

### What keeps the view readable

Object entities outnumber persons and places by an order of magnitude, so they start hidden and are switched on through the type filter. Edges carry no labels at all; the pair, the count and the loci of an edge live in the detail card that a click opens. Labels stand permanently on persons, places and documents and on objects attested more than once, with the remaining object labels appearing on hover. The collision force reserves extra radius for a labelled node, which spreads labels apart without a label-placement pass. Under `prefers-reduced-motion` the simulation is stepped to convergence synchronously and the settled layout is painted once.

### Scale and the two graph problems

The current graph is small, a few hundred nodes at most with objects switched on, so a live force layout over the whole set is fast enough and needs no progressive disclosure. The cost that is already noticeable is the filter change: every toggle rebuilds the node and edge DOM, runs a fresh simulation and finishes with the label-separation pass, which is why switching the objects on takes a moment (operator observation, 2026-08-28). The head-room in this architecture, in the order to use it: seed the simulation with the previous positions instead of starting cold, cache settled positions per filter state, cap the label pass by iteration budget, and only then a Canvas renderer when node counts grow past what SVG carries.

The SiCProD court network is a different problem, with several thousand persons and tens of thousands of relations. The prototype-era network page solved it by progressive disclosure, an ego network around Sigmund as the entry point with a bounded full view behind a toggle. That page was removed in the August 2026 consolidation; the design reasoning is preserved in design.md and applies again when the court network returns as a view over edited text. At that size SVG marks become the bottleneck and a Canvas renderer is the upgrade path.

Layout pre-computation was tried once, as a script writing a `data/network.json` with fixed node positions. It was removed in August 2026 together with its output, because the layout runs fast enough in the browser and a live simulation lets a filter change re-lay the graph, which a frozen layout cannot.

## Document viewer: OpenSeadragon

Zero dependencies, IIIF support, deep zoom.

```html
<script src="lib/openseadragon.min.js"></script>
```

Images come from Transkribus IIIF URLs, loaded as a plain image source (`viewer.open({ type: 'image', url })`) rather than as a tiled IIIF service. That is enough for single pages and saves a request round trip per tile.

The transcription panel is separate HTML beside the viewer. `buildLineOverlay` in `js/viewer.js` draws the line polygons of the PAGE XML, held in `data/transcriptions/` under `regions[].lines[].coords`, as an SVG overlay on the image. The polygons address the original scan, while Transkribus serves `full/max` scaled down to its maximum image area of ten megapixels, so the overlay takes its coordinate space from the IIIF `info.json` of the image and falls back to the loaded size, which is exact below that limit. Hovering or focusing a line in the text marks its polygon, hovering a polygon marks its line, and a click on a polygon scrolls to the line. A document the pipeline transcribed itself has no layout analysis and therefore no overlay.

## Search: custom vanilla JavaScript

No library is needed. `Array.filter()` with `Map` and `Set` handles the data volumes involved. The logic sits inline in the page that uses it, as plain functions over a small filter-state object, rather than as a class.

The source search on the home page filters over category, availability tier and free text. A faceted search across the SiCProD entities ran in the prototype phase with facets for entity type, gender, function and place type. Institution was never usable as a facet, because almost all institution records carry no type (see data.md), and a period slider fails on the heterogeneous and often missing datings.

## Data loading

Every page loads only the JSON files it needs. `js/data-loader.js` exports `loadJSON(path)`, caching per file in IndexedDB and versioning the cache through the constant `DATA_VERSION`.

```javascript
export async function loadJSON(path) {
  const cached = await getFromCache(path);
  if (cached) return cached;
  const resp = await fetch(path);
  if (!resp.ok) throw new Error(`Failed to load ${path}: ${resp.status}`);
  const data = await resp.json();
  putToCache(path, data);
  return data;
}
```

IndexedDB is optional. If the database does not open within one and a half seconds, or fails outright, the module falls back silently to plain `fetch()`.

## Project structure

```
DoCTA/
├── docs/                   Published site, GitHub Pages serves this folder on main
│   ├── *.html              index, viewer, register, guide, exploration, benchmark, about
│   ├── css/styles.css      Shared design tokens and site styles
│   ├── css/viewer.css      Working editor layout and disclosures
│   ├── css/viewer-registry.css  Annotation field, register sidebar and source marks
│   ├── css/register.css    Index page
│   ├── css/guide.css       Working guide
│   ├── js/                 ES6 modules of the site
│   │   ├── app.js          Navigation, banner, footer
│   │   ├── benchmark.js    Benchmark tables from data/benchmark/summary.json
│   │   ├── data-loader.js  Fetch JSON, IndexedDB cache
│   │   ├── entity-view.js  Attestation links and provenance badges, shared by
│   │   │                   exploration views
│   │   ├── guide.js        Local-service detection and exercise links of the guide
│   │   ├── network.js      D3 force network over data/graph.jsonld
│   │   ├── utils.js        Formatting, sorting, escaping, localStorage, vocabLabel
│   │   ├── strings.js      Requirement-bearing interface wording (provenance, draft badge)
│   │   ├── viewer-render.js  Transcription, reading text, TEI
│   │   ├── viewer.js       Viewer page controller and image navigation
│   │   ├── viewer-review.js  Correction drafts, explicit save/discard and export
│   │   ├── viewer-local.js   Local editor capability and API requests
│   │   ├── viewer-annotation-workspace.js  Shared annotation popover and its source context
│   │   ├── viewer-annotation-popover.js    Popover positioning and fixed fallback
│   │   ├── viewer-registry.js          Registry interaction in the viewer
│   │   ├── viewer-registry-markup.js   Registry form markup
│   │   ├── viewer-registry-anchors.js  Source-range rendering of saved occurrences
│   │   ├── viewer-registry-display.js  Search labels, Occurrence links, history
│   │   ├── register.js       Editor-owned Index view and source links
│   │   ├── sources.js        Searchable source overview
│   │   └── source-images.js  Validated first-image metadata
│   ├── data/               Pre-processed JSON, git-tracked
│   │   ├── benchmark/      Published export of the prompt benchmark, the summary
│   │   ├── demo/           Entity and relation extraction on Thaur A 49.1
│   │   ├── entities/       Line-anchored entities per document, input to the TEI build
│   │   ├── graph.jsonld    Aggregated entity graph over all extracted documents
│   │   ├── pipeline/       register_summary.json, the site projection of the register,
│   │   │                   and transcriptions/ for the documents DoCTA transcribed itself
│   │   ├── tei/            Generated TEI P5, one file per document
│   │   └── transcriptions/ Inventory transcriptions from Transkribus PAGE XML
│   ├── lib/                Vendored dependencies
│   └── knowledge/          This knowledge base
├── evaluation/
│   ├── benchmark/          Versioned prompt benchmark: pages, prompts, runs, metrics
│   ├── pilot/              The benchmark prompts on continuous, uncurated material
│   ├── pilot2/             The same configuration on a wider slice of unseen material
│   ├── checks/             Reference-free checks over the runs, currently the
│   │                       arithmetic probe of the account-book amounts
│   └── edition/            The pipeline's own per-page transcriptions for edition use
├── experiments/
│   └── transcription-test/ The frozen first VLM transcription test of 26.08.2026
├── pipeline/               Page register (per-page content class, empty evidence,
│   │                       verification status, provenance-tagged transcription runs),
│   │                       TEI generation, validation, healthcheck
│   ├── accounts/           Executable part of the account-book encoding specification
│   ├── reviews/            Saved correction events
│   ├── annotations/        Human decisions on machine proposals (created on first write)
│   ├── registry/           Editor-owned register index.json (created on first write)
│   ├── prompts/            Prompts of the pipeline's extraction scripts
│   └── schema/             Vendored tei_all.rng and the project schema docta.rng
├── scripts/                Python build-time scripts
└── tests/                  Playwright checks run locally (see Tests)
```

`pipeline/annotations/` and `pipeline/registry/` are not part of the repository. The atomic writers in `io_paths.py` create a folder when the local editor first saves into it, so a fresh clone lacks both until that happens.

The module layout departs from the original plan, and it has moved twice. One module per page was planned (`network-view.js`, `search-engine.js`, `source-table.js`, `document-viewer.js`, `pipeline-demo.js`). What was built first was the opposite rule, page-specific JavaScript as `<script type="module">` directly in its HTML file, with `js/` holding only what several pages share. The reason was the missing build step, since each module costs an additional HTTP request while the code of one page is used by no other.

That reason stopped deciding on 28.08.2026. The viewer's inline script had become the largest body of front-end code in the repository, past the point where reading one file explains one page, and inline code is code that no linter reads and no test can import. The rule since then splits by weight. Small page wiring stays inline, meaning the collection of DOM handles, the listeners of a page's own controls, and the orchestration that holds the page state. Substantial view logic lives in a module under `js/`, meaning whatever builds markup from data, carries a contract with the pipeline, or is worth a test of its own. `js/viewer.js` now keeps the OpenSeadragon wiring, the line overlay, the pager and the URL state, while its transcription rendering sits in `js/viewer-render.js` and its curation view in `js/viewer-review.js`; that module takes the DOM handles of the review bar and a context callback from the page and holds no page state itself. `js/entity-view.js` holds what the exploration views say about an extracted entity record, its attestation links and its machine provenance. The handful of additional requests is accepted for this.

The planned folder `images/` for sample facsimiles does not exist either. Facsimiles load at runtime from the Transkribus IIIF URLs, and no image material lives in the repository.

## Design system

Consistent with coOCR/HTR, an external reference project developed by DHCraft.

| Aspect | Implementation |
|--------|----------------|
| Colour scheme | Warm, light |
| Review status | Green for secure, amber for worth checking, red for problematic, bound to rules or to a scholarly decision |
| HTML | Semantic, with ARIA labels |
| Layout | Desktop first, responsive, without a mobile focus |
| Typography | Monospace for source text, sans-serif for the interface |

## Build-time scripts (Python)

| Script | Input | Output |
|--------|-------|--------|
| `fetch_sicprod.py` | SiCProD API | `data/persons.json`, `data/places.json`, `data/institutions.json`, `data/functions.json`, `data/relations.json` |
| `transform_sources.py` | Source catalogue CSV plus `data/source_mapping.json` | `data/sources.json` |
| `fetch_transcriptions.py` | Transkribus API over OAuth2 | `data/transcriptions/{id}.json` |
| `map_sources.py` | Transkribus titles plus catalogue shelfmarks | `data/source_mapping.json` |
| `harvest_inventaria_mapping.py` | Public Transkribus Sites API of the Inventaria edition plus the IIIF keys of the page register | `data/inventaria_mapping.json` |
| `build_stats.py` | The exported JSON files | `data/stats.json`, currently read by no page |

The site computes the figures it shows in the browser, from the source catalogue in `data/sources.json` and the register projection in `data/pipeline/register_summary.json`, both of which it loads anyway. `build_stats.py` and its `data/stats.json` are left over from the prototype phase and have no consumer; the file stays as an exploration artifact. The pipeline scripts that write `data/pipeline/`, `data/tei/` and `data/entities/` live in `pipeline/` and are documented in `pipeline/README.md`.

Two of the collection scripts write files that are still in use. `explore_transkribus.py` writes `data/transkribus_collection.json`, which `index.html` loads for the first-page thumbnails of documents the register does not know, and which `transform_sources.py` reads for the page counts. `transkribus_status.py` writes `data/transkribus_status.json`, which no page loads but which `build_register.py` and `build_tei.py` read as the source of the Transkribus workflow status, and `fetch_transcriptions.py` and `map_sources.py` read as their document list.

One exploration script has no consumer for its output: `explore_transkribus_deep.py`. It documents how the data situation was established and stays in the repository for that reason.

## Editorial register persistence

The local API serves the editor-owned register at `GET /api/registry`. Mutations at `POST /api/registry` require the existing same-origin write token, the loaded registry revision and an editor identifier. `save-entry`, `save-mention` and `remove-mention` replace one validated state atomically under the shared review lock. `pipeline/registry/index.json` stores the current entries and mentions together with append-only before/after events, server timestamps and actors.

Entries use UUIDs independent of their names. Persons, places and terms have preferred labels, aliases and notes. Terms may have one broader term, with cycles rejected. Mentions carry document, page, line, UTF-16 start/end offsets, an exact quotation, the SHA-256 digest of the full saved line and an optional entry ID. IDs and kinds must agree. Empty assignment is an unresolved occurrence. A mention across a line break carries `continuation`, up to four further segments in the following lines of its page, each with its own line, offsets, quotation and digest; the anchor fields of the mention are its first segment, so a mention saved before continuation existed is unchanged. A changed source digest of any segment marks the retained occurrence stale and rejects an attempted save against the obsolete reading. A corrected reading can receive a new explicitly selected occurrence.

Date mentions have kind `date` and no entry ID. Optional `when`, `notBefore` and `notAfter` retain ISO strings at year, month or day precision. `when` excludes interval bounds. Validation uses the proleptic Gregorian calendar in years 0001–9999 and compares the first possible lower day with the last possible upper day. `uncertain` records the editor's uncertainty separately from precision. The service never converts a historical calendar or infers a normalized date. Other mention kinds reject these fields. Existing entries and historical events retain their original shapes under schema version 1.

The frontend searches precomputed name and alias forms locally, including umlaut variants. It never merges identities. Occurrence links preserve document, page and mention identity. Manual mentions and exact machine occurrences use different identifiers. The generated extraction index remains a separate name-based aggregation. The TEI/graph build does not consume the editorial register in this version. JSON export preserves the new research data and audit events.

Machine-proposal decisions retain their existing sidecar contract and now append actor, timestamp and previous/new decision values in the same atomic write. Historical files load with an empty history until a new decision is saved. Document API responses expose the selected original transcription run separately from human corrections. Source timestamps are read from saved events where available and otherwise remain as recorded in the run.

The frontend separates registry interaction and form markup into `viewer-registry.js` and `viewer-registry-markup.js`. `viewer-annotation-workspace.js` owns the single source context and popover for category selection, assignment and inline register-entry editing. `viewer-annotation-popover.js` positions the surface and provides a fixed-position fallback. Source-range rendering lives in `viewer-registry-anchors.js`, while search labels, fundstelle links and history presentation live in `viewer-registry-display.js`. Drafts survive surface dismissal, and source navigation requires saving or explicit discard. A registry response started before a subsequent save cannot replace that save's returned state. Global page navigation ignores Shift+ArrowLeft and Shift+ArrowRight so native keyboard text selection can extend without changing the source page.

`register.html` and `register.js` read the same local registry API for a dedicated Index view. The page searches and filters saved entries, resolves broader terms by ID and links occurrences to document, page and mention identity. It provides JSON export without write operations. The viewer no longer requests entity extractions or annotation sidecars and has no machine annotation layer. Earlier pipeline decisions and extraction data retain their existing storage and generation contracts.

## Working-version delivery

The application version comes from `pyproject.toml` and is returned by the local session API. The Windows and macOS launchers invoke the same Python server with automatic browser opening. They use locked uv dependencies or an existing local environment. A used port causes an explicit failure without stopping the service already listening. The CI platform matrix covers Windows, macOS and Linux, while native platform acceptance is only reported after an observed run.

## Tests

`tests/` holds six Playwright scripts and the shared helper `facsimile-fixtures.mjs`, which answers image requests from already cached facsimiles where the register's IIIF key matches and otherwise lets the original request through. Every script runs on the local machine, binds its server to a free port (port 0), and exits nonzero on any finding, which makes it usable as a gate. None of them loads the published site. The scripts locate states through attributes the pages expose for that purpose, `data-provenance`, `data-state`, `data-stale` and `data-testid`, rather than through visible wording.

- `smoketest.mjs` and `interaction-test.mjs` start a local server that serves the repository under the subpath `/DoCTA/`, as GitHub Pages does, so that path errors invisible at a domain root become visible. Both derive their page list from the `*.html` files in `docs/`, so a new page is covered without an edit to the tests. The smoke test loads every page and its citable deep links and reports console errors, uncaught exceptions, failed network requests, HTTP status codes from 400 upwards and internal links that resolve to no file. It also carries the language guard, which requires `lang="en"` on every page and checks rendered text and the string literals of the site scripts against a denylist of German interface words, excluding source text containers. The interaction test exercises the controls of each page and two named flows, the source search and the correction loop.
- `sources-ui-test.mjs` and `viewer-ui-test.mjs` serve `docs/` at the root and check named flows, the source overview and the viewer's header, dialogs, image fit and simplified correction flow. The viewer test answers the write API from memory.
- `registry-editor-test.mjs` and `guide-walkthrough-test.mjs` start the real `local_editor.py` over an isolated copy of the data and check registry editing and the guide's person exercise. `DOCTA_TEST_PYTHON` lets the guide walkthrough run in a separately installed Python environment.

Playwright is not a project dependency; the site itself has no Node dependencies. `tests/README.md` states how to install and run the scripts and what each one covers.

## coOCR/HTR as a reference

A browser-based VLM transcription workbench. It is an **external project** and no part of DoCTA.

| | |
|---|---|
| Demo | https://dhcraft.org/co-ocr-htr |
| Repository | https://github.com/DigitalHumanitiesCraft/co-ocr-htr |
| Stack | Vanilla JavaScript with ES6 modules, OpenSeadragon, no build process |

DoCTA adopts the visual design language of coOCR/HTR. Its earlier categorical confidence display is carried on here as a rule-bound review status. The code is not adopted.
