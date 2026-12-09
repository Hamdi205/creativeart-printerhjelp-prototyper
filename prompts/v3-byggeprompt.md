# Oppgave: Lag versjon 3 av Printerhjelp-prototypen

> Denne prompten ble skrevet av Claude i chatten «Prototype for Creative Arts-undersøkelse» 25. november 2026 (filen `prompt_prototype_v3.md`), som svar på prompt 5 i [`v3-prompts.md`](v3-prompts.md). Den er gjengitt i sin helhet. Bare kundenavnene i siste avsnitt er anonymisert.

## Kontekst
Du skal videreutvikle prototypen «Printerhjelp» for nettbutikken Creative Arts (creativeart.no), eid av Renate Olsen. Prototypen er et skoleprosjekt (IS-219, UiA, Gruppe 5). Den er et selvbetjent tillegg til nettbutikken der kunder kan feilsøke og vedlikeholde sublimeringsprintere (Epson EcoTank som er bygd om til sublimering) og sende saken videre til Renate når de står fast. Lena er Creative Arts sin KI-assistent og er simulert i prototypen.

Versjon 2 ligger i den eksisterende HTML-filen (prototype_v2.html eller tilsvarende). **Les den grundig før du begynner.**

## Viktige rammer
- **Ikke endre versjon 2.** Kopier den til en ny fil, `prototype_v3.html`, og gjør alle endringer der. Versjon 2 er den rapporten viser til.
- Det skal fortsatt være **én selvstendig HTML-fil** uten byggesteg. CSS og JS skal ligge i filen.
- Behold alt som fungerer i versjon 2:
  - Butikksiden med julevarer-tema og rød/hvit profil.
  - Den flytende røde knappen nede til høyre og sidepanelet.
  - Lena (simulert).
  - Symptomvalg med bilder.
  - Dysesjekk med eksempelbilder i tre nivåer.
  - Booking og PDF-sak til Renate.
  - Modellvalg med supportmerking.
  - Renate-visningen.
- Alt er fortsatt simulert. Ingenting lagres på en server, og ingenting sendes. Bruk `localStorage` bare til å huske avkrysninger og valg i den simulerte appen, og pakk all tilgang i try/catch.
- Språk: norsk bokmål og et enkelt, vennlig språk. Målgruppen er 45–70 år og ikke teknisk.
- Fagord må forklares første gang de brukes på hver skjerm. Eksempler: «hoderens (en skylling av dysene)», «dysesjekk (et lite testmønster som viser om alle dysene spruter blekk)».
- Mobilvennlig. Sidepanelet og den simulerte appen må fungere ned til 375 px bredde.

## Endringer – MÅ (gjør alle)

### 1. Vis hvordan hvert steg faktisk gjøres
Tre testkunder stoppet ved hoderens og dysesjekk fordi de ikke visste hvordan man gjør det.
- Hvert steg som krever en handling på printeren, skal ha en utvidbar «Slik gjør du det»-boks med to faner:
  - **På printeren:** hvilke knapper man trykker på i menyen på Epson EcoTank-printeren.
  - **Fra PC/Mac:** én kort beskrivelse for Windows og én for Mac.
- Bruk enkle illustrasjoner (SVG eller CSS) av knapper og menyvalg. Bruk tydelige plassholdere der det skal komme ekte bilder eller video fra Renate.

### 2. Start feilsøkingen med det grunnleggende
Før symptomvalget skal Lena stille to raske spørsmål:
1. «Har du brukt printeren minst én gang de siste 14 dagene?» (Ja / Nei / Vet ikke)
2. «Har du kjørt vedlikeholdsutskriften (testsiden) nylig?» (Ja / Nei / Hva er det?)

Hvis svaret er Nei, skal Lena først foreslå å kjøre en vedlikeholdsutskrift og dysesjekk, og forklare hvorfor. Deretter går kunden videre til symptomvalget som før.

