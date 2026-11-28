# Plan for Completing 24-046: OGC SensorThings API v2.0 Extensions

## Current state

**Solid:** Clauses 7–10 (Sensing/OM, Sampling, Relations, Actuation) — ~2,100 lines with 20 requirement classes, property/relation tables, figures.

**Gaps:** Everything administrative is still the Metanorma OGC template, Section 6 is a copy of the base standard, and 2 API-extension clauses are stubs.

## Phase 0 — Build & hygiene (quick wins)

- [x] Fix `metanorma.yml:5` — references nonexistent `23-019.adoc`, should be `24-046.adoc` (breaks `bundle exec metanorma` builds)
- [x] Fix broken ref: `sections/clause_04_terms_and_definitions.adoc:3` uses `<<OGC06-121r9>>` but the references entry is `OGC06121r9` — renamed the anchor in clause_03 to `OGC06-121r9` (also flagged in dated `.pdf.err`)
- [x] Run `./build` for a clean baseline — done: `OGC06-121r9` citation now resolves as a link; no unresolved-reference warnings in the log; remaining known flags: empty `<<sensing-core>>` (until Section 6 rewrite) and 9× "Hanging paragraph in clause" warnings

## Phase 1 — Normative framework text

- [ ] `sections/clause_01_scope.adoc`: write Scope (the 6 extensions) + Security Considerations (currently empty)
- [ ] `sections/clause_00_front_material.adoc`: Preface and Abstract (both placeholders)
- [ ] `sections/clause_02_conformance.adoc`: replace `XXXX`/`AAAA`/`BBBB`/`Annexes TBD` with a real statement of the ~20 requirement classes; the "Distributed Computing Platform profiles" sentence probably doesn't apply here
- [ ] `sections/clause_04_terms_and_definitions.adoc`: drop the `example term`, either define new terms (Deployment, Sampler, RelationRole…) or defer to the core spec

## Phase 2 — References

- [x] `sections/clause_03_references.adoc` rewritten: template junk removed; now lists OGC 23-019 (base standard), OGC 20-082r4 + ISO 19156:2023 (OMS), OGC 06-121r9, ITU-T Y.2060, OData v4.01 Parts 1+2 + JSON Format, MQTT v5.0, OGC 24-014 (SWE Common), IANA Media Types. Entries follow the formats used in 23-019's own reference list
- [x] `relaton/` cache — no action needed: references are literal entries, `:local-cache-only:` prevents fetching, cached entries are stale but harmless
- [x] `sections/annex-bibliography.adoc` cleaned (example note and placeholder entry removed; OGC 18-088 STA 1.1 kept as informative predecessor reference)
- [x] Removed the template `example term` (incl. its `<<ISO19101-1>>` source) from clause 4 so no dangling citation remains; the actual terms work stays open in Phase 1

## Phase 3 — Content authoring

- [ ] Rewrite `sections/clause_06_overview.adoc`: currently a copy of the base standard 23-019 (https://docs.ogc.org/is/23-019/23-019.html) and needs to be rewritten for an Extensions document. While rewriting:
  - Reference the new everything-in-one figure (commit 0c27467)
  - Reconcile "Tasking part" naming (clause 10 is titled "Actuation Extension")
  - Resolve the `<<sensing-core>>` cross-document reference properly
  - Fix the OMS citation: text cites `[OGC 20-004r3 and ISO 19156:2023]`, but the OMS Topic 20 standard is OGC 20-082r4 — link `<<OGC20-082r4>>` and `<<ISO19156>>` (entries exist in clause 3)
  - Address `EDITOR` note at line 15 (non-IoT uses)
  - Fix typos `phenonmenonTime`/`FeatureofInterest`
- [ ] `sections/clause_11_rest_api_batch_requests.adoc`: only prose + an `EDITOR:` note — author the `$batch`-as-OData-Action requirement class, delete template stubs
- [ ] `sections/clause_12_rest_api_json_array.adoc`: requesting-data examples exist but are not formal requirements; "Creating Observations" is template stubs, and line 5 carries an open TODO — convert to requirement classes; fix `ProximateFeatureOfIterest` typos

## Phase 4 — Review of content sections 7–12

One step per content section:

- [ ] Review clause 7, `sections/clause_07_sensing_OM_extension.adoc` (Sensing/OM Extension): verify Deployment and ObservingProcedure property/relation tables against OMS (OGC 20-004r3); resolve open questions marked in the OM figure (commit c813fa3); remove `metanorma_fix_placeholder` workaround (line 46) once Metanorma bug #498 is fixed; fix typo `infortmation` (line 43)
- [ ] Review clause 8, `sections/clause_08_sampling_entities.adoc` (Sampling Extension): verify all 5 requirement classes and data model tables (updated in commit b99f95d) against the OMS sampling model; fix typo `Envionmental` (line 327)
- [ ] Review clause 9, `sections/clause_09_relations_extension.adoc` (Relations Extension): largest and newest section (+328 lines upstream) — verify the RelationRole and 7 relation requirement classes, role semantics and multiplicities; check consistency with the Relations figure and the new names from commits b2e31ad/0816d25
- [ ] Review clause 10, `sections/clause_10_actuation_entities.adoc` (Actuation Extension): verify TaskingCapability/Task/Actuator model, metadata types (commit e903e3a) and OData action examples; resolve the two `[OGC17-011r2]` SWE Common JSON citations (does not resolve on docs.ogc.org — the current SWE Common standard cited by 23-019 is OGC 24-014, already referenced in clause 3, so these likely become `<<OGC24-014>>`)
- [ ] Review clause 11, `sections/clause_11_rest_api_batch_requests.adoc` (Batch Request Extension) after authoring in Phase 3: check requirements against the OData v4.01 batch request specification and the abstract API (HTTP + MQTT bindings)
- [ ] Review clause 12, `sections/clause_12_rest_api_json_array.adoc` (JsonArray Format Extension) after authoring in Phase 3: check `$format=jsonarray` semantics against `$select`/`$expand`/`$count` behavior, examples valid JSON, structure description complete

Cross-cutting:

- [ ] Audit all `identifier::` URIs and `inherit::` strings for consistency across clauses 7–12
- [ ] Convert remaining bracket-style prose citations to proper cross-references to entries in clause 3
- [ ] General proofread pass (typos like `clasuse` in clause_00)

## Phase 5 — Conformance & ATS (largest structural gap)

- [ ] `sections/annex-a.adoc` is empty but normative: write one conformance class + abstract test per requirement, traceable to the ~20 requirement classes:
  - OM: parent + Deployment + ObservingProcedure
  - Sampling: Sampler, SamplingProcedure, Sampling, PreparationProcedure, PreparationStep
  - Relations: RelationRole + 7 relation classes
  - Actuation: TaskingCapability, Task, Actuator
  - Then Batch and JsonArray (from Phase 3)
- [ ] Update `sections/annex-history.adoc` with new draft rows

## Phase 6 — Final build & release

- [ ] Fix placeholder dates in `24-046.adoc:10-12` (`2029-03-30`)
- [ ] Full build; consider enabling more outputs than HTML (`buildInDocker.sh` only emits `-x html`)
- [ ] Verify zero unresolved-ID warnings
- [ ] Fix the 9 "Hanging paragraph in clause" warnings flagged by metanorma
- [ ] Update revision history
- [ ] Publish (build script copies HTML to `../hylkevds.github.io/24-046/`)

## Suggested order

0 → 2 → 5 (mechanical, unlocks OGC compliance tooling) alongside 1 and 3 (editorial judgment), then the per-section reviews in 4, finally 6.
