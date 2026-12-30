# MeshCore i Norge

## Radioinnstillinger { #radioinnstillinger }

| Innstilling | Verdi |
|---|---|
| Preset | EU/UK (Narrow) |
| Frekvens | 869,618 MHz |
| Båndbredde | 62,5 kHz |
| Spreading factor | 8 |
| Coding rate | 8 |
| Default path hash size | 2 byte |

Alle fire radioverdiene må være like hos alle for at nodene skal høre hverandre. Sett på antennen **før** du slår på noden.

## Scope { #scope }

Et scope avgrenser hvor langt meldingen din sendes videre. En repeater sender bare videre de scopene den selv er satt opp med. Meldinger uten scope sendes videre der repeateren tillater det.

Av 18 repeatere rundt Oslo med kjent oppsett 30. desember 2026 slapp så mange gjennom:

| Scope | Repeatere |
|---|---|
| `no` | 12 |
| `no-ost` | 11 |
| `no-oslo` | 8 |
| `oslo` | 0 |

Bruk altså ikke `oslo`. Med `no-ost` eller `no` når du trolig lengst. `!scope` og et sted gir dagens tall.

Scope settes per kanal: åpne kanalen i appen, og velg **Set Region Scope**. Setter du opp en repeater, hjelper [konfiguratoren til MeshNO](https://meshno.github.io/) deg med regionene.

## Path hash { #path-hash }

Hver repeater legger igjen starten på nøkkelen sin i meldingen. Med 1 byte deler mange repeatere samme verdi, og ruten kan ikke leses sikkert. Velg **2 byte** under *Default path hash size*.

## Klokka i noden { #klokka }

Meldinger og adverts merkes med tidspunktet fra noden. Går klokka feil, kan advertene dine bli avvist av andre noder, og meldinger kan havne i feil rekkefølge.

Klokka kan nullstilles når noden mister strømmen. Den stilles igjen når du kobler noden til MeshCore-appen. Skriv `!tid` eller `!ping` i `#bot`, så sier no-oslo-bot privat fra hvis den går mer enn 45 sekunder feil.

## Kanaler

| Kanal | Bruk |
|---|---|
| `#bot` | Spør botene |
| `#test` | Test signalet |
| `#oslo`, `#ostlandet` | Prat i området |
| `#wardriving` | Måling av dekning |
| `Public` | Felles for alle |

## Mer å lese

- [MeshCore](https://meshcore.io/)
- [OsloFjordMesh CoreScope](https://corescope.eth0.no/): pakker og noder direkte
- [meshlink.no](https://meshlink.no/): kart, dekning og statistikk
- [LA3T om MeshCore](https://www.la3t.no/meshcore/)
