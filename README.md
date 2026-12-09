# Printerhjelp for Creative Arts – prototyper og prompter

Tre versjoner av **Printerhjelp**, en prototype laget i emnet IS-219 (UiA, Gruppe 5). Printerhjelp er et selvbetjent tillegg til nettbutikken [creativeart.no](https://creativeart.no). Der kan kunder feilsøke og vedlikeholde sublimeringsprintere selv, og sende saken videre til Renate når de står fast. Lena er butikkens (simulerte) KI-assistent.

Alle tre prototypene ble laget med Claude. Hver versjon bygger på den forrige og på tilbakemeldingene fra en testrunde. Repoet inneholder prototypene og promptene som bygde dem.

## Versjoner

| Versjon | Mappe | Live-versjon | Prompter | Bygger på |
|---|---|---|---|---|
| 1 | [`prototype-v1/`](prototype-v1/) | [Åpne](https://claude.ai/artifact/2Xh2jP2EDEQF6xGMB3ixtG) | [`prompts/v1-prompts.md`](prompts/v1-prompts.md) | Undersøkelsesdataene fra Creative Arts |
| 2 | [`prototype-v2/`](prototype-v2/) | [Åpne](https://claude.ai/artifact/8CRwbM5G3BZSwh5NaGhcob) | [`prompts/v2-prompts.md`](prompts/v2-prompts.md) og [`prompts/v2-byggeprompt.md`](prompts/v2-byggeprompt.md) | Versjon 1 + testrunde 1 (Kunde A og B, IT-eksperten, Renate) |
| 3 | [`prototype-v3/`](prototype-v3/) | [Åpne](https://claude.ai/artifact/6FNKbXhvuoahz2XHAR11du) | [`prompts/v3-prompts.md`](prompts/v3-prompts.md) og [`prompts/v3-byggeprompt.md`](prompts/v3-byggeprompt.md) | Versjon 2 + testrunde 2 (Kunde C og D, IT-eksperten) |

## Kjøre prototypene

- **Versjon 2 og 3** er hver én selvstendig HTML-fil. Åpne `index.html` i en nettleser.
- **Versjon 1** ble laget med Claude sin Design-artefakttype. `Main.dc.html` og `canvas.json` er kildefilene, men de trenger artefaktens kjøremiljø (`support.js`) og kan ikke åpnes direkte. Bruk lenken over for å se den.

## Hva endret seg

- **Versjon 1:** Printerhjelp som tillegg på butikksiden i Creative Arts sine farger (rød og hvit).
- **Versjon 2:** Feilsøking i steg (printer → symptom → dysesjekk → veiledning → løst eller send til Renate), booking og PDF-sak til Renate, Lena, modellvalg og Renate-visning. Juletema på butikksiden.
- **Versjon 3:** «Slik gjør du det» for hvert steg, grunnleggende spørsmål før symptomvalget, Renates fulle rengjøringsrekkefølge, advarsel før blekkbytte, påminnelse hver 7. eller 14. dag, bekreftet telefonnummer ved booking og en simulert vedlikeholdsapp (PWA) med push-varsel.

## Om promptene

Promptene for versjon 3 er skrevet om til en ryddig form som kan brukes om igjen, og følger samme arbeidsgang som versjonen ble laget etter. Promptene for versjon 1 og 2 er gjengitt ordrett fra claude.ai-chattene, med tidspunkt og vedlegg. Det er gjort tre unntak:

- Kundenavn er byttet ut med Kunde A–D, og IT-eksperten er ikke navngitt.
- Vedlegg med undersøkelsesdata, transkripsjoner og kundemeldinger er ikke tatt med.
- Byggeprompten til versjon 2 ble kjørt i en terminal mot Claude API og er ikke lagret. [`prompts/v2-byggeprompt.md`](prompts/v2-byggeprompt.md) er rekonstruert i samme form som byggeprompten for versjon 3.
