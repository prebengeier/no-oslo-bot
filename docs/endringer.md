# Endringer

## 2. januar 2027

- Boten sender ikke lenger private svar på [andre boters kommandoer](kommandoer/andre-boter.md), som `!ping` og `!zoom`. Skriv `@no-oslo-bot ping` om du vil ha svar fra den.

## 31. desember 2026

- Private svar på spørsmål i `#bot` og `#test` minner om at du kan skrive rett til boten, når det er plass.
- Boten kan gi opptil 250 svar i døgnet, mot 80 før.

## 30. desember 2026

- Boten svarer også i [`#test`](regler.md), når meldingen starter med `!` eller `@no-oslo-bot`.
- Ny kommando [`!målinger`](kommandoer/nettet.md#malinger): hvor mye som er målt i `#wardriving`, og hvilke repeatere som hørte det.
- Ny kommando [`!batteri`](kommandoer/nettet.md#batteri): spenning og oppetid for observere, og for repeatere der eieren deler tallene.
- [Del batteriet til din egen repeater](repeater.md#del-batteri), og få varsel privat når det er lavt. Krever MeshCore 1.19.
- `!node` viser strøk, kommune og koordinater for repeatere, slik eieren har satt dem på kartet. Aldri for personlige noder, og aldri adresser.
- `!node` viser også høyden, når repeateren først ble hørt, plassen i trafikk, om klokka er feil, og signalet mellom naboene.
- `!repeater` tar også navnet på en repeater: `!repeater NO-1234 Eksempel`.
- Skriver du `!help` i `#bot`, får du også en kort oversikt [privat](kommandoer/andre-boter.md).
- `!dekning` og `!spor` svarer raskere: boten venter 10 og 8 sekunder på målingene, mot 20 og 12 før.
- Spør du om en node, får du også tips om `!repeater` for de nærmeste.
- [Råd om å sette opp repeater](repeater.md): utstyr og pris, batteri i kulda, plassering og kanaler. Temaene kom fra spørsmål i kanalene.
- Lagrer [spørsmål fra kanalene uten navn](personvern.md#laering) i 30 dager, for å lære hva den bør kunne svare på.
- `!dekning` viser [naboene dine](kommandoer/din-node.md#rekkevidde) det siste døgnet, med signal der det er målt.
- Svarene slutter med 💡 og et forslag til neste spørsmål når det er plass. Det blir ingen ekstra meldinger.
- Forklarer hvorfor [få meldinger når Sverige](meshcore.md#sverige).
- Boten heter nå **🤖 no-oslo-bot** i kanalene. Du kan fortsatt skrive `@no-oslo-bot`.
- Boten har fått sitt eget bilde.
- Svarer privat på [spørsmål i `Public`](regler.md#public) om MeshCore-nettet. Skriver aldri i kanalen der.
- Ny kommando `!observer`: hvordan du [deler det noden hører](meshcore.md#observer) med CoreScope, og får din egen node på kartet.
- [`!tilfluktsrom`](kommandoer/fare.md#tilfluktsrom) viser koordinater du kan trykke på i MeshCore-appen, og virker uten internett. Forslag fra en bruker i `#bot`.
- Skriv `@no-oslo-bot ping`, `sti` eller `status`, så får du [svaret i kanalen](kommandoer/andre-boter.md#navn-forst).
- Mer i hvert svar i kanalen: `!vær` viser hvor kaldt det føles og morgendagen, `!fare` hva det ikke er varsel om, `!regn` når neste nedbør kommer, og `!luft` når lufta er renest. Tillegg tas med når det er plass.
- Spørsmål om [dekning](kommandoer/nettet.md#dekning) får en lenke til dekningskartet privat, åpnet på stedet du nevner eller der du er. Boten forstår flere måter å spørre på.
- Sier fra privat når du skriver i `#bot` med et [scope som ikke passer](meshcore.md#feil-scope) stedet, med lenke til riktig oppsett.
- `!scope` anbefaler hvilket scope du bør bruke der du er, forklarer hvordan du endrer det, forstår postnummer og sammenligner to scope.
- [Andre boters kommandoer](kommandoer/andre-boter.md): mer utfyllende private svar på `!ping`, `!sti`, `!status`, `!meg` og flere, med sjekk av noden din.
- Sier fra privat når klokka i noden din går feil, eller scopet stopper meldingene.
- Rådet om scope i Oslo er nå `no-ost`, ikke `no-oslo`, fordi flere repeatere slipper det gjennom.
- Boten sender et advert hver sjette time, så flere kan få private svar.
- Nytt, inspirert av meshcore-bot: `!regn`, `!fly`, `!hf`, `!prefiks`, `!solcelle` og `følg` for varsel om repeatere.
- Svarene kommer raskere og kolliderer sjeldnere med spørsmålet på lufta.
- `!rekord` heter nå `!lengst`, fordi en annen bot har `!rekord`.
- Ny kommando `!nye` for repeatere som nettopp er satt opp.
- Ny kommando `!feil` med nettstatus, sjekk av egen node og oppskrifter.
- Sjekk av nye noder folk forteller om i `#oslo` og `#ostlandet`.
- Tall fra meshlink.no om dekning, regioner, lufttid og vekst.
- Ett tips i uken i `#bot`, mandager kl. 12.
- «Mente du …?» sendes bare på direkte melding, ikke i `#bot`.
- Rettet: Finse, Trysil, Galdhøpiggen og flere andre navn ga feil sted, også for `!fare`.
- `!rekkevidde` viser hvor mange km den siste meldingen nådde på det meste, også privat.
- Forstår «i helgen» og steder som Aker brygge i vanlige setninger.
- Denne dokumentasjonen, og `!om` som viser vei hit.

## 29. desember 2026

- `!spor`, `!utvid`, `!rekord`, `!puls`, `!helse` og `!meg`.
- Private svar på spørsmål i `#oslo` og `#ostlandet`.
- Forstår flere formuleringer og synonymer.

## 28. desember 2026

- Boten svarer når noen spør. De faste sendingene morgen og kveld ble fjernet.
