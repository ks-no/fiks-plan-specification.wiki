# Kodeliste for pbltiltakforbudtyper

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

#### Kilder

https://sosi.geonorge.no/standarder/Plan/5.0/#pbltiltakforbudtype

### Kodeliste forslag fra Fiks Plan

| Kode      | Beskrivelse                        | Utvidet beskrivelse                                                                      |
|-----------|------------------------------------|------------------------------------------------------------------------------------------|
| 1         | midlertidigForbudMotTiltak         | midlertidig forbud mot tiltak (Pbl. &#167; 13-1 første ledd)                             |
| 2         | midlertidigForbudNødvendigSamtykke | midlertidig forbud, der kommunen kan gi nødvendig samtykke (Pbl &#167; 13-1 tredje ledd) |
| 3         | statligByggeDeleforbud             | statlig bygge- og deleforbud (Pbl. &#167; 13-4)                                          |
| 4         | byggeDeleforbud                    | bygge- og deleforbud (Pbl. 1985)                                                         |