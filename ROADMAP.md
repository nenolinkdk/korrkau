# Roadmap

## Phase 0 — Metode og kontrakter
- [ ] Fastlæg evidensrubrik, annoteringsguide, datakontrakter og fejlklasser.
- [ ] Definér FSN/FSM transitions, testgates og proceslog.
- [ ] Opret minimum 20 syntetiske testtekster med forventede labels.

## Phase 1 — Offline MVP
- [ ] Python CLI, TXT/MD input, Unicode og spans.
- [ ] Påstande/negation/modalitet og logiske nøglemarkører.
- [ ] Manuel evidensregistrering, kilder og relationsgraf.
- [ ] Markdown/JSON rapport med tydelige ikke-vurderet og uafklaret.
- [ ] pytest, lint, CI og testkorpus.

## Phase 2 — Evidence retrieval og LLM
- [ ] URL og nyhedsmetadata; kildeindhentning med cache og citationer.
- [ ] Mistral/anden LLM via udskiftelig API-adapter; opt-in.
- [ ] Sporbar prompts, modelversion, pris og databehandlingslog.
- [ ] Benchmark mod menneskelig annotation; falsk-positive kontroller.

## Phase 3 — Kausal inferens
- [ ] DAG-editor og typer af confounding/selection bias.
- [ ] Statistikadapter til tabulære data med konfidensintervaller og antagelsestest.
- [ ] Eksplicit advarsel ved utilstrækkeligt studiedesign.

## Phase 4 — Windows UI og udvidelser
- [ ] PySide6 GUI som projektion af core state.
- [ ] Side-by-side tekster, kildekort og eksporterbar argumentgraf.
- [ ] DOCX/PDF import og rapporteksport.
- [ ] Udvidelse til oversættelseskontrol og længere tekstkorpora.

## Uden for MVP
Automatisk dom over personer, én samlet fake-score, kausale konklusioner baseret alene på overskrifter, live-autopublicering.
