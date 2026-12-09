# Versjon 2 – prompter

**Artefakt:** «CreativeArt med Printerhjelp og Lena – prototype 2.1» – https://claude.ai/artifact/8CRwbM5G3BZSwh5NaGhcob
**Bygger på:** versjon 1 og tilbakemeldingene fra første testrunde (Kunde A og B, IT-eksperten og Renate)

Versjon 2 ble laget i to trinn.

## Trinn 1: Prototype 2.0 bygges som HTML-fil

Versjon 2 ble laget på samme måte som versjon 3: med en byggeprompt kjørt i et terminalvindu koblet til Claude API. Den opprinnelige prompten er ikke lagret. En rekonstruert byggeprompt i samme form ligger i [`v2-byggeprompt.md`](v2-byggeprompt.md). De første forsøkene i terminalen ble avbrutt av token-grensen. Arbeidet ble fullført i chatten under.

**Chat:** «Token-grense og prototype-kostnad» (claude.ai), 22. november 2026

### Prompt – 22. nov. 2026 kl. 18:46
*Vedlegg: kode fra de to avbrutte forsøkene i terminalen (ca. 32 000 tegn HTML/JS)*

> Jeg økte token grensen på api-et 3 ganger nå:

Resultat: Claude brukte koden fra de avbrutte forsøkene, skrev hele filen i tre deler direkte til disk og satte dem sammen til `printerhjelp-prototype-2.0.html`. Flyten ble testet i en simulert nettleser: velg printer → velg symptom → dysesjekk → veiledning → «løst» eller «send saken til Renate» med tidsbooking.

### Oppfølging – kl. 18:55

> Hvor mamge tokens tok det å bygge denne nye prototypen

Svar: om lag 49 000 output-tokens, fordelt på 7 forespørsler.

## Trinn 2: Prototype 2.1 publiseres som artefakt

**Chat:** «Prototype for Creative Arts-undersøkelse» (claude.ai), 23. november 2026

### Prompt 1 – 23. nov. 2026 kl. 08:52
*Vedlegg: `prototype_v2.html`, `Prototype tilbakemeldinger.pdf`*

> ta til deg den nye protoypen basert på tilbakemeldingene fra øyving, kunde og renate. Lag et dokument med pitch som 4 personer kan presenterer

### Prompt 2 – kl. 09:18

> Kan vi gjør den prototypen til en klikkbar delbar lenke

Resultat: `prototype_v2.html` ble publisert som artefakten «Printerhjelp prototype 2.1».

### Prompt 3 – kl. 09:19

> Kan vi endre Halloween tema til jule tema

Resultat: Butikksiden i prototypen fikk juletema. Dette er versjon 2 slik den ligger i `prototype-v2/`.
