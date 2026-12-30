# Sette opp en repeater

Korte råd om utstyr, strøm i kulda og hvor du kan sette den. Du får det viktigste i `#bot` med `!råd utstyr`, `!råd batteri`, `!råd plassering` og `!råd kanal`.

*Sjekket 30. desember 2026. Priser og regler endrer seg.*

## Utstyr og pris { #utstyr }

| Løsning | Pris | Passer når |
|---|---|---|
| [SenseCAP Solar Node P1-Pro](https://openelab.io/products/seeed-studio-sensecap-solar-node-p1-pro-for-meshcore) for MeshCore | Ca. 100 € pluss frakt | Du vil ha noe ferdig, med panel, batterier og fastvare |
| Bygge selv med et nRF52-kort, som Heltec T114 eller XIAO nRF52840 | Avhenger av deler. En bruker i `Public` sikter mot under 1500 kr | Du liker å skru |
| Heltec V3 eller V4 | Rimelig kort | Du har fast strøm |

nRF52-kort bruker langt mindre strøm enn ESP32-kort som Heltec V3 og V4. Det er det viktigste valget når noden skal gå på sol.

**Høyde betyr mer enn utstyret.** Sjekk stedet med `!høyde Røverkollen` og `!sikt`, og se hvor det trengs flere med `!utvid`.

## Batteri i kulda { #batteri }

- **Vanlige li-ion-batterier skal ikke lades under 0 °C.** P1-Pro er oppgitt til 0 til 50 °C ved lading, og −40 til 60 °C ved bruk ([kilde](https://nodakmesh.org/blog/seeed-meshcore-starter-kit-guide)). I frost går den på det som alt er lagret.
- **Sola gir lite rundt nyttår**, uansett batteri. Se tall for ditt sted med `!solcelle Hamar`.
- **Sett panelet loddrett mot sør.** Da får det mest av den lave vintersola, og snøen sklir av.

Synker batteriet i desember, er det altså ofte normalt. Spørsmålet er om det holder til sola er tilbake.

## Plassering og tillatelse { #plassering }

Du trenger alltid ja fra den som eier stedet.

| Hvor | Hvem du spør |
|---|---|
| Oslo kommunes tomter | [Eiendoms- og byfornyelsesetaten](https://www.oslo.kommune.no/plan-bygg-og-eiendom/kart-og-eiendomsinformasjon/kommunal-eiendom/eiendomsutleie-og-feste/) |
| Oslo kommunes bygg | [Oslobygg](https://www.oslo.kommune.no/etater-foretak-og-ombud/oslobygg-kf/) |
| Gater, torg, parker og friområder i Oslo | [Bymiljøetaten](https://www.oslo.kommune.no/gate-transport-og-parkering/leie-torg-fortau-og-gater/leie-areal/) |
| Borettslag og sameie | Styret |

Det er ikke funnet egne regler hos kommunen for små radionoder, så regn med at de må vurdere det enkelte tilfellet. Fester du noe uten å spørre, kan det bli fjernet.

**Byggesøknad:** Antennesystemer inntil 5 meter er normalt unntatt, men bare ett per fasade eller sted ([Huseierne](https://www.huseierne.no/nyheter/disse-7-tingene-kan-du-bygge-uten-a-soke/)). Vernede bygg og reguleringsplaner kan ha egne krav. Spør kommunen hvis du er i tvil.

## Legge til kanaler { #kanal }

1. Trykk på **⋮** øverst i MeshCore-appen.
2. Velg **Add Channel**, og så **Join a Hashtag Channel**.
3. Skriv navnet, for eksempel `#oslo`, `#ostlandet`, `#bot` eller `#test`.

[MeshNO](https://meshno.github.io/) lager kanaler med riktig [scope](meshcore.md#anbefaling) ferdig satt.
