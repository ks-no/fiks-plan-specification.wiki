# Kodeliste for vertikalnivaa

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dett er vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten:  https://github.com/ks-no/fiks-plan-specification/pull/65

#### Kilder

- https://sosi.geonorge.no/standarder/Plan/5.0/#vertikalniv%C3%A5
- https://register.geonorge.no/sosi-kodelister/plan/plan-felles/vertikalniv%C3%A5

### Kodeliste forslag fra Fiks Plan

| Kode | Beskrivelse              | Utvidet beskrivelse              |
|------|--------------------------|----------------------------------|
| 1    | Under grunnen (tunnel)   | Under bakken, f.eks. tunnel      |
| 2    | På grunnen/vannoverflate | På bakken eller på vannoverflata |
| 3    | Over grunnen (bru)       | Over bakken, f.eks. bru          |
| 4    | På bunnen (vann/sjø)     | På bunnen av sjø eller innsjø    |
| 5    | I vannsøylen             | I vannsøylen                     |