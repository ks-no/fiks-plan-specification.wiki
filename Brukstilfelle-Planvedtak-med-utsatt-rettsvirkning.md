# Brukstilfelle - Planvedtak med utsatt rettsvirkning

Kommunestyret har vedtatt planen med utsatt iverksetting pga. klage eller forventet klage.

Reguleringsplan vil kun ha rettsvirkning hvis innsigelsen(e) er trukket tilbake eller mekling hos Statsforvalteren har gjort at innsigelsen(e) er løst. Er innsigelses ikke løst lokalt eller regionalt, vil planen først få endelig rettsvirkning når departementet har behandlet saken. Kommuneplan kan ha rettsvirkning i de områder det ikke er rettet innsigelse mot. Ellers gjelder de samme prosessene som for reguleringsplan.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/PlanvedtakUtsattRettsvirkning.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/PlanvedtakMedUtsattRettsvirkning/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/PlanvedtakMedUtsattRettsvirkning/Attachments)

Forventet resultat:
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

### Relaterte brukstilfeller
Se her for mer detaljer om bruk av **registrer planbehandling**

- [Brukstilfelle - Registrer planbehandling](Brukstilfelle-registrer-planbehandling)
