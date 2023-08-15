# Brukstilfelle - Registrer planavgrensning

Planinitiativ registeres med [planområde for planlegging igangsatt](https://dibk.atlassian.net/wiki/spaces/FP/pages/2056060932/Datamodell+for+Planomr+de+for+planlegging+igangsatt)(kalt også planomriss, planavgrensning, varslingsgrense, mm) i planregister


![RegistrerPlanavgrensning](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/RegistrerPlanavgrensning.png)

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/RegistrerPlanavgrensing/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/RegistrerPlanavgrensing/Attachments)

Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planavgrensning.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier: