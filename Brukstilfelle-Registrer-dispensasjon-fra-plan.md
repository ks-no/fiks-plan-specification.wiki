# Brukstilfelle - Registrer dispensasjon fra plan

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/RegistrerDispensasjonPlan.png)

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/RegistrerDispensasjonFraPlan/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/RegistrerDispensasjonFraPlan/Attachments)

Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.resultat` hvor dispensasjonsid leveres tilbake for å ha mulighet for å oppdatere denne senere i [Oppdater dispensasjon](Oppdater-dispensasjon)

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.dispensasjon.registrer.resultat.schema.json)

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

Relaterte brukerhistorier:
- [(27)](Brukerhistorier.md#nummer-27) Jeg ønsker at planregisteret automatisk blir oppdatert når et dispensasjonsvedtak blir fattet i sakssystemet.  
- [(86)](Brukerhistorier.md#nummer-86) Jeg ønsker at dispensasjoner (fra plan) løpende oppdateres inn i planregisteret, og at planregisteret holdes oppdatert ved statusendringer på disse dispensasjonene.   