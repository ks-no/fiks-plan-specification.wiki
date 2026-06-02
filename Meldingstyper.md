# Meldingstyper og tjenester - V2

Protokollen har flere meldingstyper, gjerne omtalt som tjenester, noen med tilhørende skjema som følger med i denne protokollen og andre uten skjema da de ikke har payload.

Meldingstypene i protokollen og hvordan de henger sammen er definert i json-filen [meldingstyper.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/meldingstyper/meldingstyper.json)

Fiks Plan V2 er i piloteringsfase. Det vil si at vi har releaset tjenestene/meldingstypene som kandidater til ferdig versjon. I piloteringsfasen vil det kunne komme oppdateringer på tjenestene.

Vi ser også at grunnet eksterne faktorer kan det være at enkelte tjenester vil forbli i pilotstatus fordi man ser at endringer kan komme, selv etter vi er ferdig med pilotfase. Dette er f.eks. eksterne prosjekter som påvirker objekter og krav relevant for Fiks Plan og som ikke blir ferdige innenfor Fiks Plan V2 prosjektets tidsramme.

Fiks Plan V2 vil når den blir ferdig releaset ha tydelig beskrevet hvilke tjenester som fremdeles må anses som pilot-tjenester. Se status kolonnen.

## Tjenester

_Under arbeid. Prioritering og Ferdig/Pilot vil endre seg. Tjenester kan også flyttes til neste versjon_

Prioritering er en vekting på prioritert implementering/testing fra 1-3 hvor 1 er må, 2 er bør og 3 er uavklart.

Tanken er at de som har 1 og 2 som prioritet er de som skal implementeres i tidlig pilot-fase nå fra "begge sider".

Tjenester med prioritet 3 kan oppjusteres senere etter pilotering etter hvert som vi gjør oss erfaringer om behov. 
Noen tjenester er satt til prioritet 3 nå gitt at vi ønsker å gjøre oss erfaringer med andre tjenester først.

Ferdig/Pilot viser til om meldingstypen kan ansees som ferdig i Fiks Plan V2 eller om den fremdeles ansees som i pilot og kan endres innenfor denne versjonen.

Prioritering er gjort ut i fra det som trengs som minimum for byggesak, innbyggertjenester og plansak.

Følg lenkene under Tjeneste kolonnen for å gå direkte til den tjenesten, eller se alle på siden for [Tjenester](Tjenester.md). 


| Tjeneste                                                                                        | Prioritering | Ferdig/Pilot | Sees i sammenheng med       |
|-------------------------------------------------------------------------------------------------|--------------|--------------|-----------------------------|
| [Hent Aktører](Tjenester#Hent-aktører)                                                          | 3            | Pilot        |                             |
| [Hent Arealplan](Tjenester#Hent-arealplan)                                                      | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Finn Arealplaner](Tjenester#finn-arealplaner)                                                  | 1            | Pilot        | Innbyggertjeneste           |
| [Finn Arealplaner For Adresse](Tjenester#finn-arealplaner-for-adresse)                          | 3            | Pilot        | Innbyggertjeneste           |
| [Finn Arealplaner For Matrikkelenhet](Tjenester#finn-arealplaner-for-matrikkelenhet)            | 1            | Pilot        | Byggesak                    |
| [Finn Arealplaner For Flate](Tjenester#finn-arealplaner-for-flate)                              | 3            | Pilot        | Plansak                     | 
| [Finn Dispensasjoner](Tjenester#finn-dispensasjoner)                                            | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Finn Dispensasjoner For Plan](Tjenester#finn-dispensasjoner-for-plan)                          | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Hent Dokumentfil](Tjenester#hent-dokumentfil)                                                  | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Hent Gjeldende Plandokumenter](Tjenester#hent-gjeldende-plandokumenter)                        | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Hent Kodeliste](Tjenester#hent-kodeliste)                                                      | 3            | Pilot        |                             |
| [Finn Midlertidigforbudmottiltak For Adresse](Tjenester#finn-midlertidigforbudmottiltak)        | 3            | Pilot        | Byggesak, innbyggertjeneste |
| [Finn Midlertidigforbudmottiltak For Matrikkelenhet](Tjenester#finn-midlertidigforbudmottiltak) | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Finn Midlertidigforbudmottiltak For Flate](Tjenester#finn-midlertidigforbudmottiltak)          | 1            | Pilot        | Byggesak, innbyggertjeneste |
| [Finn Planbehandlinger](Tjenester#finn-planbehandlinger)                                        | 3            | Pilot        |                             |
| [Hent Planomraader](Tjenester#hent-planomraader)                                                | 3            | Pilot        |                             |
| [Hent Relaterteplaner](Tjenester#hent-relaterteplaner)                                          | 1            | Pilot        | Byggesak, plansak           |
| [Oppdater Arealplan](Tjenester#oppdater-arealplan)                                              | 2            | Pilot        | Plansak                     |
| [Opprett Arealplan](Tjenester#opprett-arealplan)                                                | 1            | Pilot        | Plansak                     |
| [Oppdater Dispensasjon](Tjenester#oppdater-dispensasjon)                                        | 2            | Pilot        | Byggesak                    |
| [Registrer Dispensasjon](Tjenester#registrer-dispensasjon)                                      | 1            | Pilot        | Byggesak                    |
| [Registrer Midlertidigforbudmottiltak](Tjenester#registrer-midlertidigforbudmottiltak)          | 3            | Pilot        |                             |
| [Registrer Planavgrensning](Tjenester#registrer-planavgrensning)                                | Notat (*1)   | Pilot        | Se Notat                    |
| [Registrer Planbehandling](Tjenester#registrer-planbehandling)                                  | 3            | Pilot        |                             |
| [Registrer Planomraade](Tjenester#registrer-planomraade)                                        | 1            | Pilot        | Plansak                     |
| [Registrer Gjeldendeplandokumenter](Tjenester#registrer-gjeldendeplandokumenter)                | 2 (*2)       | Pilot        | Plansak                     |

#### Notat:
##### *1 - Registrer Planavgrensning:
Vi sjekker om tjenesten/skjema er korrekt utformet. Hva er formål? Det er litt forvirrende bruk av terminologi. 
Er denne nødvendig hvis man kan bruke Registrer Planomraade? Vi må gjøre oss erfaringer under pilotering.
Se [issue 104](https://github.com/ks-no/fiks-plan-specification/issues/104) for videre oppfølging.

##### *2 - Registrer gjeldende plandokumenter
Skal gjeldende plandokumenter ta inn dokumenter slik den er nå?
Eller skal den bare brukes for å "tagge" dokumenter som er gjeldende, altså alle registrerte dokumenter i planregister. 
Hvis det er tilfelle så skal meldingen ikke ta inn dokument objekter, men id-er til dokumentene som skal settes til gjeldende. 
Dette må vi finne ut av i pilotering. Derfor er prioritet ikke 1 på denne tjenesten.

### Feilhåndtering i tjenestene

Ved feil i innhold i innsendt melding eller feil i bruk av tjeneste så skal en ugyldig forespørsel (`no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel`) melding sendes tilbake til klient som inneholder en feilmelding som tydelig forklarer hva som er feil.
Feil i innhold kan være manglende påkrevde felter, logisk feil, ikke korrekt id osv. Feil i bruk av tjeneste kan være at man prøver å "registrere gjeldende plandokumenter" i en sak som ikke er klar for dette.



### Status for implementering av tjenestene

Leverandørenes status for implementering av tjenestene samt egenerklæring kan man se her:
#### [Implementeringsstatus som tjener og klient](https://github.com/ks-no/fiks-plan-specification-docs/tree/main/Status/Implementering)

#### [Egenerklæring for tjenestene](https://github.com/ks-no/fiks-plan-specification-docs/tree/main/Status/Egenerkl%C3%A6ring)


## Skjema og meldingstyper som tilhører tjenestene

### Datatyper som er felles
Disse skjemaene inneholder felles datatyper brukt i flere skjema for meldingstyper. 
De er da refert til i skjema. 

#### Adresse
Skjema: [`no.ks.fiks.plan.v2.felles.adresse.schema.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.adresse.schema.json)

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

| Tjeneste                                           | Meldingsnavn                                                                   | Lenke til skjema                                                                                                                                                      |
|----------------------------------------------------|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Hent Aktører                                       | `no.ks.fiks.plan.v2.innsyn.aktoerer.hent`                                      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.aktoerer.hent.schema.json)                                      |
| Hent Aktører - resultat                            | `no.ks.fiks.plan.v2.innsyn.aktoerer.hent.resultat`                             | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.aktoerer.hent.resultat.schema.json)                             |
| Hent Arealplan                                     | `no.ks.fiks.plan.v2.innsyn.arealplan.hent`                                     | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.schema.json)                                     |
| Hent Arealplan - resultat                          | `no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat`                            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat.schema.json)                            |
| Finn Arealplaner                                   | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn`                                   | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.schema.json)                                   |
| Finn Arealplaner For Adresse                       | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.adresse`                       | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.adresse.schema.json)                       |
| Finn Arealplaner For Matrikkelenhet                | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet`                | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json)                |
| Finn Arealplaner For Flate                         | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate.schema.json)                         |
| Finn Arealplaner - resultat                        | `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat`                          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)                          |
| Finn Dispensasjoner                                | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn`                                | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.schema.json)                                |
| Finn Dispensasjoner For Plan                       | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.for.plan`                       | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.for.plan.schema.json)                       |
| Finn Dispensasjoner - resultat                     | `no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.resultat`                       | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dispensasjoner.finn.resultat.schema.json)                       |
| Hent Dokumentfil                                   | `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent`                                   | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.schema.json)                                   |
| Hent Dokumentfil - resultat                        | `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.resultat`                          | -                                                                                                                                                                     |
| Hent Gjeldende Plandokumenter                      | `no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent`                       | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.schema.json)                       |
| Hent Gjeldende Plandokumenter -resultat            | `no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat`              | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat.schema.json)              |
| Hent Kodeliste                                     | `no.ks.fiks.plan.v2.innsyn.kodeliste.hent`                                     | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.schema.json)                                     |
| Hent Kodeliste - resultat                          | `no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat`                            | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat.schema.json)                            |
| Finn Midlertidigforbudmottiltak For Adresse        | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.adresse`        | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.adresse.schema.json)        |
| Finn Midlertidigforbudmottiltak For Flate          | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.flate`          | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.flate.schema.json)          |
| Finn Midlertidigforbudmottiltak For Matrikkelenhet | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.matrikkelenhet` | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.matrikkelenhet.schema.json) |
| Finn Midlertidigforbudmottiltak For Plan           | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.plan`           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.for.plan.schema.json)           |
| Finn Midlertidigforbudmottiltak - resultat         | `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat`           | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat.schema.json)           |
| Finn Planbehandlinger                              | `no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn`                              | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.schema.json)                              |
| Finn Planbehandlinger - resultat                   | `no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.resultat`                     | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planbehandlinger.finn.resultat.schema.json)                     |
| Hent Planomraader                                  | `no.ks.fiks.plan.v2.innsyn.planomraader.hent`                                  | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planomraader.hent.schema.json)                                  |
| Hent Planomraader - resultat                       | `no.ks.fiks.plan.v2.innsyn.planomraader.hent.resultat`                         | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planomraader.hent.resultat.schema.json)                         |
| Hent Relaterteplaner                               | `no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent`                               | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent.schema.json)                               |
| Hent Relaterteplaner - resultat                    | `no.ks.fiks.plan.v2.innsyn.realterteplaner.hent.resultat`                      | [json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.relaterteplaner.hent.resultat.schema.json)                      |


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