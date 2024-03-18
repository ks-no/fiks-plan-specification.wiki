# Brukstilfelle - Planforslag avvist

Privat planinitiativ til detaljeregulering avvist av administrasjonene, ev. etter politisk 
vurdering. Se forskrift om behandling av private forslag til detaljregulering

...Kommunen må fatte `vedtak om å fremme eller ikke fremme` et privat forslag om detaljregulering innen denne fristen. https://lovdata.no/forskrift/2017-12-08-1950/%C2%A77

...Når forslaget til reguleringsplan er mottatt av kommunen, skal kommunen snarest, og senest innen tolv uker eller en annen frist som er avtalt med forslagsstiller, `avgjøre om forslaget skal fremmes` ved å sendes på høring og legges ut til offentlig ettersyn og behandles etter reglene i §§ 12-9 og 12-10
...
Er forslaget i samsvar med kommuneplanens arealdel eller områderegulering, kan `avslaget` kreves forelagt kommunestyret.
https://lovdata.no/lov/2008-06-27-71/§12-11

Det er foreslått å bruke `Ikke fremmet` på førstegangsbehandling og `Ikke vedtatt` på sluttbehandling

![](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/PlanforslagAvvist.png)

### Meldingstyper

[Registrer planbehandling](Brukstilfelle-Registrer-planbehandling.md): `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

[Json Schema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/PlanforslagAvvist/payload.json)

[Plandokumenter](https://github.com/ks-no/fiks-plan-client-dotnet/tree/main/KS.Fiks.Plan.Client/Samples/Requests/PlanforslagAvvist/Attachments)

Forventet resultat:
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

### Relaterte brukstilfeller
Se her for mer detaljer om bruk av **registrer planbehandling**

- [Brukstilfelle - Registrer planbehandling](Brukstilfelle-registrer-planbehandling)
