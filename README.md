# Agentbyen

Agentbyen er Tores plattform for livsområdene og prosjektene hans. Den består av en visuell by (en app i Claude) og AI-agenter som jobber for ham. Byen skal spare Tore for tid og måles på effekt, ikke aktivitet.

Dette repoet er byens **felles grunnlag og sikkerhetskopi**: appens kode, grunnloven, agentenes instrukser og en eksport av byens data uten private opplysninger. Byen kjører fortsatt i Claude. Repoet endrer ikke det.

## Hvor byen kjører i dag

| Del | Hvor | Merknad |
|---|---|---|
| Appen | Claude-artifact «Agentbyen» på claude.ai | Kopi av koden i `app/index.html` |
| Data | Appens innebygde database | Eksport uten private data i `data/` |
| Emma (koordinator) | Planlagt oppgave «Ukesrunden i Agentbyen», mandag kl. 08:13 | Leser instruksen sin fra databasen (`agents/ordforer`), se `instrukser/emma-ordforer.md` |
| KmPris drift | Egen artifact og egne planlagte oppgaver | Nettsiden ligger i repoet `ToreVersvik/kmpris` |

Alle agentene kjører i Tores Claude-abonnement. Byen har et budsjett på 500 kr per måned (grunnloven punkt 2).

## Innhold

- `app/index.html` – appen slik den var ved siste eksport
- `regler/grunnlov.md` – grunnloven. Den går foran alt annet. Bare Tore kan endre den.
- `regler/kmpris-reglement.md` – reglementet for KmPris
- `instrukser/` – instruksen til hver agent, én fil per agent
- `data/` – eksport av byens data: områder, prosjekter, oppgaver, resultater, affiliate-register, eksperimenter og idébank
- `erfaringer.md` – erfaringsbank: hva som er prøvd, hva som skjedde, og hva vi lærte

## Personvern

Repoet kan være offentlig. Alt som legges inn her, også i saker, kommentarer og historikken, skal derfor tåle å bli lest av alle. Det skal ikke inneholde private opplysninger: private livsområder vises bare med navn, og samtaler, logg, økonomi, kalender og alt fra Postkontoret er holdt utenfor. Slikt skal aldri legges inn her, fordi både andre KI-er og fremmede kan få lesetilgang til repoet.

## Endringer

Se `AGENTS.md` for hvordan KI-er (Claude, ChatGPT, Grok og andre) skal jobbe med repoet.

Kort sagt: ingen endringer går rett inn på `main`. Alle forslag kommer som pull request. Tore godkjenner alle endringer som krever hans uttrykkelige ja etter `AGENTS.md`. Små endringer og forbedringer kan Claude og ChatGPT merge selv innenfor fullmakten der. Endringer i repoet blir først virksomme i byen når de er lagt inn i appen eller databasen.

## Oppdatering

Eksporten oppdateres når Tore ber Claude om det. Datoen for siste eksport står i `data/EKSPORT.md`.
