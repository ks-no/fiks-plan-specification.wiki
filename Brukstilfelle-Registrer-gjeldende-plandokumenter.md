# Brukstilfelle - Registrer gjeldende plandokumenter

_Under arbeid_

Gjeldende = nåværende og gjeldende i en bestemt tidsperiode eller situasjon.
Det vil si det som har rettsvirkning.

### Detaljer

Gjeldende plandokumenter er:
- PLANBESKR=Planbeskrivelse
- PLANKART=Arealplankart
- PLANBEST=Bestemmelser
- PLANPROG=Planprogram
- JURILLUST=Juridisk bindende illustrasjon

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer`


Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer.resultat`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.gjeldendeplanbestemmelser.registrering..schema.json)

### Sekvensdiagram

![Finn-arealplaner-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Hent gjeldende plandokumenter
Skjema: [no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer.schema.json)

![FinnArealplaner](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.oppdatering.gjeldendeplandokumenter.registrer/gjeldendeplandokumenter-registrer.svg)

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

Dette finner man her: [RegistrerGjeldendePlandokumenterTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/RegistrerGjeldendePlandokumenterTests.cs)
