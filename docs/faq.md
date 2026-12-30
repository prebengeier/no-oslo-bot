# Spørsmål og svar

## Jeg får ikke svar i #bot

1. Starter meldingen med `!` eller `@no-oslo-bot`? Uten det tier boten.
2. Heter kanalen nøyaktig `#bot`?
3. Skriv `!rekkevidde`. Ser du ikke noe svar, når du trolig ikke fram. Prøv ved et vindu, høyere opp eller uten scope.
4. Har noen nettopp spurt om det samme, får du svaret privat i stedet.
5. Boten kan være nede. Den trenger strøm og internett der den står.

## Jeg får svar i kanalen, men ikke privat

Nodene må kjenne hverandre. Send et flood advert, og skriv til boten direkte. Mislyktes en privat melding, venter boten opptil et døgn før den prøver igjen av seg selv. Skriver du til den, prøver den med en gang.

Boten sender selv et advert hver sjette time, så nye noder får den som kontakt etter hvert.

## Hvorfor svarer den ikke i kanalen på !ping?

Fordi andre boter alt gjør det. Du får i stedet et mer utfyllende svar privat. Se [Andre boters kommandoer](kommandoer/andre-boter.md).

## Hvorfor finner den ikke batteriet til repeateren?

Repeatere sender ikke batteriet sitt åpent. Boten har bare tall fra observere, og fra repeatere der eieren har [meldt seg på](repeater.md#del-batteri). Se [Batteri og oppetid](kommandoer/nettet.md#batteri).

## Hvilket scope skal jeg bruke?

På Østlandet `no-ost`, og `no` for hele landet. Bruk ikke `oslo`. Skriv `!scope` og stedet ditt for et råd som gjelder der du er. Se [Scope og region](meshcore.md#scope).

## Boten sier at klokka mi går feil

Koble noden til MeshCore-appen, så stilles den. Se [Klokka i noden](meshcore.md#klokka).

## Hvorfor fikk jeg en privat melding fra boten?

Du stilte trolig et spørsmål i `#oslo` eller `#ostlandet`, fortalte om en ny node, eller skrev `!ping` eller lignende i `#bot`. Skriv `stopp` for å slippe. Se [Når boten svarer](regler.md).

## Boten fant feil sted

Legg til kommunen, som `!vær Nes, Ringsaker`. Kommunen boten valgte, står i parentes i svaret når den heter noe annet enn stedet.

## Virker den ved strømbrudd?

Bare så lenge boten selv har strøm. Uten internett virker [`!tilfluktsrom`](kommandoer/fare.md#tilfluktsrom), men ikke vær, reise, nyheter eller farevarsler. Regn ikke med den i en krise. MeshCore-nettet kan fortsatt virke mellom noder med batteri.

## Er det en KI som svarer?

Nei. En lokal språkmodell kan hjelpe til med å *forstå* spørsmålet, men svaret settes sammen av kode med tall fra [kildene](kilder.md). Se [Slik virker den](slik-virker-den.md#hva-sprakmodellen-gjr-og-ikke-gjr).

## Hvem har laget den, og kan jeg få koden?

Se [Hvem har laget den?](slik-virker-den.md#hvem) Koden er ikke offentlig foreløpig.

## Kan boten få en ny funksjon?

Foreslå det gjerne i en [sak på GitHub](https://github.com/prebengeier/no-oslo-bot/issues), eller skriv det i `#bot`.
