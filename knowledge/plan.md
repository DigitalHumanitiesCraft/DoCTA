---
title: Plan
project:
  name: DoCTA
  repository: https://github.com/DigitalHumanitiesCraft/DoCTA
method:
  name: Promptotyping
  url: https://dhcraft.org/Promptotyping/
status: draft
language: en
created: 2026-09-21
updated: 2026-10-27
authors: [Christopher Pollin]
template:
  name: Vorlage Plan
  version: 0.3
  url: https://dhcraft.org/Promptotyping/promptotyping-document/plan
related: [INDEX, project, specification, data, htr-evaluation, editorial-model, accounting-encoding, journal]
---

# Plan

## Readiness while awaiting feedback

On 2026-10-17 the operator set the immediate objective: wait for the historical project lead's feedback while reviewing, cleaning up and completing the existing technical workflows. The repository must remain ready to incorporate that feedback. The current work verifies the specified working edition from source selection through correction, annotation, persistence and export. Scholarly convention and modelling questions stay open for that feedback. Recorded feature wishes remain discussion material under the scope boundary in [specification.md](specification.md#requirements-of-the-project-lead).

| Existing workflow | Readiness evidence | Boundary |
|---|---|---|
| Find a source and open its image or text | Source UI, static smoke and interaction checks | Missing images and text remain explicit |
| Correct text, retain drafts and save locally | Viewer regression, guide walkthrough and local-editor tests | Original exports remain immutable; corrections do not approve pages |
| Resolve concurrent or repeated writes | Revision, review replay and rebuild/save regressions | Conflicting input is refused |
| Annotate a saved passage and maintain indexes | Registry browser checks and registry tests | Identities and vocabulary are editorial decisions |
| Return from an index to its source occurrence | Registry and guide browser checks | Changed source text requires anchor rechecking |
| Produce validated edition outputs | TEI validation and cross-artifact healthcheck | Editorial register JSON remains separate from TEI and graph pending a mapping decision |
| Work with an isolated repository copy | Alternate-root source, anchor and build regression | Missing input in the copy does not fall back to the original checkout |

