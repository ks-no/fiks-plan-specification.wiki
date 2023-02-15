![](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/images/modeller/OpprettArealplan.png)


Meldingstype: `no.ks.fiks.plan.v2.oppdatering.arealplan.opprett`

[Jsonschema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.opprett.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/TildelePlanident/payload.json)

Forventet resultat: `no.ks.fiks.plan.v2.oppdatering.meldingomplanident.resultat`

[Jsonschema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.meldingomplanident.resultat.schema.json)

[Returmelding](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Requests/Responses/Planregister/sampleNyPlanident.json)

Validering: Det kan bare tildeles en planident pr saksnummer - `no.ks.fiks.plan.oppdatering.valideringsfeil.v2`

Eksempel: https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Requests/Responses/Planregister/sampleNyPlanident.json

Tilbakemelding kan også være:

- `no.ks.fiks.kvittering.ugyldigforespørsel.v1` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.kvittering.serverfeil.v1` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel