# Erfaringsbank

Korte erfaringer fra arbeidet i Agentbyen: hva som ble prøvd, hva som skjedde, og hva vi lærte. Les den når du jobber med et beslektet tema, så forbedringene bygger på hverandre i stedet for å starte på nytt. Opprettet etter #7.

## Slik skriver du en linje

- **Dato** for når erfaringen ble gjort.
- **Observasjon:** hva som ble prøvd og hva som skjedde.
- **Type:** *dokumentert* (målt eller kontrollert, med kilde) eller *hypotese* (en tolkning som ikke er bevist ennå).
- **Kilde:** fil, sak, pull request eller logg-id.

Ingen private data og ingen tall uten kilde, dato og periode (AGENTS.md). Erfaringer slettes ikke. Viser en erfaring seg å være feil, skriver du en ny linje som sier det.

## KmPris

| Dato | Observasjon | Type | Kilde |
|---|---|---|---|
| 2026-12-20 | Forsiden uten JavaScript ga 451 ord lesbar tekst, mot 8 før. Ny side `/rangering/` kom samtidig. Det er et teknisk faktum, ikke bevis for bedre rangering eller mer trafikk. | dokumentert | `data/results.json`, planpunkt 1 (PR #9 i kmpris) |
| 2026-12-19 | Siste 28 dager til 19.12: 327 visninger og 2 klikk fra Google. Mest klikket var Min skopark og sammenligningen Adios Pro 5 mot Cloudboom Strike 2. | dokumentert | `data/results.json`, `current` (Search Console) |
| 2026-12-19 | Sammenligninger mellom to konkrete skomodeller kan være en innholdstype som gir klikk. Det bygger bare på at én slik side er blant de mest klikkede, med svært lite datagrunnlag. | hypotese | `data/results.json`, `current` |
| 2026-12-30 | Siste 28 dager til 30.12: 5 klikk og 337 visninger fra Google. Begge sidene med klikk er sammenligninger: Adios Pro 5 mot Cloudboom (2) og Hoka Rocket X 3 mot Saucony Endorphin Pro (1). Det styrker hypotesen over, men grunnlaget er fortsatt svært lite. | dokumentert | Search Console, skjermbilde fra Tore 30.12.2026 (`results/current` i byen) |
| 2026-12-27 | Ingen affiliate-program var godkjent sju dager etter søknadene 20.12. Godkjenning tar tid og kan ikke planlegges inn som en fast dato. | dokumentert | `data/affiliate.json` |
| 2027-01-01 | Søket på kmpris.no krevde at ordene sto rett etter hverandre. Vanlige søk som «asics nimbus», «adidas boston» og «nb 1080» ga null treff, selv om skoene finnes. Automatiske tester av sidene fant det ikke, men å prøve siden slik en besøkende gjør, gjorde det. | dokumentert | kmpris PR #19 |

## Arbeidsflyt

| Dato | Observasjon | Type | Kilde |
|---|---|---|---|
| 2026-12-30 | Tores beslutning i #3 sto bare i en kommentar og ikke i feltet «Beslutning fra Tore». ChatGPT oppdaget det. Beslutninger føres inn i feltet med en gang. | dokumentert | #3 |
| 2026-12-30 | Uavhengige vurderinger først (#5) ga reell uenighet i #7. KI-ene hadde ulike forslag, og diskusjonen førte til at flere forslag ble presisert eller videreutviklet. | dokumentert | #5, #7 |
| 2027-01-01 | Feltet på forsiden av byen lagret beskjeder til Claude som oppgaver. Det skjedde minst sju ganger 26.–28.12. Regelen er rettet og prøvd mot de samme meldingene. | dokumentert | `data/tasks.json`, `app/index.html` |

## Nye inntekter

| Dato | Observasjon | Type | Kilde |
|---|---|---|---|
| 2026-12-31 | Løpsplakaten ble droppet etter Tores vurdering. Han begrunnet det med administrasjonen rundt det og manglende vilje til å kjøpe. Spør derfor tidlig hvor mye administrasjon en idé krever, både for å få salget i havn og for å levere etterpå, og om det finnes tegn på at noen vil betale, før videre utvikling. | hypotese | #16, «Beslutning fra Tore» |
