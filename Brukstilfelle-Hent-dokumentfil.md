# Brukstilfelle - Hent planfil (hent dokumentfil)

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.

Merk at tjenesten/meldingen er gitt nytt navn: **hent dokumentfil**

Det kan være noen flere avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/HentPlanfil.png)

Meldingstype: `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.planfil.hent.schema.json)
* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/HentPlanfil/payload.json)

Forventet resultat: 
- `no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.resultat`

* Med payload som binærfil. Dokumentet som hentes

### Sekvensdiagram

![Hent-dokumentfil-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.dokumentfil.hent/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Hent dokumentfil
Skjema: [no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.dokumentfil.hent.schema.json)

![HentAktoerer](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.dokumentfil.hent/dokumentfil-hent.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [HentDokumentfilTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/HentDokumentfilTests.cs)
