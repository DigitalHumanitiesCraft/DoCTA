# CLAUDE.md

Repository instructions for agents working on DoCTA. Read this file explicitly when the active environment does not load it automatically.

## What this repository is

DoCTA develops a local working edition and a public static site for fifteenth-century Tyrolean court records. Maintained knowledge guides the durable, tested implementation. Read `knowledge/INDEX.md`, then the beginning of `knowledge/journal.md`, whose `## Open` section carries the open work, and the document responsible for the current question. The index defines the reading order and ownership of project knowledge.

Built with Promptotyping. Before conceptual or design work, consult the knowledge documents; after decisions with reasons, record them in `knowledge/journal.md`.

Start research conversations with goals, material, annotation needs and intended analysis before demonstrating tools (`knowledge/plan.md`). Keep source transcription, machine annotation and human correction provenance separate. Opening the viewer never authorizes a new paid model run. The operator excluded time tracking and page approval controls from the working editor. Only editor-owned annotations appear in the viewer. The separate research-tag interface was retired on 2026-09-21, and its backend (`local_tags.py`, `/api/tags`, `pipeline/tags/` sidecars) was removed on 2026-10-20. Index opens the saved person/place registers and controlled vocabulary. The separate editor-owned register preserves independent identities and does not yet feed TEI or graph output.

## Commands

Python is managed with uv (Python 3.11+, `pyproject.toml`, `uv.lock`). When `uv` is not on PATH, the project venv works directly: `.venv\Scripts\python.exe -m pytest` etc.

```
uv sync --locked                          # install runtime + dev dependencies
uv run pytest                             # fast suite (pipeline/, evaluation/checks/); slow marker excluded by pyproject
uv run pytest -m slow                     # clean-rebuild healthcheck and slow schema test; the hook runs check_pipeline.py directly instead
uv run pytest pipeline/test_build_tei.py  # one test file
uv run pytest pipeline/test_build_tei.py::test_name   # one test
uv run ruff check --fix . && uv run ruff format .     # lint + format
uv run pre-commit run --all-files         # everything the commit hook runs
```

Pipeline scripts anchor their paths at their own file location and run from anywhere:

```
uv run python pipeline/build_register.py            # rebuild documents.json + pages/
uv run python pipeline/build_register.py --project  # + site projection register_summary.json
uv run python pipeline/build_tei.py --date YYYY-MM-DD   # TEI to docs/data/tei/ (date from flag, never the clock)
uv run python pipeline/validate_tei.py              # both schema stages
uv run python pipeline/apply_review.py [file|DIR] [--dry-run]   # ingest viewer review exports
uv run python pipeline/local_editor.py          # loopback editor with repository write-back
uv run python pipeline/check_pipeline.py            # cross-artifact healthcheck, exit 0 only when clean
uv run python pipeline/check_pipeline.py --list     # check ids
```

Benchmark runner (needs `GEMINI_API_KEY` in the gitignored repo-root `.env`, provided by the operator per session):

```
python evaluation/benchmark/run_benchmark.py         # fill missing runs (skip-if-exists), write summary.json
python evaluation/benchmark/run_benchmark.py --eval  # recompute evaluation only
```

Site tests are Playwright scripts, installed separately (`npm install playwright && npx playwright install chromium`, deliberately gitignored). They run locally on a free port (port 0), locate states through `data-provenance`, `data-state`, `data-stale` and `data-testid` rather than visible wording, and exit nonzero on any finding, so they work as a gate. `smoketest.mjs` and `interaction-test.mjs` serve the repo under the subpath `/DoCTA/` like GitHub Pages and derive their page list from the `*.html` files in `docs/`. `smoketest.mjs` also carries the language guard, `lang="en"` on every page and a denylist of German interface words over rendered text and script string literals. `sources-ui-test.mjs` and `viewer-ui-test.mjs` serve `docs/` at the root and check named flows, the viewer test against an in-memory write API. `registry-editor-test.mjs` and `guide-walkthrough-test.mjs` start the real Python editor over an isolated copy of the data. `facsimile-fixtures.mjs` is a shared helper that serves already cached facsimiles:

```
node tests/smoketest.mjs
node tests/interaction-test.mjs
node tests/sources-ui-test.mjs
node tests/viewer-ui-test.mjs
node tests/registry-editor-test.mjs
node tests/guide-walkthrough-test.mjs
```

