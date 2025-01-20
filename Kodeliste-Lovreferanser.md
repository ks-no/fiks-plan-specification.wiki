# Kodeliste for lovreferanser

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

### Kilder

https://sosi.geonorge.no/standarder/Plan/5.0/#lovreferansetype
https://register.geonorge.no/sosi-kodelister/plan/planregister/lovreferansetype

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten: https://github.com/ks-no/fiks-plan-specification/pull/61

#### Kodeliste forslag fra Fiks Plan 

| Kode | Beskrivelse        | Utvidet beskrivelse                      |
|------|--------------------|------------------------------------------|
| 1    | Før BL 1924        | Før bygningsloven av 1924                |
| 2    | BL 1924            | Bygningsloven av 1924                    |
| 3    | BL 1965            | Bygningsloven av 1965                    |
| 4    | PBL 1985           | Plan- og bygningsloven av 1985           |
| 5    | PBL 1985 eller før | Plan- og bygningsloven av 1985 eller før |
| 6    | PBL 2008           | Plan- og bygningsloven av 2008           |
