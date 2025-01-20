# Kodeliste for koordinattyper

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

I dette tilfellet har vi i Fiks Plan et forslag som ikke vi finner hos Geonorge enda.

Vi jobber med å finne ut hva som skal bli fasit.


### Kilder

Uvisst hvor kilden er

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten: https://github.com/ks-no/fiks-plan-specification/pull/61

#### Kodeliste forslag fra Fiks Plan 

| Kode       | Beskrivelse                       | Utvidet beskrivelse |
|------------|-----------------------------------|---------------------|
| EPSG:25832 | EUREF89 UTM sone 32               |                     |
| EPSG:25833 | EUREF89 UTM sone 33               |                     |
| EPSG:25835 | EUREF89 UTM sone 35               |                     |
| EPSG:4258  | EUREF 89 Geografisk (ETRS 89) 2d  |                     |
