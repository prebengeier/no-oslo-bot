# Når boten svarer

Lufta deles av alle på nettet. Derfor er utgangspunktet at boten tier, og at den bare sender når reglene under er oppfylt. Er det tvil, sender den ingenting.

## Hvor den svarer

| Sted | Hva som skal til | Hva kanalen får |
|---|---|---|
| `#bot` | Meldingen starter med `!` eller `@no-oslo-bot` | Én kort melding |
| `#test` | Meldingen starter med `!` eller `@no-oslo-bot`. «test» og «Selvtest» får aldri svar | Én kort melding |
| Direkte melding | At du skriver til den | Ingenting |
| `#oslo`, `#ostlandet` | [Den strenge regelen](#streng-regel) er oppfylt | Ingenting |
| `#oslo`, `#ostlandet` | Noen forteller om en [ny node](#nye-noder) | Én kort melding |
| `Public` | Et spørsmål [om MeshCore-nettet](#public) | Ingenting |
| Andre kanaler | Svarer aldri | Ingenting |

Alle meldinger fra boten starter med `[bot]` og er på høyst 130 byte.

## Når et spørsmål i #oslo og #ostlandet får svar (streng regel) { #streng-regel }

Ingen har bedt boten om noe i disse kanalene. **Alle** kravene må være oppfylt:

1. Meldingen har et spørsmålstegn og er mellom 8 og 140 tegn.
2. Den er ikke rettet til en annen med `@`, har ingen lenke og er ikke en kommando.
3. Den ser ikke ut til å være stilt til én bestemt person, for eksempel med «du» eller «din».
4. Den handler om noe boten kan svare på.
5. Den nevner et sted som finnes, når temaet krever det.
6. Boten kjenner noden til den som spør, så svaret kan sendes privat.
7. Personen har ikke skrevet `stopp`, og har ikke nådd grensen på ti svar i døgnet.

Språkmodellen brukes ikke her. Svaret går **bare på direkte melding**.

## Spørsmål i Public { #public }

I `Public` svarer boten bare **på direkte melding**, og bare på spørsmål om selve nettet: scope og region, deling av data, kanaler, radioinnstillinger, dekning, repeatere, råd om utstyr og plassering, sikt og høyde. Reglene er de samme som i `#oslo`, men strengere:

- Høyst tre svar i døgnet til hver.
- Vær, reise, nyheter og lignende svarer den ikke på der.
- Spørsmål til en bestemt person eller gruppe lar den være.

Eksempler den svarer på: «Hvilket scope skal jeg bruke?», «Hvor finner jeg oversikt over kanaler?» og «Kan noen se denne meldingen?».

## Nye noder { #nye-noder }

Forteller noen i `#oslo` eller `#ostlandet` at en node eller repeater er satt opp, sjekker boten om nettet hører den. Kanalen får én kort melding, og eieren får tallene privat.

| Situasjon | I kanalen | Privat |
|---|---|---|
| Noden er hørt | Når den ble hørt, og antall naboer | Trafikk, dekning, naboer og råd om oppsettet |
| Noden er ikke hørt ennå | At den ikke er hørt, og hva du kan gjøre | Sjekkliste |
| Uklart hvilken node det er | Ingenting | Spørsmål om navnet |
| Planer, spørsmål om andres noder og lignende | Ingenting | Ingenting |

Hver node omtales høyst én gang i måneden i kanalen, og det sendes høyst tre slike meldinger i døgnet.

## Scope som ikke passer { #feil-scope }

Skriver du i `#bot` med et scope som ikke passer stedet, sier boten fra [på direkte melding](meshcore.md#feil-scope), aldri i kanalen. Det gjelder når scopet hører til en annen landsdel eller et annet fylke, eller når få eller ingen av repeaterne nær deg slipper det gjennom.

- Noden din må dele posisjon. Unntaket er scope `oslo`, som ingen kjente repeatere slipper gjennom.
- Bare én node kan ha navnet ditt, og boten må ha den som kontakt.
- Du får beskjed høyst én gang i måneden om samme scope. Boten sender høyst ti slike i døgnet til sammen.
- Sender du uten scope, eller med et scope boten ikke kjenner, sier den ingenting.

## Ukens tips

Mandager kl. 12 kan boten sende ett tips i `#bot` om hva den kan hjelpe med, med lenke hit. Det er det eneste den skriver i en kanal uten at noen har skrevet noe først.

- Tipset hoppes over når boten har svart i kanalen de siste to timene.
- Det sendes ikke etter kl. 12.10, og aldri mer enn én gang i uken.

## Annet den sender av seg selv

- **Advert:** Hver sjette time, så nye folk kan få private svar.
- **Varsel om repeatere:** Bare privat til dem som selv har skrevet [`følg`](kommandoer/din-node.md#folg).
- **Målinger:** To ganger i døgnet, mellom kl. 8 og 22, til repeatere der eieren har [delt batteriet](repeater.md#del-batteri). Eieren får beskjed privat når spenningen er lav.

## Tidspunkter

Boten venter rundt fem sekunder før den svarer, så svaret ikke kolliderer med spørsmålet på lufta. `!dekning` og `!spor` venter 8–10 sekunder, så lytterne rekker å melde fra. Hører ingen lyttere svaret, sendes det én gang til etter rundt 20 sekunder. Private svar kommer etter meldingen i kanalen.

## Det andre boter svarer på

På [`!ping`, `!sti` og lignende](kommandoer/andre-boter.md) skriver boten ikke i kanalen, med mindre du [skriver `@no-oslo-bot` først](kommandoer/andre-boter.md#navn-forst). Ellers svarer den privat, når alt dette er oppfylt:

1. Boten kjenner noden din, og bare én node har navnet ditt.
2. Du har ikke skrevet `stopp`.
3. Du har fått færre enn ti slike svar det siste døgnet.

Svaret kommer omtrent 16 sekunder etter spørsmålet, så de andre botene får svare først. Kommer det ikke fram, sier boten ingenting i kanalen heller. Første gang på et døgn får du også beskjed om hvordan du slår det av.

## Grenser

| Grense | Verdi |
|---|---|
| Svar i alt | 250 i døgnet |
| Spørsmål fra samme person i `#bot` | 6 på ti minutter |
| Spørsmål fra samme person privat | 15 på ti minutter |
| Samme spørsmål i kanalen | Hvert femte minutt, hvert minutt for reise, avganger og rekkevidde |
| Pause mellom to svar i kanalen | Minst 10 sekunder |
| Private meldinger per spørsmål | Normalt høyst 4, og 3 for andre boters kommandoer |
| Repeatere som måles | 3 per person, 20 i alt |
| Forslag av typen «Mente du …?» | 15 i døgnet, bare privat |

Har noen andre nettopp fått det samme svaret i kanalen, får du det privat i stedet.

Får boten ikke kvittering på en privat melding, venter den et døgn før den prøver å svare deg privat på noe du skriver i en kanal. Skriver du til den direkte, prøver den med en gang.

## Slå den av { #stopp }

Skriv `stopp` til boten på direkte melding. Da svarer den ikke lenger på det du skriver i `#oslo`, `#ostlandet` og `Public`, eller på `!ping` og lignende, den gir deg ikke råd om scope, og den [lagrer ikke spørsmålene dine](personvern.md#laering) fra kanalene. Skriv `start` for å angre.
