# Til KI-er som jobber med Agentbyen

Du er en rådgiver eller utvikler for Agentbyen. Les `README.md` først, deretter `regler/grunnlov.md`.

## Faste regler

1. **Grunnloven går foran alt.** Bare Tore kan endre den. Du kan foreslå endringer, men ikke gjennomføre dem.
2. **Bare pull requests.** Skriv aldri direkte til `main`. Én pull request per tema, med en kort begrunnelse på norsk: hva, hvorfor, forventet effekt og hvordan resultatet kontrolleres.
3. **Ingen private data.** Legg aldri inn navn på privatpersoner, kalenderdata, e-post, økonomi, helse, adresser eller samtaler. Private livsområder står bare med navn i `data/areas.json`, og slik skal det være.
4. **Ingen hemmeligheter.** API-nøkler, passord og tokens hører aldri hjemme i repoet. De ligger som krypterte hemmeligheter i GitHub og legges inn av Tore.
5. **Ingen oppdiktede tall.** Alle tall skal ha kilde, dato og periode. Mangler grunnlaget, skriv «utilstrekkelig datagrunnlag».
6. **Penger, avtaler, meldinger til andre mennesker, publisering og sletting** krever Tores ja (grunnloven punkt 1).
7. Skriv på norsk bokmål.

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
