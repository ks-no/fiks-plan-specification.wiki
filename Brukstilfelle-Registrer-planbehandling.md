# Brukstilfelle - Registrer planbehandling

Bruk av planstatus og planbehandlingstype er beskrevet nærmere for:

  - [Bestilling av oppstartsmøte](Brukstilfelle-Bestilling-av-oppstartsmøte) 
  - [Planinitiativ stoppet](Brukstilfelle-Planinitiativ-stoppet) 
  - [Planlegging igangsatt](Brukstilfelle-Planlegging-igangsatt) 
  - [Kunngjøring og varsling av planoppstart](Brukstilfelle-Kunngjøring-og-varsling-av-planoppstart) 
  - [Planforslag tatt til behandling](Brukstilfelle-Planforslag-tatt-til-behandling) 
  - [Planforslag ikke fremmet](Brukstilfelle-Planforslag-avvist) 
  - [Besluttet offentlig ettersyn](Brukstilfelle-Besluttet-offentlig-ettersyn) 
  - [Kunngjøring av offentlig ettersyn](Brukstilfelle-Kunngjøring-av-offentlig-ettersyn)
  - [Høringsfrist utgått](Brukstilfelle-Høringsfrist-utgått)
  - [Mottatt innsigelse](Brukstilfelle-Mottatt-innsigelse)
  - [Endelig planvedtak](Brukstilfelle-Planvedtak)
    - [Planvedtak ikraftsatt](Brukstilfelle-Planvedtak-ikraftsatt) 
    - [Planvedtak med utsatt rettsvirkning - ved innsigelse eller klage](Brukstilfelle-Planvedtak-med-utsatt-rettsvirkning) 
    - [Planforslag ikke vedtatt](Brukstilfelle-Planforslag-ikke-vedtatt) 
  - [Kunngjøring av planvedtak](Brukstilfelle-Kunngjøring-av-planvedtak) 
  - [Mottatt klage](Brukstilfelle-Mottatt-klage) 
  - avklares nærmere Avgjørelse fra statsforvalter - Klage tatt til følge - kandidat - (ny sluttbehandling, nytt offentlig ettersyn, nytt ...)

#### Sjekklister
En kan også støtte seg til arbeidet i Fellestjenester Plan med sjekklister som viser hvor i saksbehandlingen registrer planbehandling kan benyttes - [sjekklister](https://dibk.atlassian.net/wiki/spaces/FP/pages/2490138687/Sjekkliste+for+private+planforslag)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

Forventet resultat:
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

### Sekvensdiagram

![Registrer-planbehandling-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer/sequence-diagram.svg)

### Klassediagrammer 

Disse klassediagrammene er utledet av skjema for registrer planbehandling og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram. 

#### Registrer planbehandling
Skjema: [no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

![RegistrerPlanbehandling](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer/planbehandling-registrer.svg)

#### NasjonalArealplanId
Skjema: [no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.nasjonalarealplanid/nasjonalarealplanid.svg)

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

Dette finner man her: [RegistrerPlanbehandlingTests.cs](https://github.com/ks-no/fiks-plan-models-dotnet/blob/main/KS.Fiks.Plan.Models.V2.IntegrationTests/ValidateModelTests/RegistrerPlanbehandlingTests.cs)

### Kodelister

_kommer_

### Klassediagram fra tidlig fase
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
De generte klassediagrammene skal kobles sammen tilsvarende som denne og denne kan tas bort når Fiks Plan er ferdig.

![RegistrerPlanavgrensning](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/RegistrerPlanbehandling.png)
