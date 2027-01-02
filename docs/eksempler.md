# Eksempler

Her er spørsmål boten forstår, sortert etter hva du lurer på. Alle er prøvd mot boten.

- **Privat** skriver du dem akkurat slik.
- **I `#bot`** setter du `@no-oslo-bot` foran, eller bruker kommandoen i høyre kolonne.

Du trenger ikke skrive helt likt. «Blir det regn i Moss?» og «Trenger jeg paraply i Moss?» gir samme svar. Svarene på siden er ekte, fra 30. desember 2026.

## Skal jeg ta med paraply?

| Spør om | Kommando |
|---|---|
| Trenger jeg paraply i Bergen i morgen? | `!vær Bergen i morgen` |
| Blir det snø på Hamar i helgen? | `!vær Hamar i helgen` |
| Hvor kaldt er det i Tromsø? | `!vær Tromsø` |
| Hvor mye blåser det på Hvaler? | `!vær Hvaler` |
| Når slutter det å regne i Moss? | `!timevarsel Moss` |
| Regner det snart i Moss? | `!regn Moss` |

```text title="Når slutter det å regne på Hvaler?"
[bot] Timevarsel Hvaler ons 30.12
🌤 0° 10-11
🌫 1° 12
☁ 2° 13
🌧 2° 14 0,5 mm
☁ 3° 15
🌧 3° 16 0,9 mm
```

## Hva skjer på himmelen?

| Spør om | Kommando |
|---|---|
| Når går sola ned i Bergen? | `!sol Bergen` |
| Når blir det lyst på Hamar? | `!sol Hamar` |
| Når er det fullmåne? | `!sol` |
| Kan jeg se nordlys i Tromsø i kveld? | `!nordlys Tromsø` |
| Er det mye svevestøv i Oslo? | `!luft Oslo` |
| Hvilket fly er over Sinsen? | `!fly Sinsen` |
| Hvordan er forholdene på HF? | `!hf` |

```text title="Når går sola ned i Bergen?"
[bot] 🌅 Bergen i dag
Opp 09:45, ned 15:37. Dagen er 5 t 52 min
🌗 Halvmåne, fullmåne ca. 22.1.
1 min lengre dagen etter
```

## Rekker jeg bussen?

| Spør om | Kommando |
|---|---|
| Når går bussen fra Sinsen? | `!avgang Sinsen` |
| Neste trikk fra Majorstuen | `!avgang Majorstuen` |
| Hvordan kommer jeg fra Sinsen til Oslo S? | `!reise Sinsen til Oslo S` |
| Går det båt fra Aker brygge til Nesoddtangen? | `!reise Aker brygge til Nesoddtangen med båt` |
| Tog fra Oslo S til Drammen | `!reise Oslo S til Drammen med tog` |
| Hvor lang tid tar det å kjøre fra Oslo til Hamar? | `!reise Oslo til Hamar med bil` |
| Gå fra Sinsen til Majorstuen | `!reise Sinsen til Majorstuen med gange` |

```text title="Hvordan kommer jeg fra Sinsen til Oslo S?"
[bot] Sinsen T → Oslo S
🚇 5 10:56 → 11:10
🚌 31 10:59 → 11:19
🚊 18 10:54 → 11:25
🚆 RE30 11:18 → 11:32
```

```text title="Privat får du resten"
[bot] 🏁 Først framme, 11:10
10:56 🚇 5 Sinsen (spor 2) → Jernbanetorget
🚶 340 m
```

## Er det trygt i fjellet?

| Spør om | Kommando |
|---|---|
| Er det skredfare på Finse? | `!fare Finse` |
| Er det fare for flom på Voss? | `!fare Voss` |
| Er det meldt uvær i Ålesund? | `!fare Ålesund` |
| Hvor er nærmeste tilfluktsrom i Bergen? | `!tilfluktsrom Bergen` |

```text title="Er det skredfare på Voss?"
[bot] Farevarsel Voss
🟠 Snøskred nivå 3 av 5 nå
🟡 Snøskred nivå 2 av 5 tor
Kilde: MET, NVE
```

```text title="!fare Moss"
[bot] 🟢 Moss
Ingen varsler: vær, flom, jordskred
Kilde: MET, NVE
```

