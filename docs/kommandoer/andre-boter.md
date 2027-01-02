# Andre boters kommandoer

Flere boter lytter i `#bot` og `#test`. Kommandoer som `!ping` og `!sti` hører til dem. no-oslo-bot svarer **ikke** på disse, verken i kanalen eller privat, med mindre du velger den:

- Skriv [navnet først](#navn-forst) i kanalen, som `@no-oslo-bot ping`.
- Skriv til boten på direkte melding, som `ping`. Da trengs verken navn eller utropstegn.

## Svar i kanalen { #navn-forst }

Skriv navnet først, så får du hovedsvaret i `#bot`, og resten privat. Det virker også når noden din ikke kjenner boten.

```text title="@no-oslo-bot ping"
[bot] 🏓 Pong, Eksempel! 2 hopp til meg, SNR 7 dB
📏 Nådde 56 repeatere, maks 89 km
Via Eksempel A > Eksempel B
```

Det samme gjelder `@no-oslo-bot sti`, `status`, `radio`, `tid` og de andre. `meg` og `whoami` svares alltid privat.

`!spor` og `!rekkevidde` er botens egne kommandoer, og gir svar i kanalen uten navnet.

## Eksempel: ping

*Navnene er byttet ut.*

```text title="1. Forbindelsen"
[bot] 🏓 Pong! 1 hopp til meg, SNR 8 dB
📏 Nådde 33 repeatere, maks 113 km
Via Eksempel A
```

```text title="2. Hvem som hørte deg"
[bot] 📶 2 hørte deg direkte:
Eksempel B
Eksempel C
```

```text title="3. Sjekk av noden din"
[bot] 🔧 Noden din
⚠️ Scope oslo stopper i repeaterne, bruk no-ost
⚠️ Klokka går 7 min for sakte. Koble til appen
```

## Hva du får

| Skriv `@no-oslo-bot` og | Svar |
|---|---|
| `help`, `help reise` | Kort om hva no-oslo-bot kan, eller eksempler på ett tema |
| `ping` | Hopp og signal til boten, hvor langt du nådde, hvem som hørte deg direkte, og en sjekk av noden din |
| `sti`, `path`, `zoom`, `rute`, `test` | Veien med navn, rekkevidde og kart, og hvem som hørte deg direkte |
| `naboar`, `naboer`, `mt` | Alle som hørte deg direkte, og de lengst unna |
| `status` | Om nettet virker, og en sjekk av noden din |
| `finn`, `node` og et navn | Sist hørt, trafikk, sted med koordinater (bare repeatere), høyde, alder, klokke, dekning, regioner, kart og naboer med signal |
| `whoami` | Det nettet vet om din egen node, og en sjekk av oppsettet |
| `region`, `region Drammen` | Scopet du brukte, og hvilke repeaterne slipper gjennom |
| `meg` | [Dine tall](din-node.md#meg) for det siste døgnet |
| `rekord` | Dagens lengste melding, og din egen lengste |
| `siste` | Travleste repeatere nå, og de som nettopp er satt opp |
| `radio` | Radioinnstillingene for Norge, og en sjekk av noden din |
| `tid` | Klokka, og om noden din går riktig |

`finn` og `node` viser aldri hvor personlige noder befinner seg.

## Sjekken av noden din { #sjekk }

| Melding | Hva du gjør |
|---|---|
| ⚠️ 1 byte per hopp, velg 2 | Endre [path hash](../meshcore.md#path-hash) i appen |
| ⚠️ Scope oslo stopper i repeaterne | Bytt til [`no-ost` eller `no`](../meshcore.md#scope) |
| ⚠️ Klokka går feil | Koble noden til appen, så [stilles klokka](../meshcore.md#klokka) |
| ✅ | Alt ser bra ut |

Sjekken bygger på meldingen du nettopp sendte. Ingenting av den lagres.

## Får du ikke det private svaret?

Noden din må kjenne no-oslo-bot. Se [Få svar på direkte melding](../kom-i-gang.md#fa-svar-pa-direkte-melding).
