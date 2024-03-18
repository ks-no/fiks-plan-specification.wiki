# Brukstilfelle - Planvedtak ikraftsatt

Benyttes når deler av planen er vedtatt med utsatt rettsvirkning

For ikraftsatt er det datoen for endelig planvedtak, eller (dersom innsigelse trekkes etter kommunestyrets planvedtak) datoen da kommunen ble gjort kjent med at innsigelsen ble trukket.

Rettsvirkningen av en plan inntrer normalt fra vedtakstidspunktet, jf. plan- og bygningsloven § 12-4. Dersom kommunen har bestemt at hel eller delvis ikrafttreden skal skje på senere tidspunkt, skal ikrafttredelsestidspunktet framgå av planregisteret.

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/PlanvedtakIkraftsatt.png)

### Meldingstyper

[Registrer planbehandling](Brukstilfelle-Registrer-planbehandling.md): `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/PlanvedtakIkraftsatt/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/PlanvedtakIkraftsatt/Attachments)

Forventet resultat:
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

### Relaterte brukstilfeller
Se her for mer detaljer om bruk av **registrer planbehandling**

- [Brukstilfelle - Registrer planbehandling](Brukstilfelle-registrer-planbehandling)
