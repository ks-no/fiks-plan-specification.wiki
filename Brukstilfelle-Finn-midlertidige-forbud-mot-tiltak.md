# Brukstilfelle - Finn midlertidig forbud mot tiltak

Se også [Registrer midlertidig forbud mot tiltak](Brukstilfelle-Registrer-midlertidig-forbud-mot-tiltak)

Relatert til nasjonal sjekkliste for byggesak [1.87 - Er eiendommen omfattet av midlertidig bygge- og deleforbud?](https://ftb-checklist.dibk.no/checklist/RS/12025)

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.

Merk at tjenesten/meldingen er gitt nytt navn: **finn midlertidige forbud mot tiltak**

Det kan være noen flere avvik mot klassediagrammene slik de er utledet fra skjema.

![RegistrerPlanavgrensning](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/SjekkMidlertidigForbud.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/SjekkMidlertidigForbud/payload.json)

Returmeldingstype: 
- `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.mottatt`
- `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleResultatMidlertidigForbud.json)

### Sekvensdiagram

![Finn-midlertidigeforbudmottiltak](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Finn midlertidigeforbudmottiltak
Skjema: [no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn.schema.json)

![FinnMidlertidigeForbudmottiltak](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn/midlertidigeforbudmottiltak-finn.svg)

#### Flate
Skjema: [no.ks.fiks.plan.v2.felles.flate.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.flate.schema.json)

![Flate](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.flate/flate.svg)

#### Finn midlertidigeforbudmottiltak resultat
Skjema: [no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn.resultat.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn.resultat.schema.json)

![FinnMidlertidigeForbudmottiltak](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.innsyn.midlertidigeforbudmottiltak.finn.resultat/midlertidigeforbudmottiltak-finn-resultat.svg)

#### Midlertidig forbud
Skjema: [no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json)

![Midlertidigforbudmottiltak](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.midlertidigforbud/midlertidigforbud.svg)

#### Saksnummer
Skjema: [no.ks.fiks.plan.v2.felles.saksnummer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.saksnummer.schema.json)

![saksnummer](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.saksnummer/saksnummer.svg)

### Test-kode

Det er skrevet enkel test-kode som validerer mot skjema og viser hvordan man kan bygge en melding sammen med de genererte modellene basert på skjema.

Dette finner man her: [FinnMidlertidigeForbudMotTiltakTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/FinnMidlertidigeForbudMotTiltakTests.cs)


### Relaterte brukerhistorier:
- [(116)](Brukerhistorier.md#nummer-116) Tilgang til vektordata for andre kartlag – som planer i prosess, midlertidig forbud mot tiltak (MFT) og midlertidig bygge og anleggsområder (MBA) som kan påvirke/gir føringer for mitt planarbeid. ...
