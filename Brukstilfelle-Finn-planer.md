# Brukstilfelle - Finn planer

Tjenesten **"Finn Arealplaner"** gir mulighet for å søke og finne areaplan(er) i planregister for gitt søkekriterie.


### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/FinnPlaner.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.arealplaner.finn`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/FinnPlaner/payload.json)

Forventet resultat: `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)

[Returmelding](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleResultatPlaner.json)

### Sekvensdiagram

![Finn-arealplaner-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Finn arealplaner
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplaner.finn.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn/arealplaner-finn.svg)

#### Finn arealplaner resultat
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat/arealplaner-finn-resultat.svg)

#### Arealplan
Skjema: [no.ks.fiks.plan.v2.felles.arealplan.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.arealplan.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.arealplan/arealplan.svg)

#### NasjonalArealplanId
Skjema: [no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.nasjonalarealplanid/nasjonalarealplanid.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [FinnArealplanerTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/FinnArealplanerTests.cs)

