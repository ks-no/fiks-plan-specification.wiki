# Brukstilfelle - Finn planer for matrikkelenhet

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![Finn planer for matrikkelenhet](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/FinnPlanerForMatrikkelenhet.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/FinnPlanerForMatrikkelenhet/payload.json)

Returmeldingstype: `no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.resultat.schema.json)

[Returmelding](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleResultatPlanerForMatrikkelenhet.json)

### Sekvensdiagram

![Finn-arealplaner-for-matrikkelenhet-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Finn arealplaner for matrikkelenhet
Skjema: [no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.arealplaner.finn.for.matrikkelenhet/arealplaner-finn-for-matrikkelenhet.svg)


#### Finn arealplaner for matrikkelenhet resultat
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

Dette finner man her: [FinnArealplanerForMatrikkelenhetTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/FinnArealplanerForMatrikkelenhetTests.cs)


### Relaterte brukerhistorier
- [(154)](Brukerhistorier.md#nummer-154) Innsynsbruker: Jeg får enkelt opp informasjon om hva eiendommen er regulert til
- [(155)](Brukerhistorier.md#nummer-155) Innsynsbruker: Jeg får enkelt opp informasjon om hvilke reguleringsbestemmelser, med tilhørende dokumenter som gjelder for min eiendom