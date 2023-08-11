# Kodeliste for plantyper

_Kodelisten er under arbeid_

PR: https://github.com/ks-no/fiks-plan-specification/pull/64

Kodelisten for planforhold er definert i json filen [`no.ks.fiks.plan.v2.kodelister.plantyper.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/kodelister/no.ks.fiks.plan.v2.kodelister.plantyper/no.ks.fiks.plan.v2.kodelister.plantyper.json)
som følger med i nuget-pakken for denne protokollen.

#### Kilder

Kilder:

- https://sosi.geonorge.no/standarder/Plan/5.0/#_applicationschema_plan_5_0
- https://sosi.arkitektum.no/Objekttype/Index/EAID_1B9263B7_B6EC_4feb_A9DA_D307C40E5CD8?name=FpPlantype&hasSOSItag=False&hasEngtag=False&hasNVDBtag=False
- https://sosi.arkitektum.no/Objekttype/Index/EAID_FFA4D7C6_248C_4f9c_BC1B_DEA73A3E5B02?name=RbPlantype&hasSOSItag=False&hasEngtag=False&hasNVDBtag=False
- https://sosi.arkitektum.no/Objekttype/Index/EAID_159D4410_D06C_412b_B575_7DB957A043A8?name=KpPlantype&hasSOSItag=False&hasEngtag=False&hasNVDBtag=False

Slo sammen de 3 listene FpPlantype, RbPlantype og KpPlantype

### Kodeliste med utvidet beskrivelse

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