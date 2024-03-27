# Brukstilfelle - Oppdater dispensasjon

Hvis en dispensasjon blir endret eller opphevet gjennom klagebehandling så kan den oppdateres i planregister med denne meldingen.

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/OppdaterDispensasjon.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/OppdaterDispensasjon/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/OppdaterDispensasjon/Attachments)

Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.mottatt` (tom melding)
- `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.kvittering` (tom melding)

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel


### Sekvensdiagram

![Opppdater-dispensasjon-sekvensdiagram](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/SequenceDiagrams/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater/sequence-diagram.svg)

### Klassediagrammer fra skjema

Disse klassediagrammene er utledet av skjema og er separert da de blir generert fra hvert skjema for seg selv.
Når Fiks Plan er ferdig og det ikke skal gjøres noen flere endringer kan vi få alt inn i samme diagram.

#### Oppdater dispensasjon
Skjema: [no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.schema.json)

![OppdaterArealplan](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater/dispensasjon-oppdater.svg)

#### Dispensasjon
Skjema: [no.ks.fiks.plan.v2.felles.dispensasjon.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dispensasjon.schema.json)

![Dispensasjon](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.dispensasjon/dispensasjon.svg)

#### Dokument
Skjema: [no.ks.fiks.plan.v2.felles.dokument.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.dokument.schema.json)

![dokument](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.dokument/dokument.svg)

#### NasjonalArealplanId
Skjema: [no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.nasjonalarealplanid.schema.json)

![nasjonalarealplanid](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.nasjonalarealplanid/nasjonalarealplanid.svg)

#### Posisjon
Skjema: [no.ks.fiks.plan.v2.felles.posisjon.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.posisjon.schema.json)

![posisjon](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.posisjon/posisjon.svg)

#### Saksnummer
Skjema: [no.ks.fiks.plan.v2.felles.saksnummer.schema.json](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.felles.saksnummer.schema.json)

![saksnummer](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/ClassDiagrams/no.ks.fiks.plan.v2.felles.saksnummer/saksnummer.svg)
