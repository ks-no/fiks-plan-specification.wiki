# Kodeliste for dokumenttyper

Vi har bestemt at vi ikke legger ved kodelister som json-filer, men henviser til kildene.

### Bruk av kodelisten
I kodeobjektet er det 2 felter, `kodeverdi` og `kodebeskrivelse`.
I `kodeverdi` skal man bruke **kodeverdi** fra kodelisten, mens i `kodebeskrivelse` må man bruke **navn** fra kodelisten.

I kodelisten er **beskrivelse** den utvidede beskrivelsen og blir for lang å sende med i meldinger.

### Json-fil for kodeliste

Tidligere fulgte kodelistene med som en json-fil i protokollen.
Dette har vi gått bort fra da kodelistene blir oppdatert hos Geonorge.no.

Tidligere PR på kodelisten: https://github.com/ks-no/fiks-plan-specification/pull/59

#### Kilder

- https://register.geonorge.no/kodelister/plansak/dokumenttype-plansak
- https://www.ks.no/fagomrader/digitalisering/felleslosninger/verktoykasse-plan--og-byggesak/verktoy/sammenhengende-tjenester---integrasjoner/arkivlett/

### Kodeliste forslag fra Fiks Plan

| Kode         | Beskrivelse                      | Utvidet beskrivelse |
|--------------|----------------------------------|---------------------|
| GEOREFPLAN   | Georeferert plankart             |                     |
| ILLUST       | Illustrasjon                     |                     |
| INNSIGELSE   | Innsigelse                       |                     |
| JURILLUST    | Juridisk bestemmende llustrasjon |                     |
| KART         | Kart                             |                     |
| KLAGE        | Klage                            |                     |
| KONSUTR      | Konsekvensutredning              |                     |
| KORR         | Korrespondanse                   | Nytt i v2           |
| KUNNGJ       | Kunngjøring                      |                     |
| PLANBESKR    | Planbeskrivelse                  |                     |
| PLANBEST     | Bestemmelser                     |                     |
| PLANKART     | Arealplankart                    |                     |
| PLANPROG     | Planprogram                      | Nytt i v2           |
| RAPPORT      | Rapport                          |                     |
| ROS-ANALYSE  | Ros-Analyse                      | Nytt i v2           |
| SAKSFRAMLEGG | Saksframlegg                     | Nytt i v2           |
| TEGNFKL      | Tegnforklaring                   |                     |
| UTREDNING    | Utredning                        | Nytt i v2           |
| UTTALELSE    | Uttalelse                        | Nytt i v2           |
| VEDTAK       | Vedtak                           |                     |
