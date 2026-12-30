# Slik virker den

## Fra radiomelding til svar

1. **Radio.** En vanlig MeshCore-node med companion-fastvare tar imot meldinger og gir dem til boten over Bluetooth.
2. **Regler.** Boten sjekker om den i det hele tatt [får lov til å svare](regler.md).
3. **Tolkning.** Spørsmålet gjøres om til en kommando, i denne rekkefølgen:
    1. faste kommandoer, som `!vær Hamar`
    2. mønstre for vanlige setninger og skrivefeil
    3. emner og synonymer
    4. en lokal språkmodell, bare når du skriver direkte til boten og resten ikke ga svar
4. **Oppslag.** Kommandoen henter ferske tall fra [kildene](kilder.md).
5. **Svar.** Teksten settes sammen av kode, deles i meldinger på høyst 130 byte og sendes.
6. **Kontroll.** Hører ingen lyttere svaret i `#bot`, sendes den samme pakken én gang til. De som alt har fått den, får den ikke to ganger.

## Hva språkmodellen gjør, og ikke gjør

Modellen er `gemma4:e4b` og kjører lokalt med Ollama. Den velger en kommando og et sted, og ikke noe mer.

- Den **skriver aldri svaret** du får.
- Stedet den velger, må stå i spørsmålet ditt.
- Den kan ikke styre hva boten sender. Ber du boten om å skrive noe bestemt, svarer den at det kan den ikke.

## Teknikk

| Del | Løsning |
|---|---|
| Språk | Python |
| Radio | [meshcore](https://github.com/meshcore-dev/meshcore_py) for Python, over Bluetooth |
| Språkmodell | Ollama, lokalt |
| Database | DuckDB, med sletting etter 30 dager |
| Meldingslengde | Høyst 130 byte. Æ, ø og å teller to, og de fleste symboler tre til fire |
| Path hash | 2 byte per hopp, så ruten kan spores |
| Scope | Svarer i samme scope som spørsmålet når det er kjent |

## Sikkerhet

- Boten kjører i en sandkasse som bare slipper gjennom det den trenger: Bluetooth, språkmodellen og en fast liste med nettsteder.
- Den kan ikke lese andre filer på maskinen, starte programmer eller endre sin egen kode.
- Meldinger fra nettet behandles som tekst å tolke, aldri som instrukser.
- Den svarer ikke andre boter, så det ikke kan gå i ring.

## Hvem har laget den? { #hvem }

Boten er et hobbyprosjekt laget og drevet av [prebengeier](https://github.com/prebengeier), med hjelp fra Claude til koden og dokumentasjonen. Den er ikke tilknyttet MeshCore, OsloFjordMesh eller meshlink.no.

Flere av ideene, som `!regn`, `!fly`, `!hf`, `!prefiks`, `!solcelle` og `følg`, kommer fra [meshcore-bot](https://github.com/agessaman/meshcore-bot), og noen fra [mesh-ai-bot](https://github.com/idoroseman/mesh-ai-bot). Koden er skrevet på nytt, og er ikke offentlig foreløpig.
