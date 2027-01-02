# Din node

## Rekkevidde { #rekkevidde }

`!rekkevidde` eller `!dekning` i `#bot` viser hvor langt akkurat den meldingen nådde, og hvem som hørte den:

```text title="Svar"
[bot] 📶 30 repeatere, maks 108 km: Eksempel A
👂 4 naboer siste døgn: Eksempel B +8 dB, Eksempel C, Eksempel D +1
```

- **Første linje** gjelder meldingen du nettopp sendte: hvor mange repeatere som sendte den videre, og den fjerneste.
- **Naboer** er de som har hørt deg direkte, uten hjelp fra andre, i de siste meldingene dine det siste døgnet.
- **dB** er signalet hos naboen. Høyere er bedre, og verdier under 0 kan også virke fint. Tallet vises bare når naboen selv rapporterer til OsloFjordMesh, så det mangler ofte.

På direkte melding kan du spørre «Hva er rekkevidden min?» eller «Hvem hører meg?». Da får du hvor langt den siste meldingen din i de åpne kanalene nådde. Deler du posisjonen, måles alt derfra:

```text title="Hva er rekkevidden min? (privat)"
[bot] 📏 Siste melding: maks 91 km, Eksempel A
🟢 Stabilt: 8,5 km, Eksempel B
🔴 Lengst direkte: 12,1 km, Eksempel C
```

| Tall | Betydning |
|---|---|
| Maks | Repeateren lengst unna som sendte den siste meldingen videre, med hjelp fra de andre |
| Stabilt | Den fjerneste som tar imot minst halvparten av meldingene **rett fra deg** |
| Lengst direkte | Den fjerneste som har tatt imot noe rett fra deg det siste døgnet |

Privat får du også en lenke til dekningskartet, åpnet der du er.

Deler du ikke posisjonen, måles maks fra den nærmeste repeateren som hørte deg direkte.

## Spor { #spor }

`!spor` viser veien meldingen din tok: lengde, scope, repeaterne underveis og en lenke til kartet.

```text title="Svar"
[bot] @[Navnet ditt] ~8 km · scoped: no-ost
Repeater A > Repeater B
Kart: https://tinyurl.com/…
```

Private meldinger kan ikke spores. Skriv `!spor` i `#bot` først.

## Feilsøking { #feil }

`!feil` svarer på om det er nettet eller deg:

```text title="Svar i #bot"
[bot] 🟢 Nettet virker som normalt
4 337 pakker siste time
47 av 53 lyttere er på
4 repeatere rundt Oslo er tause
```

| Farge | Betydning |
|---|---|
| 🟢 | Trafikken og antall lyttere er som vanlig |
| 🟡 | Klart mindre trafikk enn snittet for døgnet, eller mange lyttere er borte |
| 🔴 | Boten får ikke kontakt med OsloFjordMesh. Radionettet kan virke likevel |

Privat får du en sjekk av din egen node: når den sist ble hørt, hvor mange repeatere som hører den direkte, og advarsler om oppsettet.

Oppskrifter steg for steg:

| Kommando | Når |
|---|---|
| `!feil sende` | Ingen hører deg |
| `!feil motta` | Du hører ingen |
| `!feil privat` | Private meldinger kommer ikke fram |
| `!feil repeater` | Repeateren din er taus |

## Dine tall { #meg }

`@no-oslo-bot meg`, eller `meg` på direkte melding, viser hvor mange meldinger du har sendt det siste døgnet og hvor langt de nådde. Svaret kommer **bare privat**, aldri i kanalen.

## Få varsel når en repeater blir taus { #folg }

Skriv dette til boten på **direkte melding**:

```text
følg Holmenkollen
```

| Skriv | Virkning |
|---|---|
| `følg` og et navn eller en kode | Du får beskjed når ingen lyttere har hørt repeateren på 12 timer, og når den er tilbake |
| `følger` | Lista di |
| `slutt å følge Holmenkollen` | Fjerner den fra lista |
| `slutt å følge` | Fjerner alle |

- Du kan følge opptil tre repeatere, og får én beskjed per hendelse, mellom kl. 8 og 22.
- Bare repeatere og rom kan følges, aldri personlige noder.
- Er det lytterne som er nede, sier boten ikke fra.
