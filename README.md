# Printerhjelp for Creative Arts – prototyper og prompter

Tre versjoner av **Printerhjelp**, en prototype laget i emnet IS-219 (UiA, Gruppe 5). Printerhjelp er et selvbetjent tillegg til nettbutikken [creativeart.no](https://creativeart.no). Der kan kunder feilsøke og vedlikeholde sublimeringsprintere selv, og sende saken videre til Renate når de står fast. Lena er butikkens (simulerte) KI-assistent.

Alle tre prototypene ble laget med Claude. Hver versjon bygger på den forrige og på tilbakemeldingene fra en testrunde. Repoet inneholder prototypene og byggepromptene for alle tre versjonene.

## Versjoner

| Versjon | Mappe | Live-versjon | Byggeprompt | Bygger på |
|---|---|---|---|---|
| 1 | [`prototype-v1/`](prototype-v1/) | [Åpne](https://claude.ai/artifact/2Xh2jP2EDEQF6xGMB3ixtG) | [`prompts/v1-byggeprompt.md`](prompts/v1-byggeprompt.md) | Undersøkelsesdataene fra Creative Arts |
| 2 | [`prototype-v2/`](prototype-v2/) | [Åpne](https://claude.ai/artifact/8CRwbM5G3BZSwh5NaGhcob) | [`prompts/v2-byggeprompt.md`](prompts/v2-byggeprompt.md) | Versjon 1 + testrunde 1 (Kunde A og B, IT-eksperten, Renate) |
| 3 | [`prototype-v3/`](prototype-v3/) | [Åpne](https://claude.ai/artifact/6FNKbXhvuoahz2XHAR11du) | [`prompts/v3-byggeprompt.md`](prompts/v3-byggeprompt.md) | Versjon 2 + testrunde 2 (Kunde C og D, IT-eksperten) |

## Kjøre prototypene

- **Versjon 2 og 3** er hver én selvstendig HTML-fil. Åpne `index.html` i en nettleser.
- **Versjon 1** ble laget med Claude sin Design-artefakttype. `Main.dc.html` og `canvas.json` er kildefilene, men de trenger artefaktens kjøremiljø (`support.js`) og kan ikke åpnes direkte. Bruk lenken over for å se den.

## Hva endret seg

- **Versjon 1:** Printerhjelp som tillegg på butikksiden i Creative Arts sine farger (rød og hvit).
- **Versjon 2:** Feilsøking i steg (printer → symptom → dysesjekk → veiledning → løst eller send til Renate), booking og PDF-sak til Renate, Lena, modellvalg og Renate-visning. Juletema på butikksiden.
- **Versjon 3:** «Slik gjør du det» for hvert steg, grunnleggende spørsmål før symptomvalget, Renates fulle rengjøringsrekkefølge, advarsel før blekkbytte, påminnelse hver 7. eller 14. dag, bekreftet telefonnummer ved booking og en simulert vedlikeholdsapp (PWA) med push-varsel.

## Om byggepromptene

Byggepromptene beskriver hver versjon fullt ut: kontekst, rammer, alle endringene og en sjekkliste for testing. De kan gis til en kodeagent sammen med forrige versjon for å bygge prototypen på nytt.

- [`prompts/v1-byggeprompt.md`](prompts/v1-byggeprompt.md) er rekonstruert i etterkant. Versjon 1 ble laget direkte i Claude uten egen byggeprompt.
- [`prompts/v2-byggeprompt.md`](prompts/v2-byggeprompt.md) er rekonstruert i etterkant, fordi den opprinnelige prompten ikke ble lagret.
- [`prompts/v3-byggeprompt.md`](prompts/v3-byggeprompt.md) er gjengitt i sin helhet.
- Kundenavn er byttet ut med Kunde A–D, og IT-eksperten er ikke navngitt.
