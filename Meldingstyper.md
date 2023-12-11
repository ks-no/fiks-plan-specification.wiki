# Meldingstyper

Protokollen har flere meldingstyper, noen med tilhørende skjema som følger med i denne protokollen og andre uten skjema da de ikke har payload.

Meldingstypene i protokollen og hvordan de henger sammen er definert i json-filen [meldingstyper.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/meldingstyper/meldingstyper.json)

## Kart over meldingstypene

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Schema/V2/meldingstyper/meldingstyper.svg)


## Skjema og meldingstyper

### Felles skjema
Disse skjemaene inneholder felles datatyper brukt i flere skjema for meldingstyper. 
De er da refert til i skjema. 

- [`no.ks.fiks.plan.v2.felles.arealplan.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.arealplan.schema.json)
- [`no.ks.fiks.plan.v2.felles.dispensasjon.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dispensasjon.schema.json)
- [`no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)
- [`no.ks.fiks.plan.v2.felles.planbehandling.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.planbehandling.schema.json)
- [`no.ks.fiks.plan.v2.felles.plandokument.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.plandokument.schema.json)
- [`no.ks.fiks.plan.v2.felles.posisjon.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.posisjon.schema.json)
- [`no.ks.fiks.plan.v2.felles.saksnummer.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.saksnummer.schema.json)
- [`no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json)

### Innsynsmeldinger

| Brukerhistorie | Meldingsnavn                                                         | Skjema                                                                                                                                                      |
|----------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                | `no.ks.fiks.plan.v2.innsyn.aktoerer.hent`                            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.aktoerer.hent.schema.json)                            |
|                | `no.ks.fiks.plan.v2.innsyn.aktoerer.hent.resultat`                   | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.aktoerer.hent.resultat.schema.json)                   |
|                | `no.ks.fiks.plan.v2.innsyn.arealplan.hent`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.schema.json)                           |
|                | `no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat`                  | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat.schema.json)                  |
|                | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.schema.json)                         |
|                | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.adresse`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.adresse.schema.json)             |
|                | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet`      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json)      |
|                | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.omraade`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json)      |
|                | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat`                | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)                |
|                | `no.ks.fiks.plan.v2.innsyn.bboxforplan.hent`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.bboxforplan.hent.schema.json)                         |
|                | `no.ks.fiks.plan.v2.innsyn.bboxforplan.hent.resultat`                | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.bboxforplan.hent.resultat.schema.json)                |
|                | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn`                      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.schema.json)                      |
|                | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.resultat`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.resultat.schema.json)             |
|                | `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.schema.json)                         |
|                | `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.resultat`                | -                                                                                                                                                           |
|                | `no.ks.fiks.plan.v2.innsyn.gjeldendeplanbestemmelser.hent`           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplanbestemmelser.hent.schema.json)           |
|                | `no.ks.fiks.plan.v2.innsyn.gjeldendeplanbestemmelser.hent.resultat`  | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplanbestemmelser.hent.resultat.schema.json)  |
|                | `no.ks.fiks.plan.v2.innsyn.kodeliste.hent`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.schema.json)                           |
|                | `no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat`                  | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat.schema.json)                  |
|                | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn`          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.schema.json)          |
|                | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat.schema.json) |
|                | `no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn`                    | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.schema.json)                    |
|                | `no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.resultat`           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.resultat.schema.json)           |
|                | `no.ks.fiks.plan.v2.innsyn.plandokumenter.hent`                      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.plandokumenter.hent.schema.json)                      |
|                | `no.ks.fiks.plan.v2.innsyn.plandokumenter.hent.resultat`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.plandokumenter.hent.resultat.schema.json)             |
|                | `no.ks.fiks.plan.v2.innsyn.planomraader.finn`                        | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planomraader.finn.schema.json)                        |
|                | `no.ks.fiks.plan.v2.innsyn.planomraader.finn.resultat`               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planomraader.finn.resultat.schema.json)               |
|                | `no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent`                     | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent.schema.json)                     |
|                | `no.ks.fiks.plan.v2.innsyn.realterteplaner.hent.resultat`            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent.resultat.schema.json)            |


### Oppdateringsmeldinger

| Meldingsnavn                                                                     | Skjema                                                                                                                                                       |
|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater`                              | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.schema.json)                   |
| `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.mottatt`                      | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.kvittering`                   | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett`                               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.schema.json)                    |
| `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.mottatt`                       | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.resultat`                      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.resultat.schema.json)           |
| `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.schema.json)                |
| `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.mottatt`                   | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.kvittering`                | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer`                          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.schema.json)               |
| `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.mottatt`                  | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.resultat`                 | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.resultat.schema.json)      |
| `no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer`            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.schema.json) |
| `no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.mottatt`    | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.kvittering` | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer`                       | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.schema.json)            |
| `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.mottatt`               | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.kvittering`            | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`                        | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)             |
| `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`                | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`             | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.planomraade.registrer`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planomraade.registrer.schema.json)                |
| `no.ks.fiks.plan.v2.oppdatering.planomraade.registrer.mottatt`                   | tom melding                                                                                                                                                  |
| `no.ks.fiks.plan.v2.oppdatering.planomraade.registrer.kvittering`                | tom melding                                                                                                                                                  |

### Feilmeldinger

| Meldingsnavn                                         | Skjema                                                                                                                                      |
|------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel.schema.json) |
| `no.ks.fiks.plan.v2.feilmelding.serverfeil`          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.serverfeil.schema.json)          |
| `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel.schema.json) |
