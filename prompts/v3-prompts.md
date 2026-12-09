# Versjon 3 – prompter

**Chat:** «Prototype for Creative Arts-undersøkelse» (claude.ai), 25. november 2026
**Artefakt:** «Printerhjelp prototype 3» – https://claude.ai/artifact/6FNKbXhvuoahz2XHAR11du
**Bygger på:** versjon 2 og tilbakemeldingene fra andre testrunde (Kunde C og D og IT-eksperten)

Promptene står slik de ble skrevet, i rekkefølge. Kundenavn er byttet ut med Kunde A–D, og IT-eksperten er ikke navngitt.

---

### Prompt 1 – 25. nov. 2026 kl. 01:18
*Vedlegg: `transkripsjon.txt` (transkripsjon av møtet med IT-eksperten, ikke tatt med her)*

> Jeg har fått noen tilbakemeldingen på prototypen fra den IT eksperten. Hadde et møtet med han, recorda det og her er transkribasjoenn av det møtete. Trekke frem det som er relatert til prototypen. ikke gjør endirnger på protottypen men bare trekk frem

### Prompt 2 – kl. 01:32
*Vedlegg: tre skjermbilder av meldinger fra kunde 2 (ikke tatt med her)*

> Der du skrev at [IT-eksperten] snakket om en kunde som ønsket å ha en varsling hver uke istedet det kom faktisk fra meg fordi jeg fikk også denne tilbakemeldingen av to kunder.
> Kunde 1:
> Hei! Da har jeg sett og gått gjennom prototypen.
> 1: Det første som slo meg var at det var lett å forstå og veldig oversiktelig👍
> 2: Brukervennlig
> 3: Stoppet opp da det ble snakk om å ta hode og dyserens. Lurte veldig på hvor forklaringen på dette var. Altså hvordan man utfører de ulike testene. Men jeg forsto etterhvert at dette kommer senere
> 4: Ville absolutt ha brukt dette først i stedenfor å kontakte Renate. Ville måtte kontakte Renate om problemer utover det programmet ikke kan hjelpe med.
> 5: Ikke ved første øyekast. Evt.endringer vil kanskje dukke opp når man begynner å gå i gang med progr.
> 6: Kan ikke umiddelbart se hvilke ting å legge til eller å endre på.
> 7: Jeg vil absolutt bruke løsningen ved behov🙂
>
> kunde 2:
> #Legger ved bilder av hva henne skrev til meg på meldinger

### Prompt 3 – kl. 01:38

> Uten å gjøre en forbedring nå og lage artefact. Hva MÅ endrer på / forbedres?

Resultat: Claude listet opp det som måtte endres: forklare hvordan hvert steg gjøres, starte med grunnleggende spørsmål, hele rengjøringsrekkefølgen, advarsel om blekkbytte-pakken, valg av hvor ofte påminnelsen kommer, bekreftelse av telefonnummer ved booking og enklere språk.

### Prompt 4 – kl. 01:42

> hadde det vært mulig å simulere hvordan PWA skulle sett ut å? For vedliholdens skyld. også kunne vedligeholdsfanen her heller være en visualiserende guide om hvordan man bruker vedlikeholds PWA så man kan få varsler på mobilen for å opprettholde en vedlikehodl rutine

### Prompt 5 – kl. 01:49

> Jeg at teminal vindu åpent med vitualmiljø satt opp koblet til et claude API. det var den som lagde prototype 2 som vi har i dag og jeg vil du skla lage en prompt om hvordan den skal lage en ny versjon nå med alle disse forbedringene vi har snakket om slik at det får visjonene vår i livet

Resultat: Claude skrev byggeprompten for versjon 3. Den står i sin helhet i [`v3-byggeprompt.md`](v3-byggeprompt.md).

### Prompt 6 – kl. 09:07
*Vedlegg: innlimt tekst (ca. 6 900 tegn, ikke tatt med her)*

> Kan du gjøre dette om til en artefact:

### Prompt 7 – kl. 09:44

> du vet hva som. vi ønsker å endre så lag en ny prototype uten at vi mister gamle for dokumentasjonsgrunner

Resultat: Claude bygde versjon 3 ut fra versjon 2 og byggeprompten, og publiserte den som en ny artefakt, «Printerhjelp prototype 3», uten å endre versjon 2. Dette er filen i `prototype-v3/`.