### 3. Hele rengjøringsrekkefølgen
Rutinen for tette dyser skal følge Renates faktiske rekkefølge, som en tydelig trinnvis plan med fremdriftsmarkør:
1. Dysesjekk.
2. Vanlig hoderens (inntil 2 ganger), med ny dysesjekk etter hver.
3. Hvis det fortsatt er hull: **dyprens** (en kraftigere rens som bruker mer blekk).
4. **Vent et døgn.** Vis en tydelig «Pause i 24 timer»-skjerm med en «Minn meg på det i morgen»-knapp (simulert).
5. Print noen hele A4-ark med rene farger (cyan, magenta, gul, svart) for å skylle systemet.
6. Ny dysesjekk. Hvis den fortsatt ikke er bra: send saken til Renate.

### 4. Blekkbytte: advarsel og forutsetninger
- **Helt øverst** i blekkbytte-fanen, før steg 1, skal det stå en gul advarselsboks: «⚠️ Bestill blekkbytte-pakken FØR du starter. Ikke tøm tanken før du har nytt blekk klart.» Legg til en knapp «Se blekkbytte-pakken» som lenker til en (simulert) produktside i butikken.
- Legg inn en kort «Dette trenger du»-liste før stegene: blekkbytte-pakke, rensevæske, sprøyte og hansker, papir og tørkepapir. Forklar hvor rensevæsken får man tak i (i pakken eller som eget produkt i butikken).
- Steg 2 «Tøm tanken» skal ikke forutsette at kunden har startpakken. Legg til en hjelpetekst: «Mangler du utstyret fra startpakken? Det følger med blekkbytte-pakken.»

### 5. Velg hvor ofte påminnelsen kommer
Kunden skal kunne velge **hver 7. dag** eller **hver 14. dag**. 14 dager er standard. Valget skal vises tydelig både i Printerhjelp og i den simulerte appen (se punkt 10).

### 6. Gjør tydelig hvordan påminnelsen kommer
Det skal stå klart at påminnelsen kommer som **varsel på mobilen fra Vedlikehold-appen**, og at kunden bare får **én SMS** med lenke for å installere appen. Fjern eller tone ned valget mellom SMS og e-post.

### 7. Kontaktinformasjon ved booking
Når kunden booker tid med Renate, skal løsningen vise og be kunden **bekrefte telefonnummer** (forhåndsutfylt fra kunderegisteret, men redigerbart). Den skal også la kunden velge om Renate skal **ringe eller sende melding**. Bekreftelsen skal oppsummere tid, kanal og nummer.

### 8. Enklere språk overalt
Gå gjennom alle tekster. Korte setninger og ett budskap per boks. Fagord må forklares første gang de brukes på hver skjerm.

### 9. Bare støttede printere
Behold modellvalget fra versjon 2: Epson EcoTank er støttet, og Sawgrass og Epson WorkForce henvises til forhandleren.

## Endringer – Vedlikehold blir en app (PWA-simulering)

### 10. Vedlikehold-fanen i Printerhjelp blir en installasjonsguide
Erstatt innholdet i Vedlikehold-fanen med en visuell guide som viser hvordan kunden får vedlikeholdsappen på mobilen:
- **Overskrift:** «Få påminnelse på mobilen – så slipper du å huske det selv».
- **Kort forklaring:** Printeren bør brukes jevnlig, ellers tørker blekket i dysene. Appen minner deg på det.
- **Steg-for-steg** med en tegnet telefon (CSS eller SVG) for hvert steg, og egne faner for **iPhone** og **Android**:
  1. Skann QR-koden på printeren eller trykk på lenken i SMS-en.
  2. iPhone: trykk på Del-knappen (□↑) og deretter «Legg til på Hjem-skjerm». Android: trykk på ⋮ og deretter «Installer app».
  3. Åpne appen fra Hjem-skjermen og trykk «Tillat varsler».
  4. Velg hver 7. eller hver 14. dag.
- **Knapper:** «Send meg lenken på SMS» (simulert, viser en bekreftelse) og «Se hvordan appen ser ut», som åpner simuleringen i punkt 11.