For the working editor, use `start-editor.cmd` on Windows or `start-editor.command` on macOS after installing uv. Both open the browser. `start-editor.ps1` is an equivalent PowerShell starter. The shared command is `uv run --locked python pipeline/local_editor.py --open-browser`. The README records platform verification limits. A plain `python -m http.server` is a read-only preview and provides no repository write API. To preview the benchmark alone, serve the repo root on a different free port and open `evaluation/benchmark/viewer.html`.

The editorial onboarding guide uses installed Python, `venv` and pip in the VS Code terminal. Keep `requirements.txt` aligned with `uv.lock` through `uv export --locked --no-dev --no-emit-project --no-hashes --format requirements-txt --output-file requirements.txt`. uv remains the maintainer tool and is not required on the editor's machine. Set `DOCTA_TEST_PYTHON` to an installed environment's Python executable to run the guide walkthrough against that environment.

## Architecture

Data flows in one direction. Transkribus exports and evaluation runs are inputs already in the repository; `pipeline/build_register.py` derives the page register from them; `pipeline/build_tei.py` derives TEI from register plus exports; the site under `docs/` reads pre-processed JSON from `docs/data/`. Generated outputs (`pipeline/documents.json`, `pipeline/pages/`, `docs/data/tei/`, `docs/data/pipeline/register_summary.json`) are never edited by hand.

- **Page register** (`pipeline/`, see `pipeline/README.md`): one entry per document and per page, holding `content_class`, `empty_evidence`, `verification` status and transcription `runs`. Runs are immutable; a better transcription is a new run, never an edit. Run ids encode origin (`transkribus`, `benchmark:<stem>`, `pilot:<stem>`, `pilot2:<stem>`, `edition:<stem>`, `review:<...>`). German vocabulary values (`leer`, `kassiert`, `gesichtet`, `abgenommen`, ...) are part of the data specification, defined in the README. A rebuild carries the ingested review state over from the existing register, so it destroys no review.
- **Correction loop**: GitHub Pages exports browser drafts as review JSON. The local editor saves corrections through a loopback API with revision checks and serialized writes. Events remain under `pipeline/reviews/`, effective text lives in the register, and source exports remain unchanged. New corrections carry no page decision. Legacy status and effort fields remain readable, and ingest retains compatibility mappings. The separate build validates the connected TEI set and updates static projections. The authoritative contract is in `pipeline/README.md` and `knowledge/architecture.md`.
- **TEI generation** (`build_tei.py`): diplomatic encoding, one file per document, page/region/line structure only, `<ab>` not `<p>` because no source has been read for more. Work-step provenance as `respStmt`/`revisionDesc`; the generator pins its own source with a sha256 digest in every file. A document the Inventaria project transcribed declares `resp-inventaria-transcription` beside the Transkribus layer and links its published edition as a `<bibl>` in `sourceDesc`; the wording follows the DONE page count and keeps the Transkribus workflow status apart from DoCTA's own facsimile review. Entities are encoded only where their position is deterministic in a named line; no certainty attributes anywhere, a model's confidence self-assessment never enters edition data.
- **Entity register** (`docs/data/tei/register.xml`, also from `build_tei.py`): the corpus-wide entity index as a `<standOff>` TEI file, `<listPerson>`, `<listPlace>` and a `<list type="objects">`, each entry holding the normalised form and the spellings attested for it. A marked entity in a document TEI carries no normalised form of its own and points at its entry with `ref="register.xml#<id>"`; objects are `<term>` because they are common nouns. The ids come from `pipeline/entity_index.py` and are shared with `docs/data/graph.jsonld`, so TEI and graph address the same entities.
- **Two-stage validation** (`validate_tei.py`): stage one TEI conformance against vendored `pipeline/schema/tei_all.rng`, stage two the project's own encoding specification `pipeline/schema/docta.rng`, a closed grammar over both file shapes of the directory in which `@cert`/`<certainty>` and `@key` on an entity are impossible by construction. Provenance of both in `pipeline/schema/SOURCES.md`.
- **Healthcheck** (`check_pipeline.py`): cross-artifact checks including byte-identical rebuild of register, TEI and `graph.jsonld` into a temp dir, with the TEI date taken from the files on disk and the TEI comparison run over the glob so `register.xml` is covered, plus orphan detection for artifacts in the working tree that the rebuild no longer produces and a reference check binding document `@ref`, `register.xml` and `graph.jsonld` to one id space. Determinism is a tested property; builders make no network calls and never read the clock.
- **Accounts module** (`pipeline/accounts/`): PAGE anchoring, typed editorial records, staleness checks and TEI/RDF validators. `build_edition.py` prepares a machine-unrevised TranscriptionRevision and checksummed manifest from a selected run and text-identical PAGE XML. Accepted accounting annotations and released TEI/RDF generation remain prerequisites described in `knowledge/accounting-encoding.md` and `editorial-model.md`.
- **Benchmark** (`evaluation/benchmark/`): fixed page set, frozen prompt iterations (a change is a new iteration), append-only runs with full provenance, k >= 3 repeats because single runs are noise. Never overwrite or delete a run or an iteration.
- **Edition track** (`evaluation/edition/`): the pipeline's own VLM transcriptions for edition use, one run per page, append-only, without summary or metrics because nothing is repeated or measured. The page set lives in `docs/data/edition_pages.json`. The register assigns synthetic line ids `v1..vn` to edition runs alone; the TEI of a document without a Transkribus export names `resp-vlm-transcription` and carries no zones, since no layout analysis produced polygons. The viewer reads such a document from `docs/data/pipeline/transcriptions/<docId>.json`, written by `build_register.py --project`; `docs/data/transcriptions/` remains the Transkribus export alone, and the text stays `machine-unrevised` until review.
- **Site** (`docs/`, served by GitHub Pages on `main`): static, vanilla JS with ES6 modules, no build step, no runtime package manager; dependencies vendored in `docs/lib/` at deliberately frozen versions. Details in `knowledge/architecture.md`.

