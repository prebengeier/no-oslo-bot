# Personvern

MeshCore-kanaler med åpne navn, som `#bot`, `#oslo` og `Public`, kan leses av alle. Regn med at det du skriver der, er offentlig. Private meldinger til boten behandles strengere.

## Hva som lagres { #lagring }

| Hva | Lagres | Hvor lenge |
|---|---|---|
| Spørsmål til boten i `#bot` | Tid, navn på avsender, tekst, scope og svaret i kanalen | 30 dager |
| Spørsmål til boten i `#test`, med `!` eller `@no-oslo-bot` først | Det samme. Andre meldinger i `#test` lagres ikke | 30 dager |
| Private spørsmål | Tid og type spørsmål. **Ikke** navn, tekst eller svar | 30 dager |
| Svar sendt privat | Lagres ikke | |
| Posisjonen din | Lagres ikke | |
| `stopp` | Starten på den offentlige nøkkelen din, så boten husker valget | Til du skriver `start` |
| Råd om scope | Starten på den offentlige nøkkelen din, scopet og tiden, så du ikke får samme råd igjen | Fjernes når et nytt råd sendes etter 30 dager |
| Repeatere du følger | Starten på den offentlige nøkkelen din og navnet på repeaterne | Til du skriver `slutt å følge` |
| Repeatere du [deler batteriet til](#batteri) | Starten på den offentlige nøkkelen din, navnet på repeateren, lesepassordet og målingene | Målinger i 30 dager. Alt slettes når du skriver `slutt å dele` |
| Svar i `#oslo`, `#ostlandet` og `Public` | Starten på den offentlige nøkkelen, for å telle mot grensen | Til midnatt |
| Andre spørsmål i `#bot`, `#oslo`, `#ostlandet` og `Public` | Tid, kanal, teksten og om boten forsto den. **Ikke** hvem som spurte | 30 dager |
| Vanlig prat, og meldinger til en bestemt person | Lagres ikke | |

Alt lagres på maskinen boten kjører på.

## Spørsmål som lagres for å gjøre boten bedre { #laering }

Boten husker hva folk lurer på i de åpne kanalene, så den kan lære å svare på mer.

- Bare meldinger med spørsmålstegn, eller som begynner med `!`.
- Navnet ditt lagres ikke. Posisjoner, telefonnumre og nøkler byttes ut, og av lenker beholdes bare nettstedet.
- Meldinger med `@` til en bestemt person lagres ikke.
- Har du skrevet `stopp`, lagres ingenting fra deg.

Boten endrer seg ikke av seg selv. Den som driver den, ser på listen og legger til svar.

## Posisjon { #posisjon }

- Boten bruker posisjonen din når du skriver `her`, eller spør privat uten å nevne et sted. Det gjelder også når du spør om dekningen der du er i `#oslo` eller `#ostlandet`.
- Spør du om dekning, kan du få en kartlenke som inneholder posisjonen din. Den sendes bare til deg.
- Deler noden din posisjon, brukes den. Ellers kan boten anslå området grovt ut fra hvilke repeatere som hørte meldingene dine i de åpne kanalene.
- Skriver du i `#bot` med et [scope som ikke passer stedet](regler.md#feil-scope), sammenligner boten det med posisjonen noden din deler. Du får beskjed privat, med en lenke som inneholder posisjonen din.
- Svaret går bare privat, og du får beskjed når den delte posisjonen er brukt.
- Boten svarer aldri på hvor andre personer er. `!node` viser ikke hvor personlige noder befinner seg.

!!! tip "Vil du ikke dele posisjonen?"
    Slå av deling av posisjon i MeshCore-appen, og send et nytt advert.

## Batteri og lesepassord { #batteri }

Dette gjelder bare deg som selv har [meldt på en repeater](repeater.md#del-batteri).

- Lesepassordet lagres **lesbart** på maskinen boten kjører på, fordi boten må logge inn på nytt for hver måling. Den som driver boten, kan derfor se det.
- Bare `ro.password` godtas. Admin- og gjestepassord avvises og lagres ikke.
- Meldinger med passord lagres ikke i databasen eller loggen. Skriver du passordet i en åpen kanal, kan likevel alle lese det der. Da må du bytte det.
- Tallene er bare for deg til du skriver `batteri for alle`.

Tall fra observere hentes fra CoreScope, der de alt er åpne. De lagres ikke, bortsett fra når de står i et svar i `#bot`.

## Målinger i #wardriving { #malinger }

`!målinger` henter meldingene fra CoreScope, der de alt er åpne, og regner ut summer. Boten viser aldri navn, koordinater eller tidspunkter, og prøver ikke å tolke kodene i meldingene. En repeater nevnes bare når minst to ulike noder har nådd den. Selve målingene lagres ikke.

## Det boten leser fra meldingen din

Når du skriver i `#bot`, ser boten veien meldingen tok, signalet, scopet og klokka i noden. Det brukes til å svare på `!spor`, `@no-oslo-bot ping` og lignende, og ligger bare i minnet til boten startes på nytt. Hvem som hørte meldingen, slås opp hos OsloFjordMesh, der det er åpent for alle.

## Hvem får se spørsmålet ditt?

- **Stedsnavn** sendes til tjenesten som svarer, for eksempel MET eller Entur, uten navnet ditt.
- **Språkmodellen** kjører lokalt på samme maskin. Spørsmål sendes ikke til en skytjeneste for kunstig intelligens.
- **Den som driver boten,** kan se det som lagres i tabellen over, og får varsel når noen omtaler boten eller den som driver den i de åpne kanalene.

## Slå av

Skriv `stopp` til boten privat. Se [Når boten svarer](regler.md#stopp). Ønsker du noe slettet, si fra i en [sak på GitHub](https://github.com/prebengeier/no-oslo-bot/issues). Ikke skriv noe privat der, for sakene er offentlige.
