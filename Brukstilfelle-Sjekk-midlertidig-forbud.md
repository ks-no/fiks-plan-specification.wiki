# Brukstilfelle - Sjekk midlertidig forbud

Se også [Registrer midlertidig forbud mot tiltak](Brukstilfelle-Registrer-midlertidig-forbud-mot-tiltak)

Relatert til nasjonal sjekkliste for byggesak [1.87 - Er eiendommen omfattet av midlertidig bygge- og deleforbud?](https://ftb-checklist.dibk.no/checklist/RS/12025)

![RegistrerPlanavgrensning](https://raw.githubusercontent.com/ks-no/fiks-plan-specification/main/Dokumentasjon/V2/Images/Modeller/SjekkMidlertidigForbud.png)

Meldingstype: `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/main/Dokumentasjon/V2/Samples/Requests/SjekkMidlertidigForbud/payload.json)

Returmeldingstype: 
- `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.mottatt`
- `no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat`

[JsonSchema](https://github.com/ks-no/fiks-plan-specification/blob/main/Schema/V2/no.ks.fiks.plan.v2.innsyn.midlertidigforbudmottiltak.finn.resultat.schema.json)

[Eksempel](https://github.com/ks-no/fiks-plan-specification/blob/master/Dokumentasjon/V2/Samples/Responses/Planregister/sampleResultatMidlertidigForbud.json)

Relaterte brukerhistorier:
- [(116)](Brukerhistorier.md#nummer-116) Tilgang til vektordata for andre kartlag – som planer i prosess, midlertidig forbud mot tiltak (MFT) og midlertidig bygge og anleggsområder (MBA) som kan påvirke/gir føringer for mitt planarbeid. ...