## Constraints worth knowing

- Editorial registry writes require optimistic revision checks, the shared review lock and atomic state with before/after history. Anchors address saved line text through UTF-16 offsets and a SHA-256 digest. Equal names never imply equal persons. The contract lives in `knowledge/architecture.md#editorial-register-persistence`.
- Annotation editing belongs in one shared nonmodal popover beside the selected source passage. Category selection and register-entry editing use that same surface. Do not reintroduce AI annotation proposals into this working interface. Decorative horizontal separators and middle-dot separators (`·`) are excluded everywhere in the interface; the smoke test enforces the latter. The sidebar supports browsing the whole register. The initial categories are person, term, place and date. Preserve pending input across surface dismissal and require save or discard before source navigation. A draft decision must never acquire a changed source digest silently.

- Everything committed under `docs/` is published immediately on push to `main`. The knowledge base, internal notes, drafts and working states therefore stay outside `docs/`; `knowledge/` lives at the repository root for this reason.
- All VLM output is unrevised machine transcription until a scholar approves it, and is marked as such wherever displayed. Keep that framing in any UI or data change.
- `sources/` (project-internal, absent from the public clone) holds unpublished proposal text and correspondence; never recreate or commit it.
- Figures shown by the site are computed in the browser from `docs/data/sources.json` and `docs/data/pipeline/register_summary.json`; do not hard-code counts. `docs/data/stats.json` is a prototype-era artifact that no page loads.
- Interface language: the operator decided on 2026-10-20 that the entire website, including the working guide and the viewer, is English. Historical source text and quoted source wording stay German. The German data vocabulary (`leer`, `gesichtet`, ...) stays German in the data and is displayed through English labels by `vocabLabel` in `docs/js/utils.js`. Requirement-bearing wording such as provenance statements lives in `docs/js/strings.js`, which the browser tests import.
- Language split: code, code comments, this file, the knowledge documents in `knowledge/`, the top-level README and `pipeline/README.md` are English. German prose with English technical terms remains in `tests/README.md` and in the benchmark and pilot READMEs under `evaluation/`, while `evaluation/pilot2/` and `evaluation/checks/` are English. A new README under `evaluation/` is written in English; an existing one keeps its language. Follow the language of the document being edited.
- License: code MIT, documents and research data CC BY 4.0; published Inventaria transcriptions are cited with attribution wherever displayed or evaluated.
