# Kodeliste for planforholdtyper

_Kodelisten er under arbeid_

PR: https://github.com/ks-no/fiks-plan-specification/pull/62

Kodelisten for planforhold er definert i json filen [`no.ks.fiks.plan.v2.kodelister.planforhold.json`](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/kodelister/no.ks.fiks.plan.v2.kodelister.planforhold/no.ks.fiks.plan.v2.kodelister.planforhold.json)
som følger med i nuget-pakken for denne protokollen.

#### Kilde

https://sosi.arkitektum.no/Objekttype/Index/EAID_CB7058EA_5454_4963_867E_225DBB5C014B

### Kodeliste med utvidet beskrivelse

| Kode | Beskrivelse                                         | Utvidet beskrivelse                                                                                                                                    |
|------|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1    | endrer / blir endret av                             | Ny plan endrer en eldre plan                                                                                                                           |
| 2    | overstyrer / overstyres av                          | BNy plan overstyrer en eldre plan                                                                                                                      |
| 3    | arver bestemmelser fra / overfører bestemmelser til | Ny plan arver bestemmelser fra en eldre plan                                                                                                           |
| 4    | erstatter / blir erstattet av	                      | Benyttes når en nyere reguleringsplan i sin helhet overlapper eldre reguleringsplan eller bebyggelsesplan, uten at det er fattet eget opphevingsvedtak |
| 5    | erstatter delvis / blir delvis erstattet av         | Benyttes når en nyere reguleringsplan delvis overlapper en eldre reguleringsplan eller bebyggelsesplan                                                 |