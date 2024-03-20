# Brukstilfelle - Mottatt innsigelse

Kommunen har mottat innsigelse fra innsigelsesmyndighet. 

[Retningslinjer for innsigelse i plansaker](https://www.regjeringen.no/no/dokumenter/retningslinjer-for-innsigelse-i-plansaker-etter-plan--og-bygningsloven/id751295/)

[Innsigelse i reguleringsplanveileder](https://www.regjeringen.no/no/dokumenter/reguleringsplanveileder/id2609532/?ch=6#id0140)

#### Avklaringer med NPAD

- Hvordan håndterer man at eventuelt deler av planen får forskjellig vedtaksdato pga uoppklart innsigelse.

### Modell fra GI-Plan
Dette er en tidlig modell som ble brukt for arbeidet med skjema.
Det kan være noen avvik mot klassediagrammene slik de er utledet fra skjema.


![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/MottattInnsigelse.png)

### Meldingstyper

[Registrer planbehandling](Brukstilfelle-Registrer-planbehandling.md): `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/MottattInnsigelse/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/MottattInnsigelse/Attachments)

Forventet resultat: 
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

### Relaterte brukstilfeller
Se her for mer detaljer om bruk av **registrer planbehandling**

- [Brukstilfelle - Registrer planbehandling](Brukstilfelle-registrer-planbehandling)

### Relaterte brukerhistorier
- [(44)](Brukerhistorier.md#nummer-44) Jeg ønsker i minst mulig grad å manuelt håndtere, lete etter, laste ned  dokument for å kunne vise dem i planregisteret.
- [(45)](Brukerhistorier.md#nummer-45) Jeg ønsker at planregisteret viser aktuelle milepæler og høringsfaser direkte fra sakssystemet, inkludert tilhørende dokument.
- [(48)](Brukerhistorier.md#nummer-48) Jeg ønsker primært at alle dokumenter som vises i planregisteret er lenkes fra kommunens saksarkivløsning, slik at dokumenter ikke dobbeltlagres.
- [(99)](Brukerhistorier.md#nummer-99)  Jeg ønsker å kunne hente inn en konkret milepæl/kunngjøringshendelse slik at tilhørende dokumenter tilgjengeliggjøres uten at jeg må gjøre et manuelt arbeid/dobbeltlagre.
- [(100)](Brukerhistorier.md#nummer-100) "Jeg ønsker en PlanDialog med definerte planfaser og milepæler. Faser og milepæler hentes via tjenestegrensesnittet GI Saksfaser. Alle dokumenter som tilhører saksfasen vises i brukergrensesnittet Saksfase for høring og ev klage merkes og dokumenter knyttet til dette vises for innbygger"
- [(101)](Brukerhistorier.md#nummer-101) Dokumenter i planregistret versjoneres og knyttes til en milepæl slik at jeg slipper å gjøre manuell tilpasning av versjoner som skal vises
- [(132)](Brukerhistorier.md#nummer-132) Jeg ønsker å se og få tilgang til de dokumenter som tilhører en aktuell milepæl/kunngjøring/høring 