### 11. Simulert vedlikeholdsapp i en telefonramme
Lag et modalvindu eller en egen visning med en realistisk telefonramme (omtrent 390×844, avrundede hjørner, statuslinje med klokkeslett).

**Skjerm 1 – Hjem-skjerm:**
- Noen generiske app-ikoner og ikonet **«CA Vedlikehold»** (rødt med printersymbol).
- Når kunden trykker på ikonet, åpnes appen med en kort oppstartsskjerm.

**Skjerm 2 – Appen**, med fanemeny nederst:
- **Rutine:** «Neste vedlikehold: [dato]», dagens oppgave (print testside og dysesjekk), stor knapp «Jeg har gjort det i dag ✓», og en nedtelling til neste gang.
- **Logg:** kalender eller rutenett med avkryssede dager og en teller for antall ganger på rad (lagret i `localStorage`).
- **Sjekkliste:** faste punkter som kan krysses av. Ta med blant annet:
  - Kjør testside.
  - Sjekk blekknivå.
  - Tørk av rundt printhodet ved behov.
  - Hold blekkflasker unna direkte sollys.
  - Blekket holder 12–18 måneder, så sjekk datoen.
- **Hjelp:** «Noe er galt med printen?» med knapp som åpner Printerhjelp, og «Kontakt Renate».
- **Innstillinger** (tannhjul øverst): velg 7 eller 14 dager, slå varsler av eller på, og velg tidspunkt for varselet.

**Simulert push-varsel:**
- En knapp utenfor telefonen: «▶ Simuler varsel».
- Når den trykkes, låses telefonen (låseskjerm med klokke), og et varsel glir ned: **«CA Vedlikehold · Tid for vedlikehold 🖨️ Print en testside i dag så holder dysene seg åpne.»**
- Når kunden trykker på varselet, åpnes appen direkte på Rutine-fanen.

**Teknisk forklaring for rapporten:**
Legg til en liten «Hvordan virker dette?»-boks utenfor telefonen. Den skal forklare kort at en ekte versjon er en **PWA** (nettside med manifest som kan installeres på Hjem-skjermen). PWA-en kan sende push-varsler med Web Push og VAPID-nøkler. Den virker på både iPhone (iOS 16.4 og nyere) og Android uten egne apper, og den koster ingenting per varsel, i motsetning til SMS.

### 12. Små tillegg (BØR)
- Ny guide i Feilsøking: **«Bytt blekkpute»**, med plassholdere for Renates bilder og video og en tydelig anbefaling om å booke Renate hvis man er usikker.
- Sjekklisten skal inneholde «Hold blekkflasker unna direkte sollys» (se punkt 11).
- I Renate-visningen: en ny fane **«Last opp dokument»** som viser simulert at Renate laster opp et eksisterende dokument (PDF eller Word). Lena gjør det om til en guide med tittel, problem og steg, og Renate kan rette den før publisering. Dette skal bare være visuelt og simulert.

## Kvalitetskrav og sjekk før du er ferdig
- Åpne filen i en nettleser (eller med Playwright) og klikk gjennom alle flytene:
  - Grunnleggende spørsmål → symptom → rengjøringsrekkefølgen → send til Renate med bekreftet telefonnummer.
  - Blekkbytte med advarselen øverst.
  - Vedlikehold-guiden → «Se hvordan appen ser ut» → Hjem-skjerm → appen → alle fanene → «Simuler varsel» → trykk på varselet.
  - Velg 7 og 14 dager og sjekk at valget vises begge steder.
- Ingen feil i konsollen.
- Sjekk at alt fungerer på 375 px og 1440 px bredde.
- Sjekk at all tekst er på norsk og uten fagord som ikke er forklart.
- Lag til slutt en kort endringslogg (`ENDRINGER_v3.md`). Den skal ha én linje per endring og si hvilken tilbakemelding endringen svarer på:
  - Kunde A og B.
  - Kunde C og D (to nye kunder).
  - Renate.
  - IT-eksperten.
