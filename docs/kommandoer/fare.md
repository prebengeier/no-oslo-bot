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
[bot] 🛡 Tilfluktsrom nær Moss:
0,2 km Blinken/ Jeløgata 3, 1000 pl.
59.4338,10.6548
```

Det nærmeste offentlige tilfluktsrommet kommer i kanalen, og flere på direkte melding. Tallene er koordinater. MeshCore-appen gjør dem om til en lenke fra versjon 1.45, så du kan trykke på dem og se stedet på kartet.

**Virker uten internett.** Både tilfluktsrommene og stedsnavnene til bosteder i hele landet ligger lagret hos boten. Den trenger fortsatt strøm der den står, og at nettet av repeatere virker.

!!! warning "Listen er fra 2019"
    Den kommer fra DSB og kan være utdatert. Finn ut hvor du skal før du trenger det.
