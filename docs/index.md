# no-oslo-bot

![Boten som en smilende snakkeboble med antenne, foran åser og fjord](assets/logo.svg){ width=160 }

En svarbot på [MeshCore](https://meshcore.io/)-nettet rundt Oslo. Den svarer på spørsmål om vær, reise, farevarsler, nyheter og selve radionettet, over LoRa og uten at du trenger mobilnett.

```text title="Spør i #bot"
!vær Hamar
```

```text title="Svar"
[bot] Hamar
Nå 🌙 -6°, vind 2 m/s
I dag: klart fram til kvelden, deretter snø. -6 til -1°, 1,3 mm.
```

## Kort fortalt

- **Svarer når du spør.** I `#bot` starter du med `!` eller `@no-oslo-bot`. På direkte melding skriver du helt vanlig.
- **Kort i kanalen, resten privat.** Kanalen får én melding med det viktigste. Detaljene kommer til deg.
- **Sjekker noden din.** `!feil` og `@no-oslo-bot ping` gir deg beskjed om feil i oppsettet.
- **Forstår vanlig norsk.** Du trenger ikke kunne kommandoene, og skrivefeil går ofte bra.
- **Bygger på åpne kilder.** Svarene hentes fra MET, NVE, Entur, Kartverket, NRK, OsloFjordMesh, meshlink.no og [flere](kilder.md). En språkmodell skriver aldri svaret.

## Hvor vil du begynne?

| Side | Innhold |
|---|---|
| [Kom i gang](kom-i-gang.md) | Still ditt første spørsmål, i kanalen eller privat |
| [Eksempler](eksempler.md) | Rundt 60 spørsmål du kan stille, sortert etter situasjon |
| [Kommandoer](kommandoer/index.md) | Alt boten kan, med eksempler |
| [Når boten svarer](regler.md) | Reglene for når den får sende, og når den tier |
| [Personvern](personvern.md) | Hva som lagres, og hvordan du slår den av |
| [Slik virker den](slik-virker-den.md) | Fra radiomelding til svar |
| [MeshCore i Norge](meshcore.md) | Radioinnstillinger, scope og path hash |
| [Spørsmål og svar](faq.md) | Får du ikke svar? Begynn her |

!!! warning "Ikke en nødtjeneste"
    Boten er et hobbyprosjekt og trenger strøm og internett der den står. Er den nede, får du ikke svar. Bruk [varsom.no](https://www.varsom.no/) og [yr.no](https://www.yr.no/) når det gjelder sikkerhet, og ring 110, 112 eller 113 i en nødsituasjon.
