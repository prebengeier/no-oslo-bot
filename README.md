# no-oslo-bot

<img src="docs/assets/logo.svg" alt="no-oslo-bot" width="140">

Dokumentasjon for **no-oslo-bot**, en svarbot på MeshCore-nettet rundt Oslo. Spør den om vær, reise, farevarsler, nyheter og selve radionettet.

**📖 Les dokumentasjonen: <https://prebengeier.github.io/no-oslo-bot/>**

| Hvor | Slik spør du |
|---|---|
| Kanalen `#bot` | `!vær Hamar` eller `@no-oslo-bot blir det regn i Moss?` |
| Direkte melding | Skriv helt vanlig: `Når går bussen fra Sinsen?` |

Skriv `!hjelp` i `#bot` for å komme i gang, eller se [eksemplene](https://prebengeier.github.io/no-oslo-bot/eksempler/).

Dette repoet inneholder dokumentasjonen, ikke koden. Feil, ønsker og spørsmål er velkomne som [issues](https://github.com/prebengeier/no-oslo-bot/issues).

## Bygge nettstedet selv

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve
```

Endringer på `main` publiseres automatisk.
