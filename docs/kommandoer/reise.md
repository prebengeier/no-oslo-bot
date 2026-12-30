# Reise

## Avganger { #avgang }

```text title="!avgang Sinsen"
[bot] 🚏 Sinsen T
10:53 🚌 58 Bøler T
10:54 🚌 390 Kongskog
10:54 🚇 4 Bergkrystallen via Storo
10:55 🚌 31 Grorud T
```

De neste avgangene kommer i kanalen, og resten privat. Deler du posisjonen, gir `!avgang her` nærmeste holdeplass, bare privat.

Privat: «Når går bussen fra Sinsen?», «Neste trikk fra Majorstuen»

## Reiseforslag { #reise }

```text title="Eksempler"
!reise Sinsen til Oslo S
!reise Sinsen til Oslo S med trikk
!reise Oslo S til Drammen med tog
!reise Oslo til Hamar med bil
```

Uten `med` får du det beste forslaget for hvert transportmiddel:

```text title="Svar"
[bot] Sinsen T → Oslo S
🚇 5 10:56 → 11:10
🚌 31 10:59 → 11:19
🚊 18 10:54 → 11:25
🚆 RE30 11:18 → 11:32
```

Med `med` får du flere avganger med det du valgte:

```text title="!reise Aker brygge til Nesoddtangen med båt"
[bot] Aker brygge → Nesoddtangen
🚢 B10 11:03 → 11:26
🚢 B10 11:33 → 11:56
🚢 B10 12:03 → 12:26
```

Du kan velge mellom buss, T-bane, trikk, tog, båt, bil og gange. Privat får du reisen steg for steg, med spor og gangavstander.

!!! note
    Kjøretiden er uten kø. Reisene hentes fra Entur og dekker hele landet.
