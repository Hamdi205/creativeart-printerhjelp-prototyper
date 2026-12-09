# Versjon 3 – prompter

**Artefakt:** «Printerhjelp prototype 3» – https://claude.ai/artifact/6FNKbXhvuoahz2XHAR11du
**Bygger på:** versjon 2 og tilbakemeldingene fra andre testrunde (Kunde C og D og IT-eksperten)

Promptene under er skrevet om til en ryddig form som kan brukes om igjen. De følger samme arbeidsgang som versjon 3 ble laget etter: samle tilbakemeldinger, prioritere, skrive en byggeprompt og bygge en ny versjon uten å røre den gamle. Skriv inn det som står i `[hakeparenteser]`.

---

## Steg 1 – Bruk notatene fra kundene og eksepertmøtet og trekk hvordan konkret løse dette 
'''

Her har jeg vedlagt notatene som inneholder tilbakemeldingene. Bruk tilbakemeldingene til å bygge på artefacte

'''


## Steg 2 – Prioriter det som må endres

```
Ut fra den samlede oversikten: hva MÅ endres i versjon 3, og hva BØR endres hvis det er tid?

- Ikke bygg noe ennå. Jeg vil se prioriteringen først.
- Sorter MÅ-punktene etter hvor mye de hindrer kunden i å fullføre en oppgave.
- For hvert punkt: hva problemet er, hvem som påpekte det, og en kort beskrivelse av løsningen.
- Ta bare med endringer som kommer fra tilbakemeldingene. Ikke legg til egne ideer uten å merke dem.
```

## Steg 3 – Utforsk vedlikehold som app (PWA)

```
IT-eksperten foreslo at vedlikeholdspåminnelsen kan komme som varsel fra en app (PWA) i stedet for SMS eller e-post.

Vurder hvordan dette kan vises i prototypen:
1. Vedlikehold-fanen blir en visuell steg-for-steg-guide for å installere appen på mobilen, med egne faner for iPhone og Android.
2. En simulert app i en telefonramme som viser hjem-skjermen, selve appen (rutine, logg, sjekkliste, hjelp og innstillinger) og et simulert push-varsel.
3. En kort, ikke-teknisk forklaring av hvordan en ekte PWA med push-varsler virker, og hva det koster sammenlignet med SMS.

Svar med en kort plan og hva som er realistisk å simulere i én HTML-fil. Ikke bygg ennå.
```

## Steg 4 – Skriv byggeprompten

```
Skriv en komplett byggeprompt for en kodeagent som skal lage versjon 3. Agenten har tilgang til filen med versjon 2, men ikke til denne samtalen.

Prompten må inneholde:
- Kontekst: hva Printerhjelp er, hvem målgruppen er (45–70 år, ikke tekniske) og hva versjon 2 inneholder.
- Rammer: ikke endre versjon 2, lag en ny fil, én selvstendig HTML-fil, alt simulert, norsk bokmål, enkelt språk, mobilvennlig ned til 375 px.
- Alle MÅ- og BØR-punktene fra steg 3 og PWA-planen fra steg 4, nummerert og konkrete nok til at agenten ikke må gjette.
- En sjekkliste agenten skal kjøre før den er ferdig: flytene den skal klikke gjennom, ingen feil i konsollen, og test på 375 px og 1440 px.
- En endringslogg der hver endring knyttes til tilbakemeldingen den svarer på.

Lagre prompten som en egen fil.
```

Resultatet ligger i [`v3-byggeprompt.md`](v3-byggeprompt.md).

## Steg 5 – Bygg versjon 3

```
Bygg versjon 3 av prototypen etter byggeprompten.

- Publiser den som en ny artefakt. Versjon 2 skal ikke endres, fordi rapporten viser til den.
- Gå gjennom sjekklisten i byggeprompten før du sier at du er ferdig.
- Gi meg til slutt en kort oversikt over hva som er endret, og om noe i byggeprompten ikke ble gjort.
```
