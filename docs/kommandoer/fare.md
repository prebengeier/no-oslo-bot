# Fare og beredskap

## Farevarsler { #fare }

```text title="!fare Finse"
[bot] Farevarsel Finse (Ulvik)
🟠 Snøskred nivå 3 av 5 nå
🟡 Snøskred nivå 2 av 5 tor
Kilde: MET, NVE
```

Boten sjekker farevarsler for vær fra MET, og flom, jordskred og snøskred fra NVE.

| Svar | Betydning |
|---|---|
| 🟢 Ingen varsler | Kildene som står i svaret, er sjekket uten funn |
| 🟡 🟠 🔴 | Varselets nivå, alvorligst først |
| «Fikk ikke sjekket …» | En kilde svarte ikke. Det betyr **ikke** at det er trygt |

!!! warning "Se på kommunen i svaret"
    Mange steder har samme navn, og noen navn mangler i Kartverkets register. Kommunen står i parentes når den heter noe annet enn stedet. Stemmer den ikke, legg til kommunen: `!fare Nes, Ringsaker`.

Snøskred vurderes ikke overalt. Står det ikke blant det som er sjekket, har NVE ikke noe varsel for området. Sjekk alltid [varsom.no](https://www.varsom.no/) før en tur i skredterreng.

## Tilfluktsrom { #tilfluktsrom }

```text title="!tilfluktsrom Moss"
[bot] Tilfluktsrom nær Moss (DSB 2019):
0,2 km Blinken/ Jeløgata 3, 1000 pl.
0,7 km Parkeringshus Piasenteret/…, 450 pl.
```

De nærmeste offentlige tilfluktsrommene med avstand og antall plasser. Listen er fra DSB og ligger lagret hos boten.
