# Brukstilfelle - Registrer midlertidig forbud mot tiltak

Finner kommunen eller vedkommende myndighet at et område bør undergis ny planlegging, kan den bestemme at oppretting og endring av eiendom eller tiltak etter § 1–6 første og tredje ledd og andre tiltak som kan vanskeliggjøre planarbeidet, ikke kan settes i gang før planspørsmålet er endelig avgjort. https://lovdata.no/lov/2008-06-27-71/§13-1

https://www.regjeringen.no/no/dokument/dep/kmd/veiledninger_brosjyrer/2009/lovkommentar-til-plandelen-i-/kapittel-13-midlertidig-forbud-mot-tilta/-13-1-midlertidig-forbud-mot-tiltak/id556819/

Nasjonal sjekkliste for byggesak 3.33 Må det nedlegges midlertidig forbud mot tiltak?  https://ftb-checklist.dibk.no/checklist/RS/12051?Category=3

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/RegistrerMidlertidigForbudMotTiltak.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.oppdatering.midlertidigforbudmottiltak.registrer`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.oppdatering.midlertidigforbudmottiltak.registrer.v2.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/RegistrerMidlertidigForbudMotTiltak/payload.json)

### Sekvensdiagram

![Registrer-midlertidigforbudmottiltak-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Registrer midlertidig forbud mot tiltak
Skjema: [no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer.schema.json)

![RegistrerMidlertidigforbudmottiltak](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.oppdatering.midlertidigforbudmottiltak.registrer/midlertidigforbudmottiltak-registrer.svg)

#### Midlertidig forbud 
Skjema: [no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.midlertidigforbud.schema.json)

![Midlertidigforbudmottiltak](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.midlertidigforbud/midlertidigforbud.svg)

#### Flate
Skjema: [no.ks.fiks.plan.v2.felles.flate.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.flate.schema.json)

![Flate](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.flate/flate.svg)

#### Saksnummer
Skjema: [no.ks.fiks.plan.v2.felles.saksnummer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.saksnummer.schema.json)

![saksnummer](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.saksnummer/saksnummer.svg)


### Relaterte brukerhistorier
- [(116)](Brukerhistorier.md#nummer-116) Tilgang til vektordata for andre kartlag – som planer i prosess, midlertidig forbud mot tiltak (MFT) og midlertidig bygge og anleggsområder (MBA) som kan påvirke/gir føringer for mitt planarbeid. ...
