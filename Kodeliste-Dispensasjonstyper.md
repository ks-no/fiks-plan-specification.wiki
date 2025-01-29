# Kodeliste for dispensasjonstyper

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

#### Kilde
Kilden for denne kodelisten ble diskutert og konkludert i [issue #52](https://github.com/ks-no/fiks-plan-specification/issues/52) for fiks-plan-specification.

>DispensasjonType er i henhold til PlanDispensasjonType i KS' produktspesifikasjon (ref. figur 42, side 145).

### Kodeliste forslag fra Fiks Plan

Denne kodelisten er kun gyldig når man dispenserer fra arealplan.

| Kode | Beskrivelse                                                 | Utvidet beskrivelse |
|------|-------------------------------------------------------------|---------------------|
| 111  | Forbud mot tiltak mv. langs sjø og vassdrag                 |                     |
| 140  | Arealbruk-/formål kommune(del)plan                          |                     |
| 141  | KpArealformål grønnstruktur § 11-7 nr.3                     |                     |
| 142  | KpArealformål LNFR § 11-7 nr.5                              |                     |
| 143  | KpArealformål bruk/vern sjø/vassdr/strandsone § 11-7 nr.6   |                     |
| 150  | Bestemmelser kommune(del)plan                               |                     |
| 160  | Arealbruk-/formål regulerings-/bebyggelsesplan              |                     |
| 161  | RpArealformål grønnstruktur § 12-5 nr.3                     |                     |
| 162  | RpArealformål LNFR § 12-5 nr.5                              |                     |
| 163  | RpArealformål bruk/vern sjø/vassdrag/strandsone § 12-5 nr.6 |                     |
| 165  | Bestemmelser regulerings-/bebyggelsesplan                   |                     |
| 170  | Hensynssone                                                 |                     |
| 171  | Sikrings, støy- og faresone § 11-8 tredje ledd bokstav a    |                     |
| 172  | Infrastruktursone § 11-8 tredje ledd bokstav b              |                     |
| 173  | Randsone rundt verneområder § 11-8 tredje ledd bokstav c    |                     |
| 174  | Båndleggingssone § 11-8 tredje ledd bokstav d               |                     |




Generert oversikt over innholdet i kodelisten:

![plandispensasjonstyper](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/kodelister/no.ks.fiks.plan.v2.kodelister.dispensasjonstyper/no.ks.fiks.plan.v2.kodelister.plandispensasjonstyper.png)



