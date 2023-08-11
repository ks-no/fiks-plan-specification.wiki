# Kodeliste for planstatuser

_Kodelisten er under arbeid_

PR: https://github.com/ks-no/fiks-plan-specification/pull/63

Kodelisten for planforhold er definert i json filen [`no.ks.fiks.plan.v2.kodelister.planstatuser.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/kodelister/no.ks.fiks.plan.v2.kodelister.planstatuser/no.ks.fiks.plan.v2.kodelister.planstatuser.json)
som følger med i nuget-pakken for denne protokollen.

#### Kilde

https://sosi.geonorge.no/standarder/Plan/5.0/#_applicationschema_plan_5_0

### Kodeliste med utvidet beskrivelse

| Kode | Beskrivelse                           | Utvidet beskrivelse                                                                                      |
|------|---------------------------------------|----------------------------------------------------------------------------------------------------------|
| 0    | Planinitiativ                         | redegjøring fra forslagsstiller/utbygger for hvordan planområdet skal utbygges er lagt fram for kommunen |
| 1    | Planlegging igangsatt                 | arbeid med å lage et planforslag er satt i gang                                                          |
| 2    | Planforslag                           | forslag til arealplan er lagt frem for vedtaksmyndigheten (kommunen)                                     |
| 3    | Endelig vedtatt arealplan             | arealplanen er vedtatt                                                                                   |
| 4    | Opphevet                              | arealplanen er opphevet med eget vedtak                                                                  |
| 5    | Utgått/erstattet                      | arealplanen er utgått eller erstattet av annen plan                                                      |
| 6    | Vedtatt plan med utsatt rettsvirkning | arealplanen er vedtatt med utsatt rettsvirkning for hele eller deler av planen                           |
| 8    | Overstyrt                             | arealplanen er overstyrt                                                                                 |
| 9    | Avvist                                | planforslaget er avvist av vedtaksmyndigheten (kommunen)                                                 |
| 10   | Trukket/uaktuelt                      | forslagsstiller har trukket planforslaget, eller planen anses uaktuell                                   |