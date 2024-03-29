# Brukstilfelle - Trukket planforslag

Tjenesten kan benyttes for å oppdatere arealplanen.

**Planstatus** for **Vedtatt opphevelse** er koden `10 - Trukket/Uaktuel` fra kodelisten [`no.ks.fiks.plan.v2.kodelister.planstatuser`](https://github.com/ks-no/fiks-plan-specification/tree/main/Schema/V2/kodelister/no.ks.fiks.plan.v2.kodelister.planstatuser)

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.

![OppdaterArealplan](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Models/GI-Plan/OppdaterArealplan.png)

### Meldingstyper

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.schema.json)
* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/TrukketPlanforslag/payload.json)
* [Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/TrukketPlanforslag/Attachments)

Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.kvittering`

### Relaterte brukstilfeller
Se her for mer detaljer om bruk av **oppdater arealplan**

- [Brukstilfelle - Oppdater arealplan](Brukstilfelle-Oppdater-arealplan.md)
