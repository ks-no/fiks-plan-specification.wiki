# Brukstilfelle - Registrer planbehandling

Bruk av planstatus og planbehandlingstype er beskrevet nærmere for:

  - [Bestilling av oppstartsmøte](Brukstilfelle-Bestilling-av-oppstartsmøte) 
  - [Planinitiativ stoppet](Brukstilfelle-Planinitiativ-stoppet) 
  - [Planlegging igangsatt](Brukstilfelle-Planlegging-igangsatt) 
  - [Kunngjøring og varsling av planoppstart](Brukstilfelle-Kunngjøring-og-varsling-av-planoppstart) 
  - [Planforslag tatt til behandling](Brukstilfelle-Planforslag-tatt-til-behandling) 
  - [Planforslag ikke fremmet](Brukstilfelle-Planforslag-avvist) 
  - [Besluttet offentlig ettersyn](Brukstilfelle-Besluttet-offentlig-ettersyn) 
  - [Kunngjøring av offentlig ettersyn](Brukstilfelle-Kunngjøring-av-offentlig-ettersyn)
  - [Høringsfrist utgått](Brukstilfelle-Høringsfrist-utgått)
  - [Mottatt innsigelse](Brukstilfelle-Mottatt-innsigelse)
  - [Endelig planvedtak](Brukstilfelle-Planvedtak)
    - [Planvedtak ikraftsatt](Brukstilfelle-Planvedtak-ikraftsatt) 
    - [Planvedtak med utsatt rettsvirkning - ved innsigelse eller klage](Brukstilfelle-Planvedtak-med-utsatt-rettsvirkning) 
    - [Planforslag ikke vedtatt](Brukstilfelle-Planforslag-ikke-vedtatt) 
  - [Kunngjøring av planvedtak](Brukstilfelle-Kunngjøring-av-planvedtak) 
  - [Mottatt klage](Brukstilfelle-Mottatt-klage) 
  - avklares nærmere Avgjørelse fra statsforvalter - Klage tatt til følge - kandidat - (ny sluttbehandling, nytt offentlig ettersyn, nytt ...)

En kan også støtte seg til arbeidet i Fellestjenester Plan med sjekklister som viser hvor i saksbehandlingen registrer planbehandling kan benyttes - https://dibk.atlassian.net/wiki/spaces/FP/pages/2490138687/Sjekkliste+for+private+planforslag

![RegistrerPlanavgrensning](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/RegistrerPlanbehandling.png)

Meldingstype: `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer`

Forventet resultat:
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.mottatt`
- `no.ks.fiks.plan.v2.oppdatering.planbehandling.registrer.kvittering`

Tilbakemelding kan også være:

- `no.ks.fiks.plan.v2.feilmelding.ugyldigforespoersel` ved feil på struktur i forespørsel fra klient
- `no.ks.fiks.plan.v2.feilmelding.serverfeil` ved feil på serverside som gjør at en ikke kan levere svar på forespørsel

