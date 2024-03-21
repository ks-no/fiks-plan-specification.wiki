# Brukstilfelle - Finn planer for flate

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema. 

Da ble det kalt område men i Fiks Plan oppdaget vi at Flate var mer korrekt navn på objektet.

Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/FinnPlanerForOmr%C3%A5de.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate.schema.json)
* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/FinnPlanerForOmraade/payload.json)

Forventet resultat: `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)

* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleResultatPlaner.json)


### Sekvensdiagram

![Finn-arealplaner-for-flate-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Finn arealplaner for matrikkelenhet
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.flate/arealplaner-finn-for-flate.svg)

#### Flate
Skjema: [no.ks.fiks.plan.v2.felles.flate.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.flate.schema.json)

![Flate](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.flate/flate.svg)

#### Finn arealplaner for flate resultat
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat/arealplaner-finn-resultat.svg)

#### Arealplan
Skjema: [no.ks.fiks.plan.v2.felles.arealplan.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.arealplan.schema.json)

![arealplan](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.arealplan/arealplan.svg)

#### NasjonalArealplanId
Skjema: [no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.nasjonalarealplanid/nasjonalarealplanid.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [FinnArealplanerForFlateTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/FinnArealplanerForFlateTests.cs)
