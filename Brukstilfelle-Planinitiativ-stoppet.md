# Brukstilfelle - Planinitiativ stoppet

https://lovdata.no/lov/2008-06-27-71/§12-8

Finner kommunen at et privat planinitiativ ikke bør føre frem, kan kommunen beslutte at initiativet skal stoppes. Slik beslutning må tas så tidlig som mulig i oppstartsfasen, og hvis ikke annet er avtalt, senest like etter at oppstartsmøte er avholdt. Beslutningen kan ikke påklages, men forslagsstilleren kan kreve å få den forelagt for kommunestyret til endelig avgjørelse. Forslagsstilleren kan ikke foreta varsling og kunngjøring etter tredje ledd før kommunen har tatt stilling til spørsmålet, og forslagsstilleren har mottatt skriftlig underretning.

Mangler planbehandlingstype - Planinitiativ stoppet? Kostra rapporterer på dette

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/PlaninitiativStoppet.png)

### Meldingstyper

[Registrer planbehandling](Brukstilfelle-Registrer-planbehandling.md): `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/PlaninitiativStoppet/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/PlaninitiativStoppet/Attachments)


Forventet resultat:
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

### Relaterte brukstilfeller
Se her for mer detaljer om bruk av **registrer planbehandling**

- [Brukstilfelle - Registrer planbehandling](Brukstilfelle-registrer-planbehandling)
