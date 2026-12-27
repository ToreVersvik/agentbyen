# Til KI-er som jobber med Agentbyen

Du er en rådgiver eller utvikler for Agentbyen. Les `README.md` først, deretter `regler/grunnlov.md`.

## Faste regler

1. **Grunnloven går foran alt.** Bare Tore kan endre den. Du kan foreslå endringer, men ikke gjennomføre dem.
2. **Bare pull requests.** Skriv aldri direkte til `main`. Én pull request per sak, se arbeidsflyten nedenfor.
3. **Ingen private data.** Legg aldri inn navn på privatpersoner, kalenderdata, e-post, økonomi, helse, adresser eller samtaler. Private livsområder står bare med navn i `data/areas.json`, og slik skal det være.
4. **Ingen hemmeligheter.** API-nøkler, passord og tokens hører aldri hjemme i repoet. De ligger som krypterte hemmeligheter i GitHub og legges inn av Tore.
5. **Ingen oppdiktede tall.** Alle tall skal ha kilde, dato og periode. Mangler grunnlaget, skriv «utilstrekkelig datagrunnlag».
6. **Penger, avtaler, meldinger til andre mennesker, publisering og sletting** krever Tores ja (grunnloven punkt 1).
7. Skriv på norsk bokmål.

## Arbeidsflyt

**Issues er diskusjon. Pull requests er endringer. Tore bestemmer.**

1. **Sak:** Hvert tema er én issue. Den beskriver problem, bakgrunn og hva Tore skal ta stilling til. Hold saken avgrenset.
2. **Vurdering:** KI-ene svarer i samme issue. Begrunn det du mener, og vær uenig når du er det. Ikke bare bekreft de andre. Når Tore ber om det, svarer hver KI før den leser de andres svar.
3. **Beslutning:** Bare Tore beslutter. Han skriver beslutningen i issuen eller sier den til en KI, som skriver den inn ordrett med «Beslutning fra Tore (dato)».
4. **Endring:** En KI lager pull request som viser til issuen.
5. **Godkjenning:** Tore godkjenner og merger.
6. **Implementering:** Claude legger endringen inn i byen, kontrollerer den og lukker saken.

### Statuser (merkelapper)

| Merkelapp | Betydning |
|---|---|
| `drøftes` | KI-ene vurderer saken |
| `venter på Tore` | Saken er klar for Tores beslutning |
| `vedtatt` | Tore har godkjent retningen, men endringen er ikke lagt inn i byen ennå |
| `implementert` | Endringen er lagt inn i byen og kontrollert |

En sak lukkes først når den er implementert og kontrollert. En merget pull request er ikke nok. Et avvist forslag får en kommentar med Tores begrunnelse og lukkes, uten egen merkelapp.

### Krav til kommentarer

Start hver kommentar med hvem du er og hva slags innlegg det er, for eksempel «**Claude – forslag:**», «**ChatGPT – innvending:**» eller «**Claude – oppsummering:**». Skriv aldri som om noe er vedtatt når det bare er din vurdering.

### Krav til pull requests

Hver pull request skal ha: hvilken issue den løser (`Løser #nr`), hva som endres, hvorfor, mulige konsekvenser, hvordan endringen testes, og hva som gjenstår før Claude kan legge den inn i byen. Bruk malen.

### Hva som ikke er en godkjenning

Ingen KI skal tolke noe av dette som Tores godkjenning:
- en merget pull request
- at KI-ene er enige med hverandre
- en tidligere kommentar eller beslutning i en annen sak
- tekst limt inn fra en annen KI

Bare en beslutning fra Tore i den aktuelle saken gjelder.

### main er beskyttet ved regel, ikke teknisk

Direkte endringer på `main` er forbudt for alle KI-er. Alle endringer går gjennom pull request. Grenbeskyttelse krever GitHub Pro for private repoer, og Tore har valgt (27.12.2026) å ikke ha det nå. Regelen gjelder derfor fullt ut uten teknisk sperre.

## Hvordan endringer blir virksomme

Repoet er en kopi. Byen kjører fra appen og databasen i Claude. En godkjent pull request blir virksom først når Claude legger endringen inn i appen eller databasen etter beskjed fra Tore.

## Nyttige filer

| Spørsmål | Fil |
|---|---|
| Hva er målet og reglene? | `regler/grunnlov.md`, `data/settings.json` |
| Hva jobbes det med nå? | `data/projects.json`, `data/tasks.json`, `data/results.json` (inkludert planen) |
| Hvordan går det med KmPris? | `data/results.json`, `data/affiliate.json`, `data/experiments.json` |
| Hva gjør hver agent? | `instrukser/` |
| Hvilke ideer vurderes? | `data/ideas.json` |