!!! warning "Sjekk alltid kilden før en tur"
    Boten er et hjelpemiddel, ikke en turleder. Les varselet på [varsom.no](https://www.varsom.no/) før du går i skredterreng.

## Hva er nytt?

| Spør om | Kommando |
|---|---|
| Hva er siste nytt? | `!nyheter` |
| Hva skjer i Trondheim? | `!nyheter Trondheim` |

## Når jeg fram på nettet?

| Spør om | Kommando |
|---|---|
| Hvem hører meg? | `!rekkevidde` |
| Hva er rekkevidden min? | `!rekkevidde` |
| Hvilken vei gikk meldingen min? | `!spor` |
| Vis statistikken min | `@no-oslo-bot meg` |
| Hvor mye er målt med wardriving? | `!målinger` |

## Hvorfor virker det ikke?

| Spør om | Kommando |
|---|---|
| Er det noe galt med nettet? | `!feil` |
| Meldingene mine kommer ikke fram | `!feil` |
| Hvorfor får jeg ikke svar? | `!feil motta` |
| Private meldinger kommer ikke fram | `!feil privat` |
| Repeateren min virker ikke | `!feil repeater` |

Skriver du `@no-oslo-bot ping` i `#bot`, får du også privat beskjed om [feil i oppsettet](kommandoer/andre-boter.md#sjekk), som scope som stopper meldingene eller en klokke som går feil.

```text title="!feil sende"
[bot] 📤 INGEN HØRER DEG
1. Sitter antennen på?
2. 869,618 MHz, BW 62,5, SF 8, CR 8
3. Prøv uten scope
4. Gå til et vindu
```

## Hvor bør repeateren stå?

| Spør om | Kommando |
|---|---|
| Hvor trengs det flere repeatere? | `!utvid` |
| Hvor bør vi sette opp repeater ved Hamar? | `!utvid Hamar` |
| Er Røverkollen et godt sted for en repeater? | `!høyde Røverkollen` |
| Når radioen fra Grefsenkollen til Nesoddtangen? | `!sikt Grefsenkollen til Nesoddtangen` |
| Har dere dekning i Sandvika? | `!dekning Sandvika` |
| Er det dekning her? | `!dekning her` |
| Dekningskart for Trysil | `!dekning Trysil` |
| Hvilke repeatere er nær Moss? | `!repeater Moss` |
| Hvor mye strøm gir et solcellepanel på Hamar? | `!solcelle Hamar` |
| Hvilke prefikser er ledige? | `!prefiks` |

```text title="!utvid Askim"
[bot] 🗼 Nær Askim, så mange flere får dekning:
1,9 km Nylendeåsen, 179 moh: 19 300
2,5 km Svinekleåsen, 148 moh: 19 200
```

```text title="Når radioen fra Røverkollen til Sinsen?"
[bot] Røverkollen til Sinsen, 8,0 km
❌ Terrenget er 59 m for høyt, 4,5 km ut
Antenner 3 m, uten trær og hus
```

## Hvordan står det til med nettet?

Batteriet til en node ser du med `!batteri Liartoppen`, når [tallene er delt](kommandoer/nettet.md#batteri).

| Spør om | Kommando |
|---|---|
| Hvor mange repeatere finnes det? | `!nett` |
| Når på døgnet er det mest aktivitet? | `!puls` |
| Hvem nådde lengst i dag? | `!lengst` |
| Hvilke repeatere er nede? | `!helse` |
| Hvilke repeatere er nye? | `!nye` |

```text title="Når på døgnet er det mest aktivitet?"
[bot] 📊 Siste døgn: 794 meldinger
▄▂▂▂▅▃▄▅▆▇▇█
Kl. 00 til 24, travlest 22-24
```

## Jeg er ny på MeshCore

| Spør om | Kommando |
|---|---|
| Hvilken frekvens bruker vi? | `!oppsett` |
| Hvilket scope skal jeg bruke? | `!scope` |
| Hvilken region skal jeg bruke i Larvik? | `!scope Larvik` |
| Hvordan sette region for 3256? | `!scope 3256` |
| Skal jeg bruke eu eller europe? | `!scope eu europe` |
| Hvordan virker scope? | `!scope forklar` |
| Hvilke kanaler finnes? | `!kanaler` |
| Hvordan deler jeg data med CoreScope? | `!observer` |
| Hva koster en repeater? | `!råd utstyr` |
| Tåler batteriet kulda? | `!råd batteri` |
| Får jeg lov til å sette opp repeater på taket? | `!råd plassering` |
| Hvordan legger jeg til flere kanaler? | `!råd kanal` |
| Hva kan du hjelpe med? | `!hjelp` |

## Om boten selv

| Spør om | Kommando |
|---|---|
| Hvem har laget deg? | `!om` |
| Er du en AI? | `!om` |
| Hva lagrer du om meg? | `!hjelp boten` |

## Fire vanlige situasjoner

??? example "Du skal på hyttetur"
    ```text
    !vær Trysil i helgen
    !fare Trysil
    !reise Oslo til Trysil med bil
    !sol Trysil
    ```

??? example "Du har flyttet antennen"
    Skriv begge i `#bot` før og etter, og sammenlign:

    ```text
    !rekkevidde
    !spor
    ```

??? example "Du har satt opp en repeater"
    Fortell om den i `#oslo` eller `#ostlandet`, med navnet noden har. Boten sjekker om nettet hører den. Du kan også gjøre det selv:

    ```text
    @no-oslo-bot node NO-0000 Eksempel
    !feil repeater
    !nye
    ```

    Har den MeshCore 1.19, kan boten [følge med på batteriet](repeater.md#del-batteri).

    Vil du ha beskjed hvis den blir taus, skriver du `følg` og navnet til boten privat.

??? example "Du er på farten og deler posisjonen"
    Skriv privat til boten:

    ```text
    vær her
    avgang her
    Hvordan kommer jeg til Oslo S?
    ```

## Det den ikke kan svare på

| Spørsmål | Hvorfor |
|---|---|
| Priser, kjøp og meninger | Den har ingen kilde for det |
| Strømprisen | Ikke lagt inn |
| Vær utenfor Norge | Steder slås opp i Kartverkets register |
| Skriv et dikt, eller svar med en bestemt tekst | Den setter bare sammen svar fra kildene |
| Hvor en person er | Av hensyn til [personvernet](personvern.md#posisjon) |

Savner du noe? Foreslå det i en [sak på GitHub](https://github.com/prebengeier/no-oslo-bot/issues).
