# KORRKAU — Korrelation, kausalitet og logisk tekstanalyse

**Status:** Forsknings- og udviklingsprojekt, specifikation v0.1 (2026-12-19).

KORRKAU er et kildebaseret analyseframework til nyheder, artikler og andre tekster. Det adskiller eksplicit: (1) hvad teksten påstår, (2) hvad kilderne dokumenterer, (3) statistisk korrelation, (4) begrundet kausal inferens og (5) formallogisk/argumentativ sammenhæng.

**Vigtig begrænsning:** En LLM kan ekstrahere og foreslå påstande og relationer, men er ikke autoritativ dommer over sandhed eller kausalitet. Fravær af dokumentation er ikke dokumentation for falskhed. En narrativ relation eller korrelation beviser ikke årsag.

## Mål
- Indlæs TXT, Markdown og URL; senere DOCX, PDF og kildesamlinger.
- Segmentér teksten i atomare, kontrollerbare påstande; gem præcis tekstspan og proveniens.
- Identificér præmisser, konklusioner, logiske relationer, usikkerhed, negation og retoriske virkemidler.
- Evaluer evidens med uafhængige kilder og dateret dokumentation; sammenlign eventtid og publiceringstid.
- Skeln mellem korrelation, tidslig rækkefølge og kausalitet, herunder confoundere, selektionsbias og omvendt kausalitet.
- Byg en argument- og årsagsgraf; eksporter en reproducerbar rapport (JSON/Markdown; senere HTML/PDF).
- Understøt først dansk og engelsk; senere flere sprog.

## Resultatklasser
**Faktastatus:** supported | contradicted | mixed | insufficient_evidence | unverifiable | not_checked.

**Relationsstatus:** textual_association | statistical_association | proposed_causal | causal_evidence | contested | undetermined.

**Logisk status:** valid_given_premises | invalid_inference | missing_premise | inconsistent | not_formalizable.

Statusdimensionerne må **ikke** slås sammen til én universel fake-score. Bevar citater, kilde-URL, tidsstempler og begrundelser.

## Arkitektur: FSN/FSM-inspireret
Et deterministisk, versioneret workflow med tilstande: INGESTED → NORMALIZED → CLAIMS_EXTRACTED → RELATIONS_MAPPED → EVIDENCE_ATTACHED → REVIEWED → REPORTED.
Fejl-, review- og genkørselsstier skal være eksplicitte. En fælles datamodel er autoritativ; GUI og rapporter er projektioner. LLM-forslag er uverificerede indtil valideret.

## MVP
1. TXT/Markdown input + JSON schema.
2. Påstandsudtræk og logiske markører med tekstspans.
3. Manuel evidensregistrering og udtrykkelig ukendt-status.
4. Relationsgraf (påstand, kilde, præmis, modsigelse og hypotetisk årsag).
5. Markdown/JSON rapport; automatiske tests med konstruerede eksempler.
6. Valgfri API-adapter til LLM med dataminimering og logging af modelversion/promptversion.

Se [SPECIFICATION.md](SPECIFICATION.md), [ROADMAP.md](ROADMAP.md) og [examples/camera_claim.json](examples/camera_claim.json).

## Principper
- Sporbarhed: hver vurdering kan føres tilbage til et originalt tekstspan og en konkret kilde.
- Reproducerbarhed: versionér regelpakker, modelkonfiguration og datasæt.
- Kalibrering: sandsynligheder må kun vises, hvis modellen er empirisk kalibreret.
- Sikkerhed: ingen automatisk omdømmeskadelig "fake"-etiket på personer eller kilder.
- Privatliv: ingen tekstsendelse til API uden brugerens aktive valg.
- Nul påstand om egentlig kausal identifikation uden passende data og identifikationsantagelser.

## Teknisk retning
Python-core (dataklasser/Pydantic, pytest, evt. spaCy), separat UI-adapter (PySide6 på Windows senere), valgfri LLM via API, JSON-schema output og uafhængig regelbaseret validering. Undgå at gøre GUI til analysens sandhedskilde.

Licens, datasæt og etiske reviewkriterier fastlægges før offentlig anvendelse.
