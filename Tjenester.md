# Tjenester - Fiks Plan V2

_Under arbeid_

Her er forklaringer til tjenestene

## Hent Aktører

## Hent Arealplan

## Finn Arealplaner

## Finn Arealplaner (adresse)

## Finn Arealplaner (matrikkelenhet)
Sammenheng Byggesak       

## Finn Arealplaner (flate)
Plansaksbehandling 

## Finn Dispensasjoner
Byggesak, innbyggertjeneste 

## Hent Dokumentfil
Byggesak, innbyggertjeneste

## Hent Gjeldende Plandokumenter
Byggesak, innbyggertjeneste

## Hent Kodeliste

## Finn Midlertidigforbudmottiltak
Byggesak, innbyggertjeneste 

## Finn Planbehandlinger

## Hent Planomraader

## Hent Relaterteplaner

## Oppdater Arealplan
Plansak

## Opprett Arealplan
Plansak

# Oppdater Dispensasjon
Byggesak

## Registrer Dispensasjon
Byggesak

## Registrer Midlertidigforbudmottiltak

## Registrer Planavgrensning

## Registrer Planbehandling

## Registrer Planomraade
Plansak

## Registrer Gjeldendeplandokumenter
Plansak

#### Notat:
##### 1 - Registrer Planavgrensning:
Vi sjekker om tjenesten/skjema er korrekt utformet. Hva er formål? Det er litt forvirrende bruk av terminologi. 
Er denne nødvendig hvis man kan bruke Registrer Planomraade? Vi må gjøre oss erfaringer under pilotering.
Se [issue 104](https://github.com/ks-no/fiks-plan-specification/issues/104) for videre oppfølging.

## Skjema og meldingstyper som tilhører tjenestene

### Datatyper som er felles
Disse skjemaene inneholder felles datatyper brukt i flere skjema for meldingstyper. 
De er da refert til i skjema. 

#### Arealplan
Skjema: [`no.ks.fiks.plan.v2.felles.arealplan.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.arealplan.schema.json)

#### Dispensasjon
Skjema: [`no.ks.fiks.plan.v2.felles.dispensasjon.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dispensasjon.schema.json)

#### Dokument
Skjema: [`no.ks.fiks.plan.v2.felles.dokument.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dokument.schema.json)

#### Flate
Skjema: [`no.ks.fiks.plan.v2.felles.flate.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.flate.schema.json)

#### Midlertidigforbud
Skjema: [`no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json)

#### NasjonalArealplanId
Skjema: [`no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

#### Planbehandling
Skjema: [`no.ks.fiks.plan.v2.felles.planbehandling.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.planbehandling.schema.json)

#### Posisjon
Skjema: [`no.ks.fiks.plan.v2.felles.posisjon.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.posisjon.schema.json)

#### Saksnummer
Skjema: [`no.ks.fiks.plan.v2.felles.saksnummer.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.saksnummer.schema.json)

### Innsynsmeldinger

| Tjeneste                          | Meldingsnavn                                                         | Lenke til skjema                                                                                                                                            |
|-----------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hent Aktører                      | `no.ks.fiks.plan.v2.innsyn.aktoerer.hent`                            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.aktoerer.hent.schema.json)                            |
| Hent Aktører                      | `no.ks.fiks.plan.v2.innsyn.aktoerer.hent.resultat`                   | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.aktoerer.hent.resultat.schema.json)                   |
| Hent Arealplan                    | `no.ks.fiks.plan.v2.innsyn.arealplan.hent`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.schema.json)                           |
| Hent Arealplan                    | `no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat`                  | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat.schema.json)                  |
| Finn Arealplaner                  | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.schema.json)                         |
| Finn Arealplaner (adresse)        | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.adresse`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.adresse.schema.json)             |
| Finn Arealplaner (matrikkelenhet) | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet`      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json)      |
| Finn Arealplaner (flate)          | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate`               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate.schema.json)               |
| Finn Arealplaner                  | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat`                | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)                |
| Finn Dispensasjoner               | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn`                      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.schema.json)                      |
| Finn Dispensasjoner               | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.resultat`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.resultat.schema.json)             |
| Hent Dokumentfil                  | `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.schema.json)                         |
| Hent Dokumentfil                  | `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.resultat`                | -                                                                                                                                                           |
| Hent Gjeldende Plandokumenter     | `no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent`             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.schema.json)             |
| Hent Gjeldende Plandokumenter     | `no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat`    | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat.schema.json)    |
| Hent Kodeliste                    | `no.ks.fiks.plan.v2.innsyn.kodeliste.hent`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.schema.json)                           |
| Hent Kodeliste                    | `no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat`                  | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat.schema.json)                  |
| Finn Midlertidigforbudmottiltak   | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn`          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.schema.json)          |
| Finn Midlertidigforbudmottiltak   | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat.schema.json) |
| Finn Planbehandlinger             | `no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn`                    | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.schema.json)                    |
| Finn Planbehandlinger             | `no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.resultat`           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.resultat.schema.json)           |
| Hent Planomraader                 | `no.ks.fiks.plan.v2.innsyn.planomraader.hent`                        | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planomraader.hent.schema.json)                        |
| Hent Planomraader                 | `no.ks.fiks.plan.v2.innsyn.planomraader.hent.resultat`               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planomraader.hent.resultat.schema.json)               |
| Hent Relaterteplaner              | `no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent`                     | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent.schema.json)                     |
| Hent Relaterteplaner              | `no.ks.fiks.plan.v2.innsyn.realterteplaner.hent.resultat`            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent.resultat.schema.json)            |


### Oppdateringsmeldinger

| Tjeneste                             | Meldingsnavn                                                                     | Lenke til skjema                                                                                                                                           |
|--------------------------------------|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Oppdater Arealplan                   | `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater`                              | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.schema.json)                 |
| Oppdater Arealplan                   | `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.mottatt`                      | tom melding                                                                                                                                                |
| Oppdater Arealplan                   | `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.kvittering`                   | tom melding                                                                                                                                                |
| Opprett Arealplan                    | `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett`                               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.schema.json)                  |
| Opprett Arealplan                    | `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.mottatt`                       | tom melding                                                                                                                                                |
| Opprett Arealplan                    | `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.kvittering`                    | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.resultat.schema.json)         |
| Oppdater Dispensasjon                | `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.schema.json)              |
| Oppdater Dispensasjon                | `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.mottatt`                   | tom melding                                                                                                                                                |
| Oppdater Dispensasjon                | `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.kvittering`                | tom melding                                                                                                                                                |
| Registrer Dipsensasjon               | `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer`                          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.schema.json)             |
| Registrer Dispensasjon               | `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.mottatt`                  | tom melding                                                                                                                                                |
| Registrer Dispensasjon               | `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.kvittering`               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.resultat.schema.json)    |
| Registrer midlergidigforbudmottiltak | `no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer`            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.schema.json) |
| Registrer midlergidigforbudmottiltak | `no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.mottatt`    | tom melding                                                                                                                                                |
| Registrer midlergidigforbudmottiltak | `no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.kvittering` | tom melding                                                                                                                                                |
| Registrer Planavgrensning            | `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer`                       | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.schema.json)          |
| Registrer Planavgrensning            | `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.mottatt`               | tom melding                                                                                                                                                |
| Registrer Planavgrensning            | `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.kvittering`            | tom melding                                                                                                                                                |
| Registrer Planbehandling             | `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`                        | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)           |
| Registrer Planbehandling             | `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`                | tom melding                                                                                                                                                |
| Registrer Planbehandling             | `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`             | tom melding                                                                                                                                                |
| Registrer Planomraade                | `no.ks.fiks.plan.v2.oppdatering.planomraade.registrer`                           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planomraade.registrer.schema.json)              |
| Registrer Planomraade                | `no.ks.fiks.plan.v2.oppdatering.planomraade.registrer.mottatt`                   | tom melding                                                                                                                                                |
| Registrer Planomraade                | `no.ks.fiks.plan.v2.oppdatering.planomraade.registrer.kvittering`                | tom melding                                                                                                                                                |
| Registrer gjeldendeplandokumenter    | `no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer`               | [json](.)                                                                                                                                                  |
| Registrer gjeldendeplandokumenter    | `no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer.mottatt`       | tom melding                                                                                                                                                |
| Registrer gjeldendeplandokumenter    | `no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer.kvittering`    | tom melding                                                                                                                                                |

### Feilmeldinger

| Meldingsnavn                                         | Skjema                                                                                                                                      |
|------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel.schema.json) |
| `no.ks.fiks.plan.v2.feilmelding.serverfeil`          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.serverfeil.schema.json)          |
| `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel.schema.json) |

### Meldingstyper/tjenester utsatt til neste versjon

| Meldingsnavn                                | Skjema                                                                                                                                      | Årsak |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|-------|
| ` ... `                                     | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel.schema.json) |       |

_

## Kart over meldingstypene i V2

Dette kartet er generert ut i fra `meldingstyper.json` vha PlantUML

### Forklaringer til meldingstyper.json

**id**: Navn på meldingstypen.

**harPayload**: Skal melding inneholde payload.

**payloadFilnavn**: Navnet payload-filen skal ha. Payload er meldingen som skal være i henhold til skjemaet som tilhører denne meldingstypen.

**kanSvareMed**: Meldingstyper denne meldingen kan svare med. Typisk en respons, kvittering, mottatt eller eventuelle feilmeldinger.

**erSvarPaa**: Hvilken melding(er) er denne meldingen et svar på.


![meldingstyper](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Schema/V2/meldingstyper/meldingstyper.svg)