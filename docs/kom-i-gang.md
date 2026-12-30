# Kom i gang

## Hva du trenger

- En MeshCore-node med [radioinnstillingene for Norge](meshcore.md#radioinnstillinger).
- Dekning til en repeater med kontakt mot Oslo-området.
- Kanalen `#bot` i MeshCore-appen. Navnet må skrives helt likt, med `#` og små bokstaver.

## Slik spør du

| Hvor | Hvordan | Hvor svaret kommer |
|---|---|---|
| `#bot` | Start med `!`, som `!vær Hamar` | Hovedpunktene i kanalen, resten privat |
| `#bot` | Start med `@no-oslo-bot`, og skriv vanlig | Hovedpunktene i kanalen, resten privat |
| `#test` | Som i `#bot` | Hovedpunktene i kanalen, resten privat |
| Direkte melding | Skriv helt vanlig, uten `!` | Bare til deg |
| `#oslo` og `#ostlandet` | Still et spørsmål med `?` om noe boten kan | Bare til deg |

```text title="Tre måter å spørre om det samme"
!vær Moss i morgen
@no-oslo-bot blir det regn i Moss i morgen?
Blir det regn i Moss i morgen?          (direkte melding)
```

## Få svar på direkte melding

Private svar krever at nodene kjenner hverandre:

1. Send et **flood advert** fra noden din.
2. Vent til `🤖 no-oslo-bot` dukker opp blant kontaktene dine.
    Boten sender et advert hver sjette time, så det kan ta litt tid.
3. Send `hjelp` til den. Får du svar, er alt klart.

## Prøv dette først

| Spørsmål | Du får |
|---|---|
| `!hjelp` | Oversikt over hva boten kan |
| `!rekkevidde` | Hvilke repeatere som hørte meldingen din |
| `!feil` | Om nettet virker nå, og en sjekk av noden din |
| `!vær Hamar` | Været nå og resten av dagen |

Flere ideer finner du under [Eksempler](eksempler.md).

## Bruk stedet der du er

Deler noden din posisjon, kan du skrive `her` i stedet for et stedsnavn, eller la være å nevne noe sted når du spør privat:

```text title="Direkte melding"
Trenger jeg paraply?
avgang her
Hvordan kommer jeg til Oslo S?
```

!!! note "Posisjonen er synlig for alle"
    En posisjon du deler i MeshCore, kan ses av alle på nettet, ikke bare av boten. Boten minner deg om det når den bruker den. Se [Personvern](personvern.md#posisjon).
