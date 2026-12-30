# Vær og himmel

## Vær { #vaer }

```text title="Eksempler"
!vær Hamar
!vær Hamar i morgen
!vær Hamar lørdag
!vær Hamar i helgen
!vær Nes, Ringsaker
```

Du får temperatur og vind nå, og en kort beskrivelse av resten av dagen. Etter kl. 18 får du været i morgen i stedet for resten av dagen. Varselet rekker omtrent ni dager fram, og gjelder steder i Norge.

«I helgen» gir været for lørdag.

```text title="!vær Bergen i morgen"
[bot] Bergen tor 31.12 ☁
Skyet hele dagen. 2 til 4°, tørt, vind 4 m/s.
```

Privat: «Trenger jeg paraply?», «Blir det snø på Hamar i morgen?», «Hvor kaldt er det i Tromsø?»

## Regn de neste minuttene { #regn }

```text title="!regn Bergen"
[bot] 🌧 Bergen: regn nå, 0,4 mm i timen
Opphold ca. kl. 12:15
▃▃▂▁▁▁▁▁▅▆▆▆ fram til 13:35
```

Bygger på radaren til MET, og er mer presist enn varselet for de neste par timene. Hver søyle er ti minutter. Er det kaldt nok, står det snø i stedet for regn.

Privat: «Regner det snart i Moss?»

## Timevarsel { #timevarsel }

```text title="!timevarsel Hamar"
[bot] Timevarsel Hamar ons 30.12
☁ -5° 10
⛅ -5° 11
⛅ -4° 12
🌤 -3° 13
☀ -3° 14-15
🌙 -4° 16
☁ -3° 17-18
```

Like timer slås sammen, og nedbør vises i millimeter. Rekker omtrent to døgn fram.

## Sol og måne { #sol }

```text title="!sol Tromsø"
[bot] 🌅 Tromsø i dag
Mørketid, sola kommer ikke opp
🌗 Halvmåne, fullmåne ca. 22.1.
```

Privat: «Når går sola ned i Bergen?», «Når er det fullmåne?»

## Nordlys { #nordlys }

```text title="!nordlys Tromsø"
[bot] 🌌 Nordlys Tromsø i kveld: trolig skjult av skyer
Skydekke 77 %, for skyet
Ventet Kp 3,3 (NOAA)
```

Et grovt anslag ut fra ventet Kp, breddegrad og skydekke. Privat får du også skydekket time for time utover kvelden.

## Luft { #luft }

```text title="!luft Oslo"
[bot] Luft Oslo nå: 🟢 lite forurensning
Ikke verre det neste døgnet
Varsel fra MET
```

Er det ventet mer forurensning, står det når det blir verst og hva det er mest av.

## Fly { #fly }

```text title="!fly Tromsø"
[bot] ✈ Nærmest Tromsø: SAS4412 (A20N)
8,2 km ↙, 850 moh, 326 km/t
Kilde: adsb.lol
```

Det nærmeste flyet i lufta, med retning, høyde og fart. Privat får du de neste på lista. Dataene kommer fra frivillige mottakere, så ikke alle fly vises. Militære fly og registreringen til private fly tas ikke med.

## Kortbølge { #hf }

```text title="!hf"
[bot] 📻 HF nå: middels forhold
SFI 111, Kp 3,3, litt urolig
Kilde: NOAA. Grovt anslag
```

For radioamatører. Privat får du et grovt anslag per bånd, dag og natt. Det gjelder kortbølge, ikke MeshCore, som bruker 869 MHz.
