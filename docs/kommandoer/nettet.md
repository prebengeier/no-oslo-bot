# Nettet

## Repeatere nær et sted { #repeater }

`!repeater Moss` gir de nærmeste repeaterne som har vært aktive det siste døgnet, med avstand.

## Dekning rundt et sted { #dekning }

```text title="!dekning Moss"
[bot] 📶 Moss: 8 aktive repeatere innen 5 km
Nærmest: NO-0000 Eksempel, 0,8 km
Test der: !dekning i #bot
```

På direkte melding får du også de nærmeste repeaterne og en lenke til dekningskartet hos [meshlink.no](https://meshlink.no/kart/?vis=dekning), åpnet på stedet:

```text title="Privat"
[bot] 🗺 Dekningskart for Moss:
https://meshlink.no/kart/?vis=dekning#@59.4340,10.6577,11
```

Nevner du ikke noe sted, som i «Er det dekning her?», åpnes kartet der noden din er. Da kommer lenken bare privat. Kjenner ikke boten posisjonen din, får du kartet over hele landet. Du får det samme når du spør om dekning i `#oslo` og `#ostlandet`, med spørsmålstegn.

Kartet er beregnet ut fra terreng. Tallene i meldingen er avstand til repeatere. Ingen av delene er en måling av signalet. Den sikreste testen er å skrive `!dekning` i `#bot` når du er på stedet.

## Målinger fra #wardriving { #malinger }

```text title="!målinger"
[bot] 📏 #wardriving siste uke: 2 289 målinger fra 41 noder
Hørt direkte oftest av:
1. Sjøla
2. Nordhue
3. Spongdal
```

I `#wardriving` sender folk korte målinger mens de er på farten. Boten teller dem og ser hvilke repeatere som hørte dem direkte. Privat får du flere repeatere, med andel, og en lenke til dekningskartet hos meshlink.no.

- **Hele landet:** Tallene gjelder alt OsloFjordMesh har hørt, også utenfor Oslo.
- **Et utvalg:** Repeaterne regnes ut fra opptil 200 målinger, jevnt fordelt over uken.
- **Ikke et mål på kvalitet:** En repeater kommer høyt når mange har målt i nærheten av den.
- **Ikke for et bestemt sted:** De fleste målingene viser ikke hvor de er sendt fra. Bruk `!dekning Moss` for et sted.

Boten viser aldri hvem som har målt, eller hvor de har vært. Se [Personvern](../personvern.md#malinger).

## Batteri og oppetid { #batteri }

```text title="!batteri Liartoppen"
[bot] 🔋 NO-4130 Liartoppen
4,14 V
Meldt nå nettopp
⏱ Oppe i 31 døgn
📟 Heltec V3
```

Svaret kommer i `#bot`. Tallene har to kilder:

| Kilde | Hvilke noder | Hva du får |
|---|---|---|
| CoreScope | Noder som er [observere](../meshcore.md#observer) | Spenning, oppetid og modell |
| Eieren selv | Repeatere der eieren har [delt batteriet](../repeater.md#del-batteri) med alle | Spenning, endring siste døgn, temperatur og oppetid |

De fleste repeatere er ingen av delene, og da finnes det ingen tall. Observere som er registrert som personlige noder, vises ikke.

- **Spenningen** sier ikke hvor mange prosent som er igjen. Det kommer an på batteritypen.
- **«Trolig i lader»** står når spenningen er over 4,25 V.
- **Temperaturen** er som regel fra brikken i noden, ikke lufta ute.

`!batteri` alene viser hvem som har delt tallene sine.

## Nye repeatere { #nye }

`!nye` gir de sist oppdagede repeaterne i Norge, og `!nye Moss` de som er innen 60 km. Tallet på naboer viser om de har fått kontakt med nettet.

## Hvor trengs det flere? { #utvid }

```text title="!utvid Hamar"
[bot] 🗼 Nær Hamar, så mange flere får dekning:
15,0 km Høyde ved Starum, 313 moh: 9 000
31 km Lauvhøgda, 709 moh: 5 100
```

Tallet er hvor mange flere mennesker som får dekning ute, beregnet ut fra terreng og folketall. Forslagene ble regnet ut 29. desember 2026 og dekker Sør-Norge. Test stedet med en node først, og spør grunneieren.

## Strøm fra solcelle { #solcelle }

```text title="!solcelle Hamar"
[bot] 🔆 10 W panel, Hamar
Per døgn i des: 4,2 Wh
Svakest des 4,2 Wh, best april 24 Wh
```

Hvor mye strøm et loddrett panel mot sør gir i snitt per døgn. Skriv en annen størrelse til slutt, som `!solcelle Hamar 20W`. Privat får du alle månedene.

Tallet er et snitt for 2001 til 2025, og en fjerdedel er trukket fra for tap. Skygge fra fjell, trær og snø er **ikke** med. Batteriet må klare flere mørke døgn på rad.

## Prefikser { #prefiks }

`!prefiks 2F` viser hvilke norske repeatere som har en nøkkel som starter på 2F. `!prefiks` alene viser hvilke som er ledige. Det betyr mest for dem som bruker 1 byte per hopp. Med [2 byte](../meshcore.md#path-hash) er prefikser sjelden delt.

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
| `!lengst` | Meldingen som nådde lengst siste døgn | De neste på lista |
| `!helse Moss` | Repeatere som har vært tause i over et døgn | Resten av lista |

«Taus» betyr at ingen lytter har hørt repeateren. Den kan være nede, flyttet eller bare utenfor hørevidde.

## Oppsett { #oppsett }

| Kommando | Svar |
|---|---|
| `!scope Larvik`, `!scope 3256` | Hvilket scope du bør bruke der, og hvordan du endrer det |
| `!scope eu europe` | Hvilket av to scope som når lengst |
| `!scope forklar` | Hva scope er |
| `!kanaler` | Kanalene som har vært i bruk den siste uken |
| `!oppsett` | Radioinnstillingene for Norge |

Mer om dette under [MeshCore i Norge](../meshcore.md).
