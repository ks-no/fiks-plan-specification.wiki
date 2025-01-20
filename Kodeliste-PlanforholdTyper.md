# Kodeliste for planforholdtyper

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

I dette tilfellet har vi i Fiks Plan et forslag som ikke vi finner hos Geonorge nå.
Vårt forslag er et utvalg av dispensasjonstyper.

Vi jobber med å finne ut hva som skal bli fasit.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR: https://github.com/ks-no/fiks-plan-specification/pull/62

#### Kilder

https://sosi.arkitektum.no/Objekttype/Index/EAID_CB7058EA_5454_4963_867E_225DBB5C014B

### Kodeliste forslag fra Fiks Plan

| Kode | Beskrivelse                                         | Utvidet beskrivelse                                                                                                                                    |
|------|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1    | endrer / blir endret av                             | Ny plan endrer en eldre plan                                                                                                                           |
| 2    | overstyrer / overstyres av                          | BNy plan overstyrer en eldre plan                                                                                                                      |
| 3    | arver bestemmelser fra / overfører bestemmelser til | Ny plan arver bestemmelser fra en eldre plan                                                                                                           |
| 4    | erstatter / blir erstattet av	                      | Benyttes når en nyere reguleringsplan i sin helhet overlapper eldre reguleringsplan eller bebyggelsesplan, uten at det er fattet eget opphevingsvedtak |
| 5    | erstatter delvis / blir delvis erstattet av         | Benyttes når en nyere reguleringsplan delvis overlapper en eldre reguleringsplan eller bebyggelsesplan                                                 |