The feedback round supplies observed use and substantive requirements. New model runs, corpus-wide processing and scholarly release retain their existing authorization and evidence requirements. The working guide and the open work in [journal.md](journal.md#open) are the entry points for the feedback, which arrived on 2026-10-20 and is recorded below.

The operator confirmed independent use and testing of the working edition on 2026-10-16. The intended processing scope covers all source material already present in the project. Small passages support technical trials and the optional joint historical pilot, without limiting that wider scope. Actual work depends on each source's available images, text and reuse conditions. The source and page registers document actual processing coverage.

Original spelling is retained in the working transcription, including forms such as `hawsrat`. Abbreviation expansion and an accepted reference sample remain unresolved. Unclear readings receive one uniform notation, decided and specified on 2026-10-20. Partner collaboration remains non-binding, with no confirmed proposal submission. Scholarly acceptance, publication permission and any commissioned scope require their respective decisions.

### Feedback round of 2026-10-20

The historical project lead tested the working edition. Her requests and the findings on them are input to the next work. Which of them become accepted work, and in which form, remains open, and [journal.md](journal.md#open) carries the points awaiting a decision.

| Request | Finding | Next step |
|---|---|---|
| Remove lines that do not belong to the source text | Most likely modern archival notes, foliation and editorial folio markers. The VLM already classifies such lines, and for exported documents the Transkribus region types could probably serve as well, but neither reaches the register ([data.md](data.md#pre-fetch-strategy)) | Built on 2026-10-20: Delete line keeps the line, its identity and reading, leaves reading text and TEI, and can be restored |
| Mark unclear readings | The operator decided one uniform notation ([specification.md](specification.md#interface-language-and-unclear-readings-decided-2026-10-20)) | Built on 2026-10-20: `[?]` and `[word?]` with tooltip, Mark as unclear in correction mode, `gap` and `unclear` in TEI; the model's brackets stay one neutral category |
| Annotate across line breaks | Every annotation and extracted entity is bound to one line, so a word divided at the line end, such as `Jo` / `seph`, is split or duplicated | Built on 2026-10-20: a selection across a line break saves one segment per line; the extraction entities stay line-bound |
| See the progress of the work | No overview of corrected and annotated pages exists in the interface | Built on 2026-10-20: a dot per page under the facsimile toolbar and the count of corrected pages in source header and overview |
| Access more pages of the household chamberlain inventories | A 024.1 is a single sheet and fully transcribed. The register holds no image reference for the pages of A 024.2, so further pages need image keys from authorized Transkribus metadata | Obtain the metadata through the account holder |
| Link persons to SiCProD | External identity enrichment is future work (specification.md) | Feasible semi-automatically, researched on 2026-10-27 ([journal.md](journal.md#open)); awaits the project lead's decision to use SiCProD as an authority |
| Fully English working edition | Decided by the operator on 2026-10-20 | Site and guide translated, German kept for source text and stored data vocabulary |

## Joint walkthrough

A joint walkthrough with the historical project lead begins with her research purpose. The operator set this conversation order on 2026-09-21. It supports an optional historical pilot and future collaboration. Independent use of the available material can proceed while these conversations remain open. Tool demonstration follows the research questions and does not determine the joint research scope.

1. Establish the historical question and what the editor wants to examine or change herself. The documented general wish is to study who does what with which objects and where. A specific first question remains to be chosen.
2. Select the material capable of answering that question, including a bounded passage. Account books are the leading research source. An inventory demonstration does not decide the pilot corpus.
3. Identify what must be annotated in that passage. Discuss source wording, interpretation, uncertainty and the needed unit of annotation before choosing categories.
4. Establish the intended use of the annotations, such as finding passages, comparing evidence, counting defined observations or reconstructing relations. This determines which editor-controlled terms and identities the register needs and whether a later structured model is required.
5. Demonstrate the relevant functions and collect the editor's experience against this concrete task.

Use [the Thaur inventory A 049.1](https://dhcraft.org/DoCTA/viewer.html?doc=11328300&page=1) for the initial interface demonstration when it fits the conversation. The [local editor](http://127.0.0.1:8742/viewer.html?doc=11328300&page=1) carries the revised working interface. Follow the Inventaria edition link to identify the imported transcription. Annotation in the working viewer builds the editor's own index and vocabulary. A Transkribus workflow status does not establish a reference transcription under the project's own convention.

Use [the silver inventory A 006.8 and .9](https://dhcraft.org/DoCTA/viewer.html?doc=12647153&page=1) to explain machine transcription and incomplete image references when that question arises. Its available transcription covers only part of the document. Technical demonstration corrections belong in an isolated test copy until a scholar confirms the reading.

The public viewer supports a browser draft and JSON export. Repository write-back uses the loopback editor started with `start-editor.cmd` on Windows or `start-editor.command` on macOS. Demonstrate save and reload before opening the optional reading text or validated TEI build under More. Closing the browser is not publication. A local Git commit records a change, and pushing to the public repository is a separate operator action.

### Guided editor exercise

Continue the local walkthrough with Thaur A 049.1, document 11328300. Earlier interface inspection established source orientation and page navigation and led to a complete initial image, a shared metadata header and fewer simultaneous editing controls. These decisions are recorded in the [working editor hierarchy](design.md#working-editor-hierarchy). The revised interaction still requires assessment on a real research passage.

For independent onboarding, the [working guide](../docs/guide.html#exercise) starts with the attested person wording on page 1 and separates entry creation from occurrence saving. This exercise needs no invented text correction. The correction steps below apply when the source image supports an actual change.

1. Identify title, shelfmark and historical date. Open Source details only for the additional source context.
2. Inspect the complete image, zoom to a passage, restore it with Whole page and navigate to the next image.
3. Open Edit, enter initials and select an existing text line. Enter confirms a browser draft, Escape cancels the open line edit. Change only a reading justified by the image.
4. Use Save changes, wait for the local-save confirmation and reload. The saved reading must remain. Discard changes discards the current page draft and preserves saved text.
5. Select wording in a saved line and create an editor-owned assignment as a person, place, date or controlled term. Reuse an existing register entry only when the source evidence supports the identity. Otherwise create an independent entry or retain an unresolved occurrence with a note.
6. Open Index, find the saved entry and return to its source occurrence. Discuss how its preferred label, variants, note and source history support the intended analysis. Record verbs as ordinary controlled terms only when they help the research question. The editor provides the vocabulary, and the interface has no dedicated verb category.
7. Under More, update the local edition output with its output date and inspect TEI if needed. This action derives files and does not publish them. The editorial register remains a separate JSON output in the current version.

After each step, collect the editor's observation, the source passage, any unexpected behavior and the effect on the research workflow. Preserve reported experience separately from agent interpretation and automated verification. The [working guide](../docs/guide.html) explains purpose, source provenance, correction and annotation, saved versus published state, and the remaining scholarly decisions. Revise it only from observed use and verified implementation.

### Meeting answers and scope

The current local edition supports independent correction and annotation work across the existing source material. A bounded joint pilot can establish the editor's needs. A funded project would establish its agreed deliverables, remaining transcription rules, accepted reference sample, research vocabulary, account-book edition and cross-source interpretation. Those are substantive research outputs and cannot be inferred from a working viewer. The installation on the historical editor's computer still needs its own save-and-reload check. Source images can require network access even when editing runs locally.

The question about the five missing silver-inventory pages concerns absent image references. Authorized collection access or a document metadata export can supply them. Receipt of the references enables ingestion and a separate transcription run, and does not mean the pages have already been transcribed. The project lead identifies the intended document and grants access through the service or supplies its metadata, without putting account credentials in project documents.

Automated Inventaria import is technically implemented for an explicitly selected public document, including pagination and PAGE annotations. Permission must specify the intended material, attribution, annotation reuse and publication. A successful trial import does not establish corpus completeness, permission or a recurring synchronization service. Incoming source versions must preserve existing local corrections.

Quantification distinguishes transcription error against an accepted reference, documented correction kinds, and historical counts derived from interpreted entries. It records no working duration. A changed line is neither one error nor one scholarly decision. Historical quantities require a defined unit and denominator, with Roman numerals, monetary units, omissions, source coverage and duplicate mentions checked separately. The comparison of recognition methods requires a common reference and a specialized HTR comparator.

The editor-in-the-loop interaction is the scholar's correction of a source-bound reading and assignment to her own person register or vocabulary. It does not retrain a recognition model or automatically write back to Transkribus. The [annotation contract](specification.md#annotation-curation-in-the-viewer) distinguishes text corrections, retained legacy data and manual assignments. Highlighted mentions open their corresponding editing form. New assignments cover a selection within one saved line or one drag across a line break, saved as one segment per line, and currently export as JSON separately from TEI and the graph.

The meeting of 2026-09-21 shaped the working editor hierarchy ([design.md](design.md#working-editor-hierarchy)). The first historical question, a bounded source passage, the remaining transcription rules, useful controlled terms, the reference sample and the intended edition output are still to be established with the historical project lead. Inventory passages demonstrate the interface. Account books remain the project's leading research source and require their own accepted pilot. Repeated entity mentions and graph co-occurrence do not establish ownership, exchange or a historical event.

Demonstration changes belong in an isolated copy and carry no scholarly status. The local interface, saved research data and published website remain distinct states. The public links identify the examples, while the local editor is the demonstration target for the revised workflow.

## Work sequence and acceptance

| Work | Required input | Concrete result | Acceptance evidence | Responsible decision |
|---|---|---|---|---|
| Independent use | Existing source material and the inputs available for each source | Source-bound correction and annotation work across the existing inventory | Saved changes retain source anchors and provenance, technical trials may use small passages | Operator sets own-use scope, scholarly acceptance remains separate |
| Joint editorial pilot | Repository clone and a source selected with the historical editor | Saved correction with original text and reviewer provenance | Reload reproduces the reading, a stale concurrent edit is rejected, generated TEI validates | Project lead accepts the working interaction |
| Source completeness | Authorized Transkribus metadata or exported document metadata | Page manifest with image references and explicit omissions | Expected page numbers match retrieved metadata, each reference resolves | Account holder provides access to the intended collection |
| Inventaria reuse | Permission covering the intended texts, annotations and publication | Provenance-preserving import with PAGE annotations | Completeness, line anchoring and annotation offsets checked, attribution and license recorded | Project lead coordinates permission with Inventaria |
| Transcription convention | Confirmed retention of original spelling, plus decisions on abbreviation expansion, illegibility, deletion, foliation and line structure | One convention and a versioned, accepted reference sample | Every sample page reviewed against its image and tied to the convention | Operator confirmed the spelling choice, historical editor accepts the full convention and reference |
| Recognition evaluation | Accepted sample and a specialized HTR baseline | Comparisons by page and source stratum, with numeral errors inspected separately | Held-out evaluation, line omissions, normalization profile and failed cases reported | Project lead approves fitness for the research task |
| Correction documentation | Source-bound corrections under the convention | Original and corrected readings with actor and save time | Saved events resolve to their source document, page and line | Historical editor supplies the reading |
| Inventory annotations | Editor-defined vocabulary and saved transcription anchors | Source-bound assignments to independent person, place and term entries, with unresolved occurrences retained | Entries and assignments survive reload, preserve history and become stale when their source text changes | Editor of the working layer decides identities and vocabulary; scholarly acceptance remains separate |
| Account-book edition | Real PAGE anchors, accepted text and an accepted Annotation Set | TEI and RDF for a selected accounting passage | JSON contracts, RELAX NG, Schematron and SHACL all pass | Historical editor confirms accounting interpretation |
| Historical pilot | Source passage, research question and an observable contrary finding | Traceable claims connecting source passages across genres | Each claim resolves to evidence and distinguishes interpretation from transcription | Project lead chooses the case and interprets it |
| Proposal revision | Pilot evidence and revised proposal text | Methods, responsibilities and scope matched to demonstrated work | Every promised output has an input, acceptance criterion and owner | Project lead agrees scope, resources and submission text |

Each step may expose a change needed in an earlier one. Batch recognition remains a separate operational step with source-specific inputs. Scholarly claims and release follow [htr-evaluation.md](htr-evaluation.md). The scope decision above starts no model run. The local editing demonstration needs no new paid recognition run.

## Decisions to obtain in the conversation

| Decision or input | Why it is needed | Smallest useful answer |
|---|---|---|
| First source passage and research question | A source-wide promise cannot be tested by a generic prototype | Select one passage and state the historical observation sought |
| Remaining edition convention | Original spelling is confirmed, while consistent correction and evaluation still need the other rules | Decide abbreviation expansion and uncertain readings, then agree the remaining rules and reference sample |
| Representative reference | Repeated agreement between machines does not establish accuracy | Name pages spanning the relevant hands and layouts, and who will accept them |
| Inventaria permission | Public readability does not determine reuse terms | Confirm allowed corpus, annotation reuse, attribution, license and publication |
| Missing Transkribus pages | The viewer can only open references actually present | Supply collection/document access or a metadata export with page image keys |
| Joint deliverables | Independent use covers the existing material, while partner collaboration remains non-binding | Agree any joint pilot, scholarly acceptance and later commissioned or funded outputs |
| SiCPAS interpretation | Entity occurrence alone cannot establish a practice or event | Annotate one real action and explain the evidence needed to aggregate an event |

## Historical pilot proposal for discussion

### First source-bound annotation exercise

The recorded core wish is to inspect who does what with which objects and where ([specification.md](specification.md#requirements-of-the-project-lead)). The research dimensions concern court practices, possession and object movement, and spatial hierarchies ([domain-knowledge.md](domain-knowledge.md#three-analytical-dimensions)). Source-bound term assignments let the editor collect passages for these questions after saving the transcription.

Start with the silver inventory, page 1, where the existing lines `v12` through `v15` describe plates. Select the relevant wording in a saved line, assign a term and use the note to identify the surrounding passage and the question it raises. `Inventarisierung` is a provisional search term for this passage. The list of plates alone does not establish an object transfer. A second passage is the Thaur inventory, page 2, line `r5l3`, whose current reading is `gnedigen herrn zekawffen gegeben.` A provisional `Kauf / Beschaffung` term assignment locates the action wording, while the note records that agent and object must be read from the surrounding lines. Both readings still require checking against their images.

Possible terms for discussion are `Inventarisierung`, `Übergabe`, `Kauf / Beschaffung`, `Zahlung`, `Besitz / Verwahrung`, `Raumnutzung` and `Zeugenschaft`. They are examples for the conversation and are created only when the editor chooses them. The editor controls the vocabulary. Verbs may be ordinary terms, while the interface provides no dedicated verb category. Record what the passage says, what remains uncertain and which neighbouring lines matter. A term assignment does not establish an event, person identity, ownership direction or a complete accounting transaction. Event aggregation and the final verb-centred annotation guidelines remain scholarly decisions.

The editor can search saved terms in Index and follow their source occurrences across documents. Register export includes entries and assignments as JSON. Formal conversion to SiCPAS, TEI or RDF requires a later explicit mapping. Review the terms used in the first passages together before introducing those functions.

### Historical claim

A source-bound question is how a documented transfer or payment places a person in relation to court material and an institution. An inventory may attest a holding or transfer, an account may attest a dated payment with a stated unit, and a court ordinance may prescribe a task. These are different evidential roles. Their combination requires explicit temporal and identity checks.

Use the selected passage to decide whether the research needs a material inventory, an accounting event, or a comparison of prescribed and recorded practice. Raitbuch 2 remains the working account book. Court kitchen and provision or pay outside the territory remain candidate cases until the project lead selects one.

A negative finding must remain representable. A payment without a named purpose cannot establish the corresponding practice, and a shared name without corroboration cannot establish identical persons. A proposed cross-source link therefore records its evidence and the reason an alternative reading was rejected or left open.

## Correction provenance

The operator excluded time tracking and separate page approval stages on 2026-09-21. The working process records a correction when it is saved. Each event identifies document, page, line, previous reading, corrected reading, actor and server timestamp. The source export remains unchanged. A later correction creates a further event and a new effective page reading. Git records selected file states after an explicit commit.

The historical editor selects passages across relevant hands, genres, layouts and difficult readings. Quantification can describe the documented changes and their kinds once a comparison convention and sample are agreed. Character and word error rates require an accepted reference. Numerals, omissions and monetary units need separate inspection because a small character error can change historical interpretation.

## Boundaries still requiring implementation or evidence

Structural insertion, split and merge of transcription lines require stable new line identities, explicit region membership, facsimile geometry rules and migration of downstream annotation anchors. Excluding a line, marking an unclear reading and a mention whose segments are each anchored to their own line keep every line identity and need no anchor migration.

Emptying an existing reading is supported and preserves its line anchor. It is unsuitable for removing a line that is not source text. The TEI then still claims an empty line, editorial anchors on that line become stale, and an extracted entity anchored there drops out of the TEI and is flagged by the healthcheck. A line exclusion flag is the intended alternative.

The account-book preparation build creates a machine-unrevised TranscriptionRevision and checksummed manifest. A generated test PAGE carrier proves software behavior only. A scholarly build requires genuine source anchors and accepted accounting annotations, and may not manufacture either.

The next prompt iteration, it03, is planned in `evaluation/benchmark/README.md` for after the reference sample has been adjudicated. Frozen prompts and measuring runs remain unchanged. The specialized HTR comparator, proposal revision and scholarly approval remain explicit dependencies.
