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
| `@no-oslo-bot meg` | Dine egne tall, bare privat | [Din node](din-node.md#meg) |
| `!repeater Moss` | Nærmeste aktive repeatere | [Nettet](nettet.md#repeater) |
| `!dekning Moss` | Repeatere rundt et sted | [Nettet](nettet.md#dekning) |
| `!målinger` | Hvor mye som er målt i `#wardriving` | [Nettet](nettet.md#malinger) |
| `!nye`, `!nye Moss` | Repeatere som nettopp er satt opp | [Nettet](nettet.md#nye) |
| `!utvid Hamar` | Gode steder for en ny repeater | [Nettet](nettet.md#utvid) |
| `!solcelle Hamar` | Strøm fra et panel gjennom året | [Nettet](nettet.md#solcelle) |
| `!prefiks`, `!prefiks 2F` | Ledige prefikser, eller hvem som bruker ett | [Nettet](nettet.md#prefiks) |
| `!batteri Liartoppen` | Batteri og oppetid, når tallene er delt | [Nettet](nettet.md#batteri) |
| `del batteri` | Del batteriet til din egen repeater. Bare privat | [Repeater](../repeater.md#del-batteri) |
| `følg Holmenkollen` | Varsel når en repeater blir taus. Bare privat | [Din node](din-node.md#folg) |
| `!sikt A til B` | Om terrenget gir fri radiosikt | [Nettet](nettet.md#sikt) |
| `!høyde Røverkollen` | Høyde og sikt til repeatere | [Nettet](nettet.md#hoyde) |
| `!nett`, `!puls`, `!lengst`, `!helse` | Tall om nettet | [Nettet](nettet.md#statistikk) |
| `!scope Larvik` | Hvilket scope du bør bruke, og hvordan du endrer det | [MeshCore](../meshcore.md#scope) |
| `!råd utstyr` | Råd om utstyr, batteri i kulda, plassering og kanaler | [Repeater](../repeater.md) |
| `!observer` | Del det noden hører med CoreScope | [MeshCore](../meshcore.md#observer) |
| `!kanaler`, `!oppsett` | Kanaler og radioinnstillinger | [Nettet](nettet.md#oppsett) |
| `!hjelp`, `!hjelp reise` | Oversikt, eller eksempler på et tema | |
| `!om` | Lenke til denne dokumentasjonen. Du kan også spørre «hvem har laget deg?» | [Slik virker den](../slik-virker-den.md#hvem) |

## Hjelp på et tema

Skriv `!hjelp` og et av ordene for å få eksempler:

`vær` `himmel` `luft` `avgang` `reise` `fare` `tilfluktsrom` `nyheter` `mesh` `rekkevidde` `spor` `feil` `statistikk` `repeater` `utvid` `terreng` `scope` `råd` `telemetri` `observer` `kanaler` `oppsett` `boten`

## Gode triks

- **Se etter 💡.** Er det plass, slutter svaret med et forslag til noe annet du kan spørre om.
- **Bare stedsnavnet:** `!tønsberg` gir «Mente du !vær Tønsberg?» på direkte melding.
- **Flere steder med samme navn:** Legg til kommunen, som `!vær Nes, Ringsaker`.
- **Dager:** `i morgen`, `i overmorgen`, `i helgen` og ukedager virker for `!vær` og `!timevarsel`.
- **Uten sted** gjelder mange av svarene Oslo. Deler du posisjonen, får du svaret for der du er på direkte melding.

## Det andre boter svarer på { #andre-boter }

`!ping`, `!sti`, `!status`, `!finn`, `!meg`, `!rekord` og flere hører til andre boter på nettet, og de svarer i kanalen. Skriv `@no-oslo-bot ping` for å få svar fra no-oslo-bot i stedet, med rekkevidde, hvem som hørte deg og en sjekk av noden din.

Se [Andre boters kommandoer](andre-boter.md) for eksempler og hele lista.
