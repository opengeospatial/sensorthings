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
- [x] `sections/clause_12_rest_api_json_array.adoc` AUTHORED 2026-11-29 (pending user `./build` verification): one requirements class `{identifier}/req-class/format/jsonarray` (obligation: requirement, Target Type: Web API, `inherit:: {identifierSta}/req-class/api/read`) with 7 requirements: request-format ($format=jsonarray), response-structure (@context/@count/structure/value/@nextLink; column objects; data-model default order), single-entity (flat `value` row — the user's singleton decision), complex-attributes (time types split via {"attribute","structure":["start","end"]}; geometry+open types embedded; sub-path extraction plain columns), query-options ($select/$expand column rules: @count iff $count=true, structure object, @nextLink always present), pagination (nextLinks preserve $format), create-observations (POST to Datastream's Observations collection with {structure,value} — EDITOR note: not yet in FROST v2). Examples: fixed ProximateFeatureOfIterest typos + invalid JSON + row/structure column alignment ($count=false→true, added count values, missing comma, trailing comma); added the verified singleton-with-large-$expand example; line-5 TODO resolved by writing the Creating Observations section. Review tweaks 2026-11-29 (user decisions): intro "column-oriented"→"table-like"; supersede NOTE extended with the 1.1 limitations (only Observations, no `$expand`; JsonArray covers all entity types + single entities + `$expand`); MAY-alias `$resultFormat=jsonarray` REMOVED — 23-019 specifies only `$format`, FROST accepting `$resultFormat` is an implementation artifact; singleton-example nextLink now carries the version segment (`https://example.org/v2.0/Datastreams(2)/Observations?…` — STA requires the service root to end in the API version, and `https`+`v2.0` matches 23-019's own example style; audit found no other concrete example.org URLs in the document). Build check DONE 2026-11-29 (renders as Requirements class 21 with Requirements 37–43 all linked, `<<OGC18-088>>` resolved; remaining err-report entries are expected: the STANDOC_48 hanging-paragraph warning (same class as clauses 7–11, Phase 6), MODSPEC_2 "prerequisite outside this document" (inherent — the inherited class lives in 23-019, stays), MODSPEC_1 "no corresponding Conformance class/test" until Annex A gains the jsonarray ATS; 64 MODSPEC_1 warnings doc-wide today, covering the still-ATS-less clauses 7–12). Remaining: Phase-4 review, Annex-A ATS
  - Round-2 additional probes on frostV2Demo (2026-11-29, post-fix): `$select=id,phenomenonTime/start,phenomenonTime/end` yields PLAIN extracted columns (structure strings, scalar values, `null` end for instants) — matches draft example 2; `$resultFormat=jsonarray` also works, but on user decision (2026-11-29) the alias is NOT specified — 23-019 defines only `$format`, and FROST accepting `$resultFormat` is an implementation artifact
  - Review tweak 2 (2026-11-29, user request): complex-attributes generalized from time-specific to type-driven over 23-019's own vocabulary — split regime: complex types with DECLARED ATTRIBUTES get the column-object split (member names + order from the data model, absent members `null`); time types TM_Object/TM_Period/TM_Interval are today's only core instances (start/end). Embedded regime: open types (JSON_Object, "no declared attributes"), untyped values (`Observation.result`), and geometry (observedArea/feature/location) stay single name-columns with verbatim values. Extension-added complex types with declared attributes are therefore covered automatically, without amending this extension. `$select`-path and example-comment wording generalized; `Sensor.metadata` removed from the embedded list — 23-019 types it as a primitive String (per encodingType). Correction on resultTime (user, 2026-11-29): no data-model conflict that affects 24-046 — 23-019 Table 17 types `Observation.resultTime` as TM_Instant (≈ DateTimeOffset, matches CSDL Edm.DateTimeOffset and FROST v2's plain ISO string); the complex `resultTime` is on Datastream (TM_Period). But 23-019's "Model elements" list carries an apparent erratum: the entry "TM_Object (Observation/resultTime): The complex type TM_Interval has mandatory declared attribute start and optional declared attribute end" pairs the wrong property (should presumably be TM_Object (Observation/phenomenonTime)) and even names the wrong type in the sentence (TM_Interval where TM_Object is meant) — flag for the 23-019 errata; no 24-046 text change needed (the type-driven rule is unaffected, and it names TM_Object, TM_Period and TM_Interval, which also covers 23-019's TM_Interval (body, Observation/validTime) vs TM_Period (CSDL) naming spread)
  - URI alignment action item: the doc mints the class as `{identifier}/req-class/format/jsonarray` (matching 23-019's `req-class/` convention, e.g. `…/spec/sensorthings/2.0/req-class/api/read`); frostV2Demo currently advertises `…/spec/sensorthings/extensions/2.0/req/format/jsonarray` (v1.1-style, mirroring `…/1.1/req/dataarrays`) — either FROST advertises the `req-class` URI, or the document class URI changes to `/req/format/jsonarray`; flagged to user
  - Prototype status: frostPegel MCP (FROST v2.0 API, but a v1.1 DATA MODEL behind it) — JsonArray behavior verified 2026-11-28: `@context` present; structure id column `id` (matches v2 default format and draft); nextLinks (outer, per-set, and nested `$expand` options) carry `$format=jsonarray`; `$count=true` inside `$expand` renders `Observations@count` + `Observations@nextLink` structure columns in draft order; paging verified; `$resultFormat` alias; complex-attribute splitting; `phenomenonTime/start` extraction; bare `$expand` with full property structure. But it proves nothing about v2-model properties (user will migrate it to a proper v2 endpoint)
  - frostV2Demo MCP (`http://192.168.178.46:91/FROST-Server/v2.0`, FROST v2.x ObjectModel, write enabled) — v2 data model confirmed: Features/FeatureTypes replace v1.1 FeaturesOfInterest; Datastream has ObservedProperties (0..*), ProximateFeatureOfInterest (0..1), UltimateFeaturesOfInterest (0..*), resultType/resultEncoding, and NO unitOfMeasurement; Observation has TM_Object phenomenonTime, DateTimeOffset resultTime, no resultQuality/parameters. Test data created 2026-11-29: ObservedProperty 1, Sensor 1, Thing 1, FeatureType 1, Feature 1, Datastream 1 (with Proximate/Ultimate FoI links), Observations 1–8 (3: resultTime+validTime+properties; 5: validTime; 7: resultTime+validTime 11:00–11:20; 8: properties+validTime 11:00–11:20)
  - v2 Datastream creation requires a SWE-Common JSON resultType (OGC 24-014), e.g. `{"type":"Quantity","label":…,"definition":"ObservedProperties(1)","uom":{"code":"Cel","label":"degree Celsius","symbol":"°C"}}` — accepted values are SWE-Common classes (Quantity, Count, Category, Text, DataRecord, …); `uom` is embedded in resultType (v1.1 unitOfMeasurement is gone), and the server derives/validates the Datastream↔ObservedProperties relations from `definition` (23-019 clause 8: reject if definitions don't resolve)
  - RESOLVED (2026-11-29, round 2): JsonArray functional on frostV2Demo after the port; all frostPegel-verified behaviors re-verified against the real v2 model: structure column with `id` first; TM split columns (instants → `[t, null]`); `resultTime` plain column; `result`/`properties`/`resultType` (nested `uom`) embedded verbatim; v2 nav names in `$expand` (ObservedProperties, Proximate/UltimateFeaturesOfInterest) with `@count`/structure/`@nextLink` columns in draft order; per-set `@nextLink` columns always present, value `null` when no further pages; inner nextLinks preserve `$format=jsonarray` (and carry inner `$count=true` forward); top-level `@count` sibling of `value`; paging chain followed page by page. Two v2-specific notes: jsonarray pages with offset `$skip` + explicit `$orderby` (not the v2 default format's keyset `$skipFilter`), and singletons are served as a FLAT `value` row (not array-of-rows) with `@context` ending `/$entity` — singleton+large-`$expand` case verified working
  - BLOCKED (2026-11-29, round 2): interval `end` renders as its own `start` whenever non-null (jsonarray only; default format always correct; instants fine): Observation.validTime rows 3/5/7/8 (stored 09:00–09:15, 10:00–10:20, 11:00–11:20, 11:00–11:20) all render `[start, start]`; Datastream.phenomenonTime (stored 08:00–10:30 per default format) renders `[08:00, 08:00]`. Anomaly lead: obs 5 rendered `[10:00, 10:20]` (correct) in the FIRST full-structure request of the session; every identical request since (consecutively re-run, stable) shows `[10:00, 10:00]` — either a mid-session redeploy or request-materialization caching; needs server-side look at the time-split writer on the v2.x jsonarray path
  - frostV2Demo MCP validator quirk: rejects `&` as option separator inside `$expand` parentheses — use `;` (e.g. `Observations($select=id,result;$top=3;$count=true)`)
  - RESOLVED (2026-11-29, user decision): singletons SHALL support the format — a) consistency, clients won't switch formats, b) single-entity GETs with very large `$expand` benefit from it. frostV2Demo now implements this correctly (flat row); frostPegel (v1.1 path) still 400s with the misleading "ResultFormat dataArray is only valid for Entity or EntitySet" message
  - RESOLVED/aligned (2026-11-29): conformance URI — frostV2Demo already registers `http://www.opengis.net/spec/sensorthings/extensions/2.0/req/format/jsonarray`, matching this document's identifier scheme; clause 12 requirement classes mint URIs under that scheme
  - Complex-attribute census (23-019 CSDL annex): in STA v2 the only fixed-member complex property types are the time types (TM_Object, TM_Period) — split to start/end; Geometry (location, feature, observedArea) is structured but variable-shaped (embed); everything else complex-valued is open-typed `Object`/`Untyped` — properties, Observation.result, Sensor.metadata, Datastream.resultType/resultEncoding (embed). v1.1's UnitOfMeasurement (split as [name, definition, symbol] by the v1.1 path) no longer exists in v2. Observation.resultTime and HistoricalLocation.time are primitive DateTimeOffset columns (no split)
  - v2 serialization notes for clause 12 wording: default format renders TM_Object instants as `{"start":"…"}` objects, not bare ISO strings (v1.1 gave plain strings); FROST v2 minimal-create responses still emit v1.1-style `@iot.id`/`@iot.selfLink` while full representations use `id`/`@id` (flagged to implementer)
  - Example-2 note: `ObservedProperties` (plural) and `ProximateFeatureOfInterest` are STA 2.0 elements (23-019 Table 11 lists the singular `ObservedProperty` — published-spec typo); the draft example is correct apart from the `ProximateFeatureOfIterest` typos and invalid JSON (missing comma before `Observations@nextLink`, trailing commas; also `$count=false` yet an `@count` column appears); the corrected expand query itself verified against frostV2Demo: column order matches the draft, per-set `@nextLink` columns always present (`null` when no further page)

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
