# Kodeliste for planstatuser

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dett er vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten:  https://github.com/ks-no/fiks-plan-specification/pull/63

### Kilder

https://register.geonorge.no/sosi-kodelister/plan/planregister/planstatus
https://sosi.geonorge.no/standarder/Plan/5.0/#planstatus


#### Kodeliste forslag fra Fiks Plan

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