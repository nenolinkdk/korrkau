# KORRKAU — Analytisk specifikation v0.1

## 1. Grundmodel
En analyse har `document_id`, `language`, `source_uri`, `published_at`, `event_time`, `retrieved_at`, `content_hash`, `text`, `claims[]`, `evidence[]`, `relations[]` og `runs[]`.
Alle felter der ikke vides, repræsenteres med `null`, ikke med en opdigtet værdi.

### Claim
- `id`, `quote`, `start_offset`, `end_offset`, `normalized_proposition`
- `claim_type`: factual | statistical | causal | normative | predictive | rhetorical
- `modality`, `polarity`, `time_scope`, `entities[]`
- `fact_status`: supported | contradicted | mixed | insufficient_evidence | unverifiable | not_checked
- `evidence_ids[]`, `review_notes`

### Evidence
- `id`, `url`, `title`, `publisher`, `published_at`, `retrieved_at`, `event_time`, `quoted_excerpt`, `supports_claim_id`, `stance`, `source_type`, `independence_group`.
- Kildeuafhængighed, primærkilder, versionsændringer og mulige interessekonflikter skal evalueres; antal kopier af samme pressemeddelelse tæller ikke som uafhængig bekræftelse.

### Relation
- `from_id`, `to_id`, `relation_type`: supports | contradicts | entails | assumes | correlates_with | precedes | proposes_causes | evidence_for_causation | confounded_by | alternative_explanation
- `status`, `confidence_basis`, `source_evidence_ids[]`, `review_notes`.

## 2. Analyselag
1. NLP: sætning, lemmatisering, negation, modalitet, anafor, direkte/indirekte tale.
2. Påstandsekstraktion: atomaritet, falsificerbarhed, kvantificering og tidsperiode.
3. Argumentation: præmis, konklusion, enthymem, cirkelslutning, stråmand og fejlagtig generalisering; skeln mellem objektivt konstaterbare argumentformer og subjektive kategoriseringer.
4. Statistik: korrelationsmål ved tilgængelige rådata, stikprøvestørrelse, usikkerhed og manglende data; ingen beregning af r blot fra sproglig formulering.
5. Kausalitet: DAG, confoundere, mediatorer, collidere, temporalitet, omvendt kausalitet, alternative forklaringer; kausal identificering kun med passende studiedesign/antagelser.
6. Faktatjek: primærkilder, triangulering, kildedato versus hændelsesdato, genbrug af ældre materiale, citatkontrol.
7. Tekstpar: semantisk entailment, modsigelse, udeladelse, betydningsforskydning, oversættelsesdivergens.

## 3. Kontroller
- Et påstået årsagsled skal repræsenteres som en *hypotese*, medmindre dokumentation og identifikationsgrundlag foreligger.
- Korrelation og kausalitet rapporteres som forskellige dimensioner.
- Faktaklassifikation må ikke udledes alene af sproglige virkemidler, clickbait eller modelvurdering.
- Usikkerhed vises eksplicit; ingen ubegrundede procenttal.
- LLM-resultater krydstjekkes med deterministiske regler og menneskelig review.
- Alle analyser kan genkøres med versioneret datamodel og historik.

## 4. FSN/FSM
Tilstande: INGESTED, NORMALIZED, CLAIMS_EXTRACTED, RELATIONS_MAPPED, EVIDENCE_ATTACHED, REVIEWED, REPORTED, FAILED.
En transition kræver et inputkontrakt, en outputkontrakt og valideringsgates. Systemet skal kunne genoptages efter fejl uden skjult mutation.

## 5. Evaluering
Et kurateret gold-standard-korpus med to annotatorer; mål claim-span precision/recall/F1, relation-F1, dokumenteret kildehit-rate, kalibrering og inter-annotator agreement. Separér resultatmåling på dansk/engelsk og på genre. Undgå leakage mellem trænings-, udviklings- og testkorpus.
