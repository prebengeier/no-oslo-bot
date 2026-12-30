# Din node

## Rekkevidde { #rekkevidde }

`!rekkevidde` eller `!dekning` i `#bot` viser hvilke repeatere som hørte akkurat den meldingen:

```text title="Svar"
[bot] 📶 Videresendt av 51 repeatere
Direkte: NO-0000 Eksempel +4
Lengst: NO-0001 Eksempel, 107 km
```

På direkte melding kan du spørre «Hva er rekkevidden min?» eller «Hvem hører meg?». Da ser boten på de siste meldingene dine i de åpne kanalene. Deler du posisjonen, får du avstander i kilometer.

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

`!meg` viser hvor mange meldinger du har sendt det siste døgnet og hvor langt de nådde. Svaret kommer **bare privat**, aldri i kanalen.
