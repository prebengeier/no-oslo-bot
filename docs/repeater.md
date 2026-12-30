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

## Del batteriet til repeateren din { #del-batteri }

Boten kan måle batteri, temperatur og oppetid på repeateren din to ganger i døgnet, og si fra privat når spenningen blir lav. Det er frivillig, og tallene er bare for deg til du velger noe annet.

*Nytt 30. desember 2026. Påmeldingen er ikke prøvd mot mange repeatere ennå, så si gjerne fra om noe ikke virker.*

**Du trenger** MeshCore 1.19 eller nyere på repeateren, og at boten når den over radio.

1. Sett et eget lesepassord på repeateren, på høyst 15 tegn og uten mellomrom:

    ```text
    set ro.password <lesepassord>
    ```

2. Skriv til boten på **direkte melding**, aldri i en kanal:

    ```text
    del batteri NO-0000 Eksempel passord <lesepassord>
    ```

3. Boten logger inn og svarer med den første målingen.

| Skriv privat | Virkning |
|---|---|
| `batteri NO-0000 Eksempel` | Siste måling |
| `batteri for alle NO-0000 Eksempel` | Alle kan se tallene med `!batteri` |
| `batteri for meg NO-0000 Eksempel` | Bare du ser dem |
| `batterivarsel 3,2 NO-0000 Eksempel` | Varsel under 3,2 V. Grensen er 3,5 V fra start |
| `slutt å dele NO-0000 Eksempel` | Sletter passordet og målingene |

!!! warning "Bruk aldri adminpassordet"
    Lesepassordet (`ro.password`) kan bare lese tall, ikke endre noe. Boten må lagre det lesbart for å kunne logge inn igjen, så bruk et passord du ikke har andre steder. Admin- og gjestepassord blir avvist og ikke lagret. Se [Personvern](personvern.md#batteri).

- **Grenser:** Tre repeatere per person og 20 til sammen, så det ikke tar for mye sendetid.
- **Feil passord:** Etter tre forsøk må du vente et døgn.
- **LiFePO4-batterier** har lavere spenning. Sett varselet lavere, for eksempel til 3,1.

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
