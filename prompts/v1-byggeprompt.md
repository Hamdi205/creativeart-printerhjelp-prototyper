# Oppgave: Lag versjon 1 av Printerhjelp-prototypen

> Versjon 1 ble laget direkte i Claude og hadde ingen egen byggeprompt. Denne prompten er rekonstruert i etterkant, i samme form som byggepromptene for [versjon 2](v2-byggeprompt.md) og [versjon 3](v3-byggeprompt.md). Den bygger på undersøkelsene og versjon 1 slik den faktisk ble laget.

## Kontekst
Creative Arts (creativeart.no) er en nettbutikk for hobbyentusiaster, eid av Renate. Butikken selger blant annet sublimeringsprintere (Epson EcoTank som er bygd om til sublimering), blekk, vinyl og varmepresser. Prototypen er et skoleprosjekt (IS-219, UiA, Gruppe 5).

Undersøkelsene våre (intervjuer, persona, fiskebeinsdiagram, empatikart og verdiforslagskart) viser dette:
- Kundene får striper og feil farger på printen, oftest fordi printeren har stått ubrukt og dysene har tettet seg.
- Kundene vet ikke hva de skal gjøre, og kontakter Renate direkte. Hun bruker mye tid på én-til-én-hjelp med de samme problemene.
- Blekkleverandøren er lagt ned. Rundt 200 printere må tømmes og fylles med nytt blekk før julemarkedene.
- Målgruppen er 45–70 år og ikke teknisk.

Målet er færre printere som tetter seg, kunder som klarer mer selv, og mindre én-til-én-tid for Renate.

**Vedlegg:** presentasjonen og rapporten fra undersøkelsene. Les dem før du begynner.

## Viktige rammer
- Printerhjelp er et **tillegg** til nettbutikken og skal ikke ta over siden. Lag en kopi av en kategoriside på creativeart.no (for eksempel https://creativeart.no/collections/halloween) med meny, produktrutenett og bunntekst, og legg Printerhjelp oppå.
- Bruk butikkens faste profil: **rød og hvit**. Ikke bruk et sesongtema som hovedprofil.
- Prototypen skal være **interaktiv** og føles som en ekte tjeneste. Alt er simulert. Ingenting lagres på en server, og ingenting sendes.
- Språk: norsk bokmål og et enkelt, vennlig språk. Fagord forklares første gang de brukes, for eksempel «dysesjekk (et lite testmønster printeren lager selv)».
- Merk tydelig at dette er en prototype, med et smalt bånd øverst: «Prototype · IS-219 Gruppe 5 · Printerhjelp som tillegg til CreativeArt.no».
- Universell utforming: synlig fokus, god kontrast og knapper som kan brukes med tastatur.

## Innhold – MÅ (gjør alle)

### 1. Inngang fra butikken
- Et banner på kategorisiden: «Stripete eller feil farger på printen? Fiks det selv med Printerhjelp – Renate er der hvis du står fast.» og en knapp «Åpne Printerhjelp».
- Printerhjelp åpnes som et panel med tre faner: **Feilsøking**, **Vedlikehold** og **Blekkbytte**.
- Øverst i panelet: en nedtelling til julemarkedene og en påminnelse om blekkbytte før sesongen.

### 2. Feilsøking steg for steg
Vis en fremdriftsmarkør gjennom hele flyten, og en knapp «Start på nytt».
1. **Hvilken printer har du?** Modellen står på klistremerket med QR-koden på printeren.
2. **Hva ser du på printen?** Kunden velger det tegnede eksempelet som ligner mest (for eksempel striper, svake farger, feil farger). Ta med «Noe annet? Send til Renate».
3. **Ta en dysesjekk og sammenlign.** Vis eksempelmønstre fra fint til mange hull. Ta med «Vet du ikke hvordan?» med en plassholder for video fra Renate.
4. **Sannsynlig årsak** og deretter ett steg om gangen («Steg 1 av 3»), med plassholder for bilde og kort video fra Renate. Etter hvert steg: «Løste det seg?» med «Ja, det løste seg!», neste steg, eller «Send til Renate nå».

### 3. Når det løser seg
Vis «Printeren er klar! Godt jobbet – du fikset det selv.» Si at løsningen er lagret, så Renate kan gjøre guiden bedre. Tilby påminnelse hver 14. dag og en knapp tilbake til butikken.

### 4. Når kunden står fast: send saken til Renate
- «Renate tar over herfra. Saken er ferdig utfylt – du slipper å forklare alt på nytt.»
- Vis saken med saksnummer (for eksempel `CA-2611-0147`): printer, symptom, dysesjekk og stegene som er prøvd, med resultat.
- Kunden velger en tid og trykker «Send saken og book tid». Bekreftelsen sier at Renate har fått saken som PDF og tar kontakt på tiden kunden valgte.

### 5. Vedlikehold
- **Rutinen hver 14. dag:** slå på printeren og print en dysesjekk, print et testark med alle farger hvis linjene er hele, og kjør én hoderens hvis det er hull. Kunden krysser av i en logg og ser hvor mange ganger på rad.
- **Påminnelse:** kunden velger kanal (SMS eller e-post), slår påminnelsen på og ser når neste varsel kommer.

### 6. Blekkbytte
- **Sjekkliste før sesongstart**, med fremdrift («3 av 6 klart»). Forklar hvorfor: den gamle blekkleverandøren er lagt ned, og alle må over på nytt blekk før julemarkedene.
- **Hvor gammelt er blekket ditt?** Blekket holder 12–18 måneder. Kunden velger alder og får et konkret råd.
- **Guide: tømme og fylle**, steg for steg med avkrysning, og et produktkort for nytt sublimeringsblekk med fire farger.
- **Renate er fortsatt i ryggen:** booking av tid direkte, med et valgfritt felt for kort beskrivelse og bekreftelse på e-post. Anbefal å starte i Feilsøking først, så Renate får en ferdig sak.

## Kvalitetskrav og sjekk før du er ferdig
- Klikk gjennom alle flytene:
  - Banner → Printerhjelp → printer → symptom → dysesjekk → steg → «Ja, det løste seg!».
  - Samme flyt → «Send til Renate nå» → velg tid → bekreftelse.
  - Vedlikehold: kryss av i loggen og slå på påminnelse.
  - Blekkbytte: sjekkliste, blekkalder, tømme og fylle, og booking.
- Ingen feil i konsollen.
- Sjekk at alt fungerer på mobil og på stor skjerm.
- Sjekk at butikksiden fortsatt ser ut som creativeart.no, og at Printerhjelp ligger oppå den.
