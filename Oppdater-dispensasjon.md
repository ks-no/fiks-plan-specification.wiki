Hvis en dispensasjon blir endret eller opphevet gjennom klagebehandling så kan den oppdateres i planregister med denne meldingen.

![](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/images/modeller/OppdaterDispensasjon.png)

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.oppdater.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/OppdaterDispensasjon/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/OppdaterDispensasjon/Attachments)

Forventet resultat: `no.ks.fiks.plan.v2.oppdatering.mottatt`

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: