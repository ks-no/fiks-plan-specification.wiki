# Brukstilfelle - Hent arealplan

Tjenesten **"Hent Arealplan"** gir mulighet for å hente en arealplan i planregister for gitt **nasjonalarealplanid**.

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/HentArealplan.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.arealplan.hent`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/HentArealplan/payload.json)

Forventet resultat: `no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleResultatArealplan.json)

### Sekvensdiagram

![Hent-arealplan-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.arealplan.hent/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Hent arealplan
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplan.hent.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.schema.json)

![HentArealplan](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplan.hent/arealplan-hent.svg)

#### NasjonalArealplanId
Skjema: [no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.nasjonalarealplanid/nasjonalarealplanid.svg)

#### Hent arealplan resultat
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat.schema.json)

![HentArealplanResultat](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplan.hent.resultat/arealplan-hent-resultat.svg)

#### Arealplan
Skjema: [no.ks.fiks.plan.v2.felles.arealplan.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.arealplan.schema.json)

![arealplan](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.arealplan/arealplan.svg)

#### Planbehandling
Skjema: [no.ks.fiks.plan.v2.felles.planbehandling.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.planbehandling.schema.json)

![planbehandling](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.planbehandling/planbehandling.svg)

#### Posisjon
Skjema: [no.ks.fiks.plan.v2.felles.posisjon.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.posisjon.schema.json)

![posisjon](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.posisjon/posisjon.svg)

#### Saksnummer
Skjema: [no.ks.fiks.plan.v2.felles.saksnummer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.saksnummer.schema.json)

![saksnummer](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.saksnummer/saksnummer.svg)

#### Dokument
Skjema: [no.ks.fiks.plan.v2.felles.dokument.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dokument.schema.json)

![dokument](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.dokument/dokument.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [HentArealplanTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/HentArealplanTests.cs)

