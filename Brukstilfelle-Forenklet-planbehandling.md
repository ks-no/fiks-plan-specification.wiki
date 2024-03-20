# Brukstilfelle - forenklet planbehandling

### Forklaring
_kommer_

#### Avklaringer med NPAD
- Skal planidenten beholdes?
- Hva skal i tilfelle status på planen være mens forslaget behandles?
- Hvilken variant av planen skal benyttes hvis det foretas forenklet behandling mens byggesaken behandles?
- Hvordan håndtere historikken i planen?
- Hva skal være lov vs. forenklet behandling?

### Meldingstyper

[Registrer planbehandling](Brukstilfelle-Registrer-planbehandling.md): `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

[Eksempel]() _kommer_

[Plandokumenter]() _kommer_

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
