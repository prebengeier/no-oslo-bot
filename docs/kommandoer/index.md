# Kommandoer

I `#bot` skriver du kommandoene med `!`. På direkte melding kan du skrive dem uten, eller spørre med vanlige ord. Se [Eksempler](../eksempler.md) for spørsmål i vanlig språk.

## Alle kommandoene

| Kommando | Svar | Side |
|---|---|---|
| `!vær Hamar` | Været nå og resten av dagen | [Vær](vaer.md) |
| `!regn Moss` | Nedbør de neste par timene | [Vær](vaer.md#regn) |
| `!timevarsel Hamar` | Time for time, omtrent to døgn | [Vær](vaer.md#timevarsel) |
| `!sol Tromsø` | Sol opp og ned, og månen | [Vær](vaer.md#sol) |
| `!nordlys Tromsø` | Sjansen for nordlys i kveld | [Vær](vaer.md#nordlys) |
| `!luft Oslo` | Luftforurensning | [Vær](vaer.md#luft) |
| `!fly Sinsen` | Nærmeste fly i lufta | [Vær](vaer.md#fly) |
| `!hf` | Forhold på kortbølge | [Vær](vaer.md#hf) |
| `!avgang Sinsen` | Neste avganger | [Reise](reise.md#avgang) |
| `!reise Sinsen til Oslo S` | Reiseforslag | [Reise](reise.md#reise) |
| `!fare Finse` | Varsler om vær, flom og skred | [Fare](fare.md#fare) |
| `!tilfluktsrom Moss` | Nærmeste offentlige tilfluktsrom | [Fare](fare.md#tilfluktsrom) |
| `!nyheter`, `!nyheter Bergen` | Saker fra NRK | [Nyheter](nyheter.md) |
| `!rekkevidde` | Hvem som hørte deg | [Din node](din-node.md#rekkevidde) |
| `!spor` | Veien meldingen din tok | [Din node](din-node.md#spor) |
| `!feil` | Er det nettet eller meg? | [Din node](din-node.md#feil) |
| `!meg` | Dine egne tall, bare privat | [Din node](din-node.md#meg) |
| `!repeater Moss` | Nærmeste aktive repeatere | [Nettet](nettet.md#repeater) |
| `!dekning Moss` | Repeatere rundt et sted | [Nettet](nettet.md#dekning) |
| `!nye`, `!nye Moss` | Repeatere som nettopp er satt opp | [Nettet](nettet.md#nye) |
| `!utvid Hamar` | Gode steder for en ny repeater | [Nettet](nettet.md#utvid) |
| `!solcelle Hamar` | Strøm fra et panel gjennom året | [Nettet](nettet.md#solcelle) |
| `!prefiks`, `!prefiks 2F` | Ledige prefikser, eller hvem som bruker ett | [Nettet](nettet.md#prefiks) |
| `følg Holmenkollen` | Varsel når en repeater blir taus. Bare privat | [Din node](din-node.md#folg) |
| `!sikt A til B` | Om terrenget gir fri radiosikt | [Nettet](nettet.md#sikt) |
| `!høyde Røverkollen` | Høyde og sikt til repeatere | [Nettet](nettet.md#hoyde) |
| `!nett`, `!puls`, `!lengst`, `!helse` | Tall om nettet | [Nettet](nettet.md#statistikk) |
| `!scope`, `!kanaler`, `!oppsett` | Oppsett og kanaler | [Nettet](nettet.md#oppsett) |
| `!hjelp`, `!hjelp reise` | Oversikt, eller eksempler på et tema | |
| `!om` | Lenke til denne dokumentasjonen. Du kan også spørre «hvem har laget deg?» | [Slik virker den](../slik-virker-den.md#hvem) |

## Hjelp på et tema

Skriv `!hjelp` og et av ordene for å få eksempler:

`vær` `himmel` `luft` `avgang` `reise` `fare` `tilfluktsrom` `nyheter` `mesh` `rekkevidde` `spor` `feil` `statistikk` `repeater` `utvid` `terreng` `scope` `kanaler` `oppsett` `boten`

## Gode triks

- **Bare stedsnavnet:** `!tønsberg` gir «Mente du !vær Tønsberg?».
- **Flere steder med samme navn:** Legg til kommunen, som `!vær Nes, Ringsaker`.
- **Dager:** `i morgen`, `i overmorgen`, `i helgen` og ukedager virker for `!vær` og `!timevarsel`.
- **Uten sted** gjelder mange av svarene Oslo. Deler du posisjonen, får du svaret for der du er på direkte melding.

## Det andre boter svarer på { #andre-boter }

Kommandoer som `!ping`, `!zoom`, `!path`, `!rute`, `!test`, `!mt`, `!naboer`, `!node`, `!whoami`, `!sti`, `!finn`, `!region`, `!status`, `!meg`, `!siste`, `!rekord`, `!radio` og `!tid` hører til andre boter på nettet. De svarer i kanalen. no-oslo-bot skriver ikke der, men kan sende deg et utfyllende svar privat.

| Kommando | Privat svar |
|---|---|
| `!ping` | Hopp og signal til boten, hvor mange repeatere og km du nådde, hvem som hørte deg direkte, og en sjekk av noden din |
| `!sti`, `!path`, `!zoom`, `!rute` | Veien med navn, km og kart, og hvem som hørte deg direkte |
| `!naboar`, `!mt` | Alle som hørte deg direkte, og de lengst unna |
| `!status` | Om nettet virker, og en sjekk av noden din |
| `!finn`, `!node` og et navn | Sist hørt, trafikk, dekning, regioner, naboer og kart |
| `!whoami` | Det samme for din egen node, med sjekk av oppsettet |
| `!region`, `!region Drammen` | Scopet du brukte, og hvilke repeaterne slipper gjennom |
| `!meg` | Dine tall for det siste døgnet |
| `!rekord` | Dagens lengste melding, og din egen lengste |
| `!siste` | Travleste repeatere nå, og de som nettopp er satt opp |
| `!radio`, `!tid` | Radioinnstillinger eller klokka, med sjekk av noden din |

Sjekken av noden ser på 1 byte per hopp, scope som stopper meldingene, og om **klokka i noden går feil**. Du får høyst tre meldinger, med det viktigste først.
