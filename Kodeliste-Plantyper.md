# Kodeliste for plantyper

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

I dette tilfellet har vi i Fiks Plan et forslag som ikke stemmer overens med det vi finner hos Geonorge nå. 

Vi jobber med å finne ut hva som skal bli fasit.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dett er vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten: https://github.com/ks-no/fiks-plan-specification/pull/64

#### Kilder

- https://register.geonorge.no/sosi-kodelister/plan/planregister/plantype
- https://sosi.geonorge.no/standarder/Plan/5.0/#_applicationschema_plan_5_0
- https://sosi.geonorge.no/standarder/Plan/5.0/#rpplantype
- https://sosi.geonorge.no/standarder/Plan/5.0/#kpplantype
- https://sosi.arkitektum.no/Objekttype/Index/EAID_1B9263B7_B6EC_4feb_A9DA_D307C40E5CD8?name=FpPlantype&hasSOSItag=False&hasEngtag=False&hasNVDBtag=False

Vi har slått sammen de 3 listene FpPlantype, RbPlantype og KpPlantype

### Kodeliste forslag fra Fiks Plan

| Kode | Beskrivelse                               | Utvidet beskrivelse                                    |
|------|-------------------------------------------|--------------------------------------------------------|
| 10   | Fylkesplanens arealdel                    |                                                        |
| 11   | Fylkesdelplan                             |                                                        |
| 20   | Kommuneplanens arealdel                   |                                                        |
| 21   | Kommunedelplan                            |                                                        |
| 30   | Reguleringsplan                           |                                                        |
| 31   | Mindre vesentlig reguleringsendring       |                                                        |
| 32   | Bebyggelsesplan ihht. Reguleringsplan     | Bebyggelsesplan i henhold til reguleringsplan          |
| 33   | Bebyggelsesplan ihht kommunepl. arealdel  | Bebyggelsesplan i henhold til kommuneplanens arealdel  |