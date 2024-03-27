# Brukstilfelle - Hent kodeliste

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/HentKodeliste.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.kodeliste.hent`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.schema.json)
* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/HentKodeliste/payload.json)

Forventet resultat: `no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat.schema.json)
* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleKodeliste.json)

### Sekvensdiagram

![Hent-kodeliste-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.kodeliste.hent/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Hent kodeliste
Skjema: [no.ks.fiks.plan.v2.innsyn.kodeliste.hent.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.kodeliste.hent/kodeliste-hent.svg)

#### Hent kodeliste resultat
Skjema: [no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.kodeliste.hent.resultat/kodeliste-hent-resultat.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [HentKodelisteTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/HentKodelisteTests.cs)
