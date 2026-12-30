# Nettet

## Repeatere nær et sted { #repeater }

`!repeater Moss` gir de nærmeste repeaterne som har vært aktive det siste døgnet, med avstand.

## Dekning rundt et sted { #dekning }

```text title="!dekning Moss"
[bot] 📶 Moss: 8 aktive repeatere innen 5 km
Nærmest: NO-0000 Eksempel, 0,8 km
Test der: !dekning i #bot
```

Dette er avstand til repeatere, ikke en måling av signalet. Den sikreste testen er å skrive `!dekning` i `#bot` når du er på stedet.

## Nye repeatere { #nye }

`!nye` gir de sist oppdagede repeaterne i Norge, og `!nye Moss` de som er innen 60 km. Tallet på naboer viser om de har fått kontakt med nettet.

## Hvor trengs det flere? { #utvid }

```text title="!utvid Hamar"
[bot] 🗼 Nær Hamar, så mange flere får dekning:
15,0 km Høyde ved Starum, 313 moh: 9 000
31 km Lauvhøgda, 709 moh: 5 100
```

Tallet er hvor mange flere mennesker som får dekning ute, beregnet ut fra terreng og folketall. Forslagene ble regnet ut 29. desember 2026 og dekker Sør-Norge. Test stedet med en node først, og spør grunneieren.

## Radiosikt { #sikt }

```text title="!sikt Grefsenkollen til Nesoddtangen"
[bot] Grefsenkollen til Nesoddtangen, 13,6 km
✅ Fri sikt, minst 13 m klaring
Antenner 3 m, uten trær og hus
```

Er det ikke sikt, står det hvor mye som mangler, og privat hvor mye du må løfte antennene:

```text title="!sikt Røverkollen til Sinsen, privat"
[bot] Røverkollen 401 moh
Sinsen 101 moh
Trangest 4,5 km ut, trenger 16 m klaring
Løft begge antennene 75 m
```

Beregningen tar med terreng, jordkrumning og 60 % av første Fresnel-sone. Trær og bygninger er ikke med, og avstanden kan være opptil 200 km.

## Høyde { #hoyde }

`!høyde Røverkollen` viser høyden over havet, og hvor mange av repeaterne i nærheten terrenget gir fri sikt til.

## Statistikk { #statistikk }

| Kommando | I kanalen | Privat i tillegg |
|---|---|---|
| `!nett` | Aktive repeatere og noder | De travleste, og dekningen i hele landet |
| `!puls` | Når på døgnet det skrives mest | Per kanal, og hvor opptatt lufta er |
| `!rekord` | Meldingen som nådde lengst siste døgn | De neste på lista |
| `!helse Moss` | Repeatere som har vært tause i over et døgn | Resten av lista |

«Taus» betyr at ingen lytter har hørt repeateren. Den kan være nede, flyttet eller bare utenfor hørevidde.

## Oppsett { #oppsett }

| Kommando | Svar |
|---|---|
| `!scope`, `!scope Drammen` | Hvilke regioner repeaterne der slipper gjennom |
| `!kanaler` | Kanalene som har vært i bruk den siste uken |
| `!oppsett` | Radioinnstillingene for Norge |

Mer om dette under [MeshCore i Norge](../meshcore.md).
