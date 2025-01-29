# Kodeliste for dispensasjon fra lovverk

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

I dette tilfellet har vi i Fiks Plan et forslag som ikke vi finner hos Geonorge.

Vi jobber med å finne ut hva som skal bli fasit.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

#### Kilde
Kilden for denne kodelisten ble diskutert og konkludert i [issue #52](https://github.com/ks-no/fiks-plan-specification/issues/52) for fiks-plan-specification.
Da kalte vi den for DispensasjonType, men har landet på at navnet bør være DispensasjonFraLovverk

>DispensasjonType er i henhold til PlanDispensasjonType i KS' produktspesifikasjon (ref. figur 42, side 145).

### Kodeliste forslag fra Fiks Plan

| Kode   | Beskrivelse            | Utvidet beskrivelse                                                    | Kilde                                                                             |
|--------|------------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| PBL    | Plan- og bygningsloven | Samme som kode 101 til 120 i SOSI                                      | https://lovdata.no/dokument/NL/lov/2008-06-27-71?q=plan%20og%20bygningslov        |
| TEK    | Byggteknisk forskrift  |                                                                        | https://lovdata.no/dokument/SF/forskrift/2017-06-19-840?q=byggteknisk%20forskrift |
| KOM    | Kommunale vedtekter    | Fra 2010 gjelder ikke kommunale vedtekter, da brukes planbestemmelser  |                                                                                   |
| PLAN   | Arealplaner            |                                                                        |                                                                                   |
| VEGL   | Veglova                | Samme som kode 200 i SOSI                                              | https://lovdata.no/dokument/NL/lov/1963-06-21-23?q=veglova                        |
| JL     | Jordlova               |                                                                        | https://lovdata.no/dokument/NL/lov/1995-05-12-23?q=jordlova                       |
| AML    | Arbeidsmiljølov        |                                                                        | https://lovdata.no/dokument/NL/lov/2005-06-17-62?q=arbeidsmilj%C3%B8lov           |
| FORURL | Forurensningslov       |                                                                        | https://lovdata.no/dokument/NL/lov/1981-03-13-6?q=forurensningslov                |
| ANNET  | Annet lovverk          |                                                                        |                                                                                   |
