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

## Scope og region { #scope }

Et scope, også kalt region, sier hvor langt meldingen din skal gå. En repeater sender bare videre de scopene den selv er satt opp med. Meldinger uten scope sendes videre der repeateren tillater det.

### Hvilket bør jeg bruke? { #anbefaling }

| Du vil nå | Bruk |
|---|---|
| Østlandet, også Oslo | `no-ost` |
| Hele Norge | `no` |
| Vestlandet, Midt-Norge, Sørlandet eller Nord-Norge | `no-vest`, `no-midt`, `no-sor` eller `no-nord` |
| Europa | `europe` |
| Et sted der få repeatere har tatt i bruk scope | Uten scope |

**Bruk ikke `oslo`.** Ingen kjente repeatere slipper det gjennom.

Det varierer mye fra sted til sted. Spør boten om ditt:

```text title="!scope Oslo"
[bot] 🏷 Oslo: bruk no-ost
16 av 25 repeatere nær slipper det gjennom
Andre: no 17, europe 15, no-oslo 4, no-03 4, oslo 0
```

```text title="!scope Larvik"
[bot] 🏷 Larvik: send uten scope
17 av 25 repeatere nær har ikke vist at de slipper scope gjennom
```

*Tall fra 30. desember 2026.* Boten anbefaler det smaleste scopet som når nesten like mange som det beste, for det sparer lufta. Har minst halvparten av repeaterne ikke vist at de slipper noe scope gjennom, anbefaler den å sende uten.

### Slik endrer du det { #endre-scope }

**I appen, per kanal:**

1. Åpne kanalen.
2. Velg **Set Region Scope**.
3. Skriv scopet, for eksempel `no-ost`. La feltet stå tomt for å sende uten.

**Med ferdige kanaler:** [MeshNO](https://meshno.github.io/) lager kanaler med riktig scope for stedet ditt. Velg *Companion*, finn stedet og trykk *Open in app*, eller skann koden. Privat sender boten deg en lenke som alt er stilt inn på stedet du spurte om.

**I en repeater:** Velg *New repeater* eller *Existing repeater* hos [MeshNO](https://meshno.github.io/). Legg inn alle nivåene som gjelder stedet, for eksempel `europe`, `no`, `no-ost` og `no-39` i Larvik.

### Beskjed når scopet ikke passer { #feil-scope }

Skriver du i `#bot` med et scope som ikke passer stedet noden din deler, får du beskjed **på direkte melding**:

```text title="Scope oslo, fra en node i Oslo"
[bot] ⚠️ Scope oslo: ingen av 25 repeatere nær deg slipper det gjennom.
👉 Set Region Scope på kanalen: no-ost
```

Så kommer en lenke til MeshNO som er stilt inn på posisjonen din, med kanalene klare til å åpnes i appen. Når boten sier fra, står i [Når boten svarer](regler.md#feil-scope).

### Navnene { #scope-navn }

| Nivå | Eksempel |
|---|---|
| Europa | `europe` |
| Landet | `no` |
| Landsdel | `no-ost`, `no-vest`, `no-midt`, `no-sor`, `no-nord` |
| Fylke | `no-39` for Vestfold, etter fylkesnummeret |
| Kommune eller by | `no-3909` for Larvik, eller `no-alesund` |

`eu` og `europe` er to ulike scope. Begge ble sendt videre av 80 repeatere den siste uken i 2026, men MeshNO bruker `europe`.

## Del det noden hører { #observer }

[CoreScope](https://corescope.eth0.no/) hos OsloFjordMesh viser hvor meldinger går. Tallene kommer fra frivillige med en **observer**: en node med internett som sender alt den hører videre. Skriv `!observer` i `#bot`, eller spør «Hvordan deler jeg data med CoreScope?».

| Innstilling | Verdi |
|---|---|
| MQTT-megler | `meshqtt.eth0.no` |
| Port | `1883` |
| Transport | TCP, uten TLS |
| Innlogging | Ingen |
| IATA | Flyplasskoden nærmest deg, for eksempel `OSL`, `TRF`, `SVG`, `BGO` eller `TRD` |

*Megleren står på forsiden til CoreScope. Sjekket 30. desember 2026.*

### Med RemoteTerm

1. Åpne **Settings** og velg **MQTT & Automation**.
2. Legg til **Community MQTT/meshcoretomqtt**.
3. Sett **Broker Host** til `meshqtt.eth0.no` og **Broker Port** til `1883`.
4. Sett **Transport** til `TCP`, slå av TLS, og sett **Authentication** til `None`.
5. Fyll inn **Region Code (IATA)**. La **Packet Topic Template** stå som den er.

### Med observer-fastvare

For noder med wifi, som Heltec V3 og V4. Fastvaren gjør noden til en repeater eller et rom, ikke en vanlig node for appen. Legg inn fastvaren fra [MeshCore Observer](https://observer.gessaman.com/), og skriv dette i konsollen:

```text
set wifi.ssid NettverketDitt
set wifi.pwd PassordetDitt
set mqtt.iata OSL
set mqtt3.preset custom
set mqtt3.server meshqtt.eth0.no
set mqtt3.port 1883
```

### Sjekk at det virker

Etter noen minutter skal noden stå i [listen over observere](https://corescope.eth0.no/#/observers).

!!! note "Dette blir synlig for alle"
    Navnet på noden, det den hører, og posisjonen hvis noden deler den. Data sendes uten kryptering til megleren. Private meldinger er fortsatt kryptert.

### Få din egen node på kartet { #paa-kartet }

Da trenger du ikke MQTT. Noder og meldinger kommer på CoreScope av seg selv når en observer hører dem. Send et **flood advert**. Noden vises på kartet bare hvis den deler posisjon.

## Hvorfor når få meldinger Sverige? { #sverige }

Broen er tynn. Svenske meldinger kommer hit nesten bare via repeateren SE1427-HunneboRpt i Hunnebostrand, over ledd på 76 til 126 km.

| Målt 30. desember 2026 i `Public` og `#test` | |
|---|---|
| Norske meldinger | 717 |
| Hørt av en lytter i Sverige | 10 |
| Lyttere i Sverige med kjent posisjon | 3 |

- **Norske meldinger når kysten.** Folk i Hunnebostrand melder at de ser mange av dem. Om de går videre til Göteborg, vet vi ikke, for det er få lyttere der. «Ikke sett» betyr derfor ikke «ikke fram».
- **Send uten scope.** Svenske repeatere har trolig ikke `no` eller `no-ost`, så slike meldinger stopper der. I målingen krysset ingen meldinger med scope.
- **Lange ledd er ustabile.** De kan virke bedre den ene veien enn den andre, og varierer med været.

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
| `#wardriving` | Måling av dekning. Se summene med [`!målinger`](kommandoer/nettet.md#malinger) |
| `Public` | Felles for alle |

## Mer å lese

- [MeshCore](https://meshcore.io/)
- [OsloFjordMesh CoreScope](https://corescope.eth0.no/): pakker og noder direkte
- [meshlink.no](https://meshlink.no/): kart, dekning og statistikk
- [LA3T om MeshCore](https://www.la3t.no/meshcore/)
