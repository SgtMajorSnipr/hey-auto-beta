**Nederlands** · [English](mate-en-mqtt.en.md) · [Français](mate-en-mqtt.fr.md)

# Je Leapmotor in Home Assistant, voor Hey Auto

Zo werkt het: LeapMotor Mate haalt de gegevens van je auto op, stuurt ze via een "broker" (Mosquitto) naar Home Assistant,
en Hey Auto leest ze daar.

**De sensoren en commando's maak je niet zelf aan.** Ze verschijnen vanzelf zodra deze stappen gedaan zijn.

**Wat je nodig hebt:** Home Assistant OS (dan staat er onder Instellingen een onderdeel **Apps**, vroeger **Add-ons**)
en een tweede Leapmotor-account.

Een wachtwoord, token of pincode typ je alleen in Home Assistant of in Mate. Stuur ze nooit door.

## 1. Tweede Leapmotor-account

Mate heeft een eigen account nodig. Gebruikt ze hetzelfde account als je gsm, dan gooien ze elkaar er telkens uit.

1. Maak een nieuw account aan.
2. Deel in de officiële Leapmotor-app je auto met dat account, met alle rechten en blijvend.
3. Meld je eenmaal met het nieuwe account aan in de app, kijk of de auto er staat, en meld je weer af.

Gebruik je al een andere Leapmotor-koppeling in Home Assistant? Schakel die uit, of geef haar niet hetzelfde account.

## 2. Mosquitto installeren

1. Ga naar **Instellingen > Apps > App installeren**.
2. Zoek **Mosquitto broker**, druk op **Installeren** en daarna op **Starten**.

## 3. MQTT in Home Assistant aanzetten

1. Ga naar **Instellingen > Apparaten en diensten**.
2. Staat **MQTT** bovenaan bij "Ontdekt", voeg het dan toe. Anders: **Integratie toevoegen**, zoek **MQTT**.
3. Kies om de Mosquitto-app te gebruiken en bevestig.

## 4. Een gebruiker voor Mate maken

1. Ga naar **Instellingen > Personen > Gebruikers > Gebruiker toevoegen**.
2. Kies een naam, bijvoorbeeld `mqttauto`, en een sterk wachtwoord. De namen `homeassistant` en `addons` mogen niet.

Zie je het tabblad Gebruikers niet, zet dan in je profiel de **Geavanceerde modus** aan.

## 5. LeapMotor Mate installeren

1. Ga naar **Instellingen > Apps > App installeren**, menu **⋮** rechtsboven, **Repositories** (in het Nederlands soms **Archieven**).
2. Voeg toe: `https://github.com/ProtossBlaster/leapmotor-mate-addon`
3. Installeer **LeapMotor Mate**, start ze en open ze (auto-icoon in de zijbalk).
4. Volg de stappen en meld je aan met het **tweede** account.

## 6. Mate aan de broker koppelen

In Mate: **Instellingen > MQTT → Home Assistant**.

| Veld | Vul in |
| --- | --- |
| Ingeschakeld | aan |
| Broker | `core-mosquitto` |
| Poort | `1883` |
| Gebruikersnaam en wachtwoord | die van stap 4 |
| Discovery | aan |

Druk op **Verbinding testen** en daarna op **Opslaan**.

## 7. Nakijken

In Home Assistant: **Instellingen > Apparaten en diensten > MQTT**. Na enkele minuten staat daar een apparaat
**Leapmotor Mate**, met sensoren zoals batterij en bereik, en knoppen.

## 8. Hey Auto instellen

1. Open in Hey Auto je auto en kies bij **Batterij** en **Rijbereik** de sensoren van Leapmotor Mate.
2. Ga naar **Commando's** en laat de app commando's zoeken.

## Lukt het niet?

- **Verbinding testen mislukt:** kijk of Mosquitto gestart is en of naam en wachtwoord juist zijn.
- **Geen apparaat in Home Assistant:** kijk of Ingeschakeld en Discovery aan staan, en herstart Mate.
- **Waarden blijven leeg of 0:** open Mate. Toont die ook niets, controleer dan of de auto met het tweede account gedeeld is.
