# Kodeliste for forslagstillertyper

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

### Kilder

https://register.geonorge.no/sosi-kodelister/plan/planregister/forslagsstillertype
https://sosi.geonorge.no/standarder/Plan/5.0/#forslagsstillertype

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen. 
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten: https://github.com/ks-no/fiks-plan-specification/pull/66

#### Kodeliste forslag fra Fiks Plan

| Kode | Beskrivelse | Utvidet beskrivelse       |
|------|-------------|---------------------------|
| 1    | offentlig   | offentlig forslagsstiller |
| 2    | privat      | privat forslagsstiller    |