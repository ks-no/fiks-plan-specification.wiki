# Brukstilfelle - Hent gjeldende planbestemmelser

_Under arbeid_

Gjeldene = nåværende og gjeldende i en bestemt tidsperiode eller situasjon

Det som har rettsvirkning?

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.

Merk at tjenesten/meldingen er gitt nytt navn: **hent gjeldende plandokumenter**

Det kan være noen flere avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/HentGjeldendePlanbestemmelser.png)

### Avklaringer ( _under arbeid_ )

#### Workshop 20.03.2024
Følgende ble tatt opp på workshop:

Gjeldende plandokumenter returneres bare når **planstatus** er _"3 - endelig vedtatt"_

Gjeldende plandokumenter er:
- PLANBESKR
- PLANBEST
- KONSUTR
- ROS-ANALYSE
- PLANKART

##### Registrering?
Dette henger tett sammen med hvordan man skal løse "registrer gjeldende plandokumenter" som kan løses på flere måter:
- Ny tjeneste/meldingstype for "registrer gjeldende plandokumenter"
- "Registrer planbehandling" tjenesten registrerer dokumenter som gjeldende ved vedtak med planbehandling 13 Plan vedtatt med innsigelse, 14 Plan endelige vedtatt, 15 Ikraftsatt, 16 Kunngjøring endelig vedtatt plan.
Utfordring med oppdatering av dokumenter ved forenklet behandling/endring av plan?

#### Workshop april
_kommer_ 

Ny workshop er planlagt i april for å avklare de siste punktene rundt hent/registrer gjeldende plandokumenter.

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplanbestemmelser.hent.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/HentGjeldendePlanbestemmelser/payload.json)

Forventet resultat: `no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplanbestemmelser.hent.resultat.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/samplePlanbestemmelser.json)

### Sekvensdiagram

![Finn-arealplaner-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Hent gjeldende plandokumenter
Skjema: [no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent/gjeldendeplandokumenter-hent.svg)

#### NasjonalArealplanId
Skjema: [no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.nasjonalarealplanid/nasjonalarealplanid.svg)

#### Hent gjeldende plandokumenter resultat
Skjema: [no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.gjeldendeplandokumenter.hent.resultat/gjeldendeplandokumenter-hent-resultat.svg)

#### Dokument
Skjema: [no.ks.fiks.plan.v2.felles.dokument.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dokument.schema.json)

![dokument](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.dokument/dokument.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [HentGjeldendePlandokumenterTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/HentGjeldendePlandokumenterTests.cs)
