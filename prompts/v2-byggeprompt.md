# Oppgave: Lag versjon 2 av Printerhjelp-prototypen

> Den opprinnelige prompten for versjon 2 ble kjørt i en terminal mot Claude API og er ikke lagret. Denne prompten er rekonstruert i etterkant, i samme form som [byggeprompten for versjon 3](v3-byggeprompt.md). Den bygger på versjon 1, tilbakemeldingene fra testrunde 1 og versjon 2 slik den faktisk ble laget.

## Kontekst
Du skal videreutvikle prototypen «Printerhjelp» for nettbutikken Creative Arts (creativeart.no), eid av Renate Olsen. Prototypen er et skoleprosjekt (IS-219, UiA, Gruppe 5). Den er et selvbetjent tillegg til nettbutikken der kunder kan feilsøke og vedlikeholde sublimeringsprintere (Epson EcoTank som er bygd om til sublimering) og sende saken videre til Renate når de står fast.

Versjon 1 ble testet av Kunde A og B, IT-eksperten og Renate. Versjon 2 skal svare på tilbakemeldingene fra den runden. **Les versjon 1 grundig før du begynner.**

## Viktige rammer
- **Ikke endre versjon 1.** Lag en ny fil, `prototype_v2.html`. Versjon 1 er den rapporten viser til.
- Det skal være **én selvstendig HTML-fil** uten byggesteg. CSS og JS skal ligge i filen.
- Printerhjelp er et **tillegg** til nettbutikken og skal ikke ta over siden. Butikksiden skal se ut som creativeart.no i rød og hvit profil, med Printerhjelp tilgjengelig fra en flytende rød knapp nede til høyre som åpner et sidepanel.
- Alt er simulert. Ingenting lagres på en server, og ingenting sendes.
- Språk: norsk bokmål og et enkelt, vennlig språk. Målgruppen er 45–70 år og ikke teknisk. Fagord forklares første gang de brukes, for eksempel «dyser (de bittesmå hullene blekket kommer ut av)».
- Mobilvennlig. Sidepanelet må fungere ned til 375 px bredde.
- Universell utforming: synlig fokus, tastaturnavigasjon og `aria`-merking på faner og knapper.

## Endringer – MÅ (gjør alle)

### 1. Sidepanel med tre faner
Sidepanelet skal ha tre faner: **Feilsøking**, **Vedlikehold** og **Blekkbytte**.

### 2. Velg printer først, med supportmerking
Feilsøkingen starter med «Hvilken printer har du?»:
- **Epson EcoTank** (konvertert sublimeringsprinter): merket «Renate gir support».
- **Epson WorkForce** og **Sawgrass (SG500 / SG1000)**: merket «Support hos forhandler». Kunden får beskjed om at Renate ikke gir support på denne printeren, kan fortsatt se generelle tips, og kan få en PDF av saken å sende til forhandleren.
- **Vet ikke**: åpner en kort guide, «Slik finner du printermodellen».
- Kommer kunden via **QR-koden på printeren**, er modellen allerede valgt (simulert med en egen knapp i demoen).

### 3. Symptomvalg med bilder
«Hva ser du på printen? Velg bildet som ligner mest. Det går helt fint å gjette.» Vis tegnede eksempelprinter for hvert symptom, blant annet striper, svake farger, gul skygge og feil farger.

### 4. Dysesjekk som kunden sammenligner med
Forklar hva en dysesjekk er (et lite testmønster printeren lager selv). Vis eksempelbilder i tre nivåer, fra fint til mange hull, så kunden kan velge det som ligner.

### 5. Veiledning steg for steg
For hvert symptom: sannsynlig årsak, og deretter ett steg om gangen med tittel, kort tekst, hvorfor steget hjelper og en plassholder for bilde eller video fra Renate («Bilde · [Legg til bilde eller video]»). Ikke mer enn to hoderens på rad. Hvert steg avsluttes med «Løst» eller «Fortsatt problem». Når alle tips er prøvd, tar ikke Lena flere runder, men sender kunden videre til Renate.

### 6. Lena som KI-assistent (simulert)
- Lena er Creative Arts sin KI-assistent og skal kunne åpnes fra sidepanelet med «Har du et eget spørsmål? Spør Lena →».
- Lena svarer ut fra det kunden har valgt (printer, symptom, dysesjekk og steg som er prøvd), og kjenner igjen vanlige ord i fritekst, som «striper», «blek» eller «Sawgrass».
- Lena lager en kort **oppsummering** av saken før den sendes til Renate.
- En liten velkomstmelding fra Lena på butikksiden som kan lukkes.

### 7. Send saken til Renate med booking og PDF
- Kunden velger en ledig tid hos Renate.
- Saken får et saksnummer (for eksempel `CA-2611-1234`) og vises som en **PDF-sak** med printer, symptom, dysesjekk og steg som er prøvd, så kunden slipper å forklare alt på nytt.
- Bekreftelsen sier at Renate har fått saken og at bekreftelse sendes på e-post. Kunden skal kunne booke om.

### 8. Vedlikehold
Fanen Vedlikehold skal ha:
- **Rutinen hver 14. dag**, med en logg over dager printeren er brukt.
- **Påminnelse** som kunden kan slå på.
- **Sjekkliste før sesongstart.**

### 9. Blekkbytte
Fanen Blekkbytte skal ha:
- **«Hvor gammelt er blekket ditt?»** Blekket holder 12–18 måneder. Kunden får et konkret råd ut fra alderen.
- **Guide: tømme og fylle**, steg for steg. Følg mengden Renate anbefaler for modellen.

### 10. Renate-visning (demo)
En egen visning for Renate, åpnet fra demoknappene, med tre faner:
- **Bookede saker:** oversikt over saker med saksnummer og tid.
- **Rediger guider:** Renate kan se og rette stegene i guidene.
- **Lena-kunnskap:** Renate kan legge til spørsmål og svar som Lena bruker, og se spørsmål Lena ikke kunne svare på.

## Kvalitetskrav og sjekk før du er ferdig
- Åpne filen i en nettleser (eller med Playwright) og klikk gjennom alle flytene:
  - Velg printer → symptom → dysesjekk → steg → «Løst».
  - Velg printer → symptom → dysesjekk → steg → «Fortsatt problem» → book Renate → PDF-sak.
  - Ustøttet printer (Sawgrass eller WorkForce) → generelle tips → PDF til forhandler.
  - «Vet ikke» → «Slik finner du printermodellen».
  - Vedlikehold og Blekkbytte.
  - Lena med fritekst og oppsummering.
  - Renate-visningen med alle tre fanene.
- Ingen feil i konsollen.
- Sjekk at alt fungerer på 375 px og 1440 px bredde.
- Sjekk at all tekst er på norsk og uten fagord som ikke er forklart.
- Skriv filen i flere deler direkte til disk hvis den blir stor, så den ikke kuttes av token-grensen.
