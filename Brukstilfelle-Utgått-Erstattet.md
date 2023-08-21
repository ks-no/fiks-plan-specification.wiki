# Brukstilfelle - Utgått / Erstattet

Tjenesten kan benyttes for å oppdatere arealplanen.

**Planstatus** for **Vedtatt opphevelse** er koden `5 - Utgått/erstattet` fra kodelisten [`no.ks.fiks.plan.v2.kodelister.planstatuser`](https://github.com/ks-no/fiks-plan-specification/tree/main/Schema/V2/kodelister/no.ks.fiks.plan.v2.kodelister.planstatuser)


![OpprettArealplan](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/OppdaterArealplan.png)

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater`

* [Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.schema.json)
* [Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/UtgaattErstattet/payload.json)

Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.arealplan.oppdater.kvittering`