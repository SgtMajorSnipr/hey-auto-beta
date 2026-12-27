# Hey Auto, testversie

Praat met je Leapmotor via je eigen Home Assistant. Zeg "Hey Auto" en daarna wat je wilt weten of doen, ook als je telefoon
vergrendeld is.

**[Download de app](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk)** (28 MB, Android 10 of nieuwer)

<p>
<img src="beelden/start.webp" alt="Startscherm: de app wacht op Hey Auto" width="240">
<img src="beelden/antwoord.webp" alt="De app zegt hoeveel batterij en rijbereik er nog is" width="240">
<img src="beelden/commandos.webp" alt="Lijst met commando's" width="240">
</p>

*Alle namen en cijfers op de schermen zijn voorbeelden.*

- [Wat kan de app?](#wat-kan-de-app)
- [Wat heb je nodig?](#wat-heb-je-nodig)
- [Installeren](#installeren)
- [Instellen, stap voor stap](#instellen-stap-voor-stap)
- [Gebruiken](#gebruiken)
- [Slot en koffer](#slot-en-koffer)
- [Onderweg gebruiken](#onderweg-gebruiken)
- [Updates](#updates)
- [Privacy](#privacy)
- [Er werkt iets niet](#er-werkt-iets-niet)
- [Een probleem melden](#een-probleem-melden)

> **Dit is een testversie en ze bedient je echte auto.** Blijf bij de eerste testen naast je auto staan en hou je sleutel of
> kaart altijd bij de hand. Stel de app niet in terwijl je rijdt.

## Wat kan de app?

| Zeg na "Hey Auto" | Wat er gebeurt |
|---|---|
| "Hoeveel batterij heb ik nog?" of "Hoe ver kan ik nog rijden?" | Je hoort de batterij en het rijbereik |
| "Verwarm de auto" of "Koel de auto" | Verwarming of koeling aan |
| "Zet de airco aan" of "Zet de airco uit" | Airco aan of uit |
| "Open het zonnescherm" of "Sluit het zonnescherm" | Zonnescherm open of dicht |
| "Zet de stoelverwarming aan" of "Koel de passagiersstoel" | Stoelverwarming en stoelkoeling, voor beide stoelen vooraan |
| "Vergrendel de auto", "Ontgrendel de auto" of "Open de koffer" | Slot en koffer, met [extra controle](#slot-en-koffer) |
| "Is het zonnescherm open?", "Is de auto op slot?", "Hoe warm is het binnen?" of "Wat is de bandenspanning?" | De app vertelt hoe je auto erbij staat |
| "Welk uur is het?" of "Welke dag is het?" | Uur en datum |

De app spreekt en verstaat voorlopig alleen Nederlands.

## Wat heb je nodig?

- Een telefoon met Android 10 of nieuwer. Een iPhone kan niet.
- Een werkende [Home Assistant](https://www.home-assistant.io/) met LeapMotor Mate, waar je auto al in staat.
- Een spraakdienst op je telefoon die Nederlands verstaat. Op de meeste telefoons is dat die van Google.

## Installeren

1. Open [de download](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk) op je telefoon.
2. Tik op het gedownloade bestand `hey-auto.apk`.
3. Android waarschuwt, omdat de app niet uit de Play Store komt. Sta installeren uit deze bron toe en ga terug.
4. Tik op **Installeren** en daarna op **Openen**.

De app heet op je telefoon **Hey Auto Bèta** en heeft een geel label op het icoon.

Download de app alleen van deze pagina.

## Instellen, stap voor stap

De eerste keer opent de app vanzelf de hulp bij het instellen. Later vind je die bij **Instellingen > Hulp bij het instellen**.
Neem hiervoor best even tijd thuis, op je eigen wifi.

<img src="beelden/instellen.webp" alt="De hulp bij het instellen" width="260">

### Stap 1: verbind Home Assistant

De app heeft het adres van je Home Assistant nodig, en een token. Een token is een lange sleutel waarmee de app binnen mag zonder
je wachtwoord.

1. Open Home Assistant in je browser en meld je aan.
2. Klik linksonder op je naam en kies **Beveiliging**.
3. Ga naar **Toegangstokens met lange levensduur** en maak een nieuw token met de naam *Hey Auto*.
4. Kopieer het token meteen. Home Assistant toont het maar één keer.
5. Druk in de app op **Verbind Home Assistant**.
6. Vul bij **Adres thuis** het begin van het adres uit je browser in, bijvoorbeeld `http://192.168.1.100:8123`. Laat weg wat na
   `8123` komt.
7. Laat **Adres onderweg** voorlopig leeg.
8. Plak het token bij **Toegangstoken** en druk op **Bewaar en test**.

Er verschijnt **Verbonden**. Ga daarna terug met de pijl linksboven.

<img src="beelden/home-assistant.webp" alt="Adres en token invullen" width="260">

**Geef je token aan niemand**, ook niet in een melding hier. Wie het heeft, kan je Home Assistant bedienen.

### Stap 2: voeg je auto toe

1. Druk op **Voeg auto toe**.
2. Geef je auto een naam, zoals de app ze moet uitspreken. Bij andere namen kun je bijvoorbeeld *Leapmotor* zetten.
3. Kies een model en een kleur die op je auto lijken.
4. Tik bij **Gegevens uit Home Assistant** op **Batterij** en kies de batterijsensor van je auto. Je ziet telkens de huidige waarde.
5. Doe hetzelfde bij **Rijbereik**. Let op: neem niet de kilometerstand (*odometer*).
6. Druk op **Bewaar**.

<img src="beelden/auto.webp" alt="Naam, model, kleur en sensoren van je auto" width="260">

### Stap 3: zoek commando's

1. Druk op **Zoek commando's**. De app zoekt de knoppen van je auto in Home Assistant.
2. Zet uit wat je niet wilt gebruiken.
3. Druk onderaan op de knop om ze toe te voegen.

<img src="beelden/commandos-zoeken.webp" alt="De gevonden commando's" width="260">

Vindt de app niets? Dan heten de knoppen bij jou anders. Ga naar **Commando's > Maak zelf een commando** en kies zelf de knop en de
zinnen.

### Stap 4: begin met luisteren

1. Lees de uitleg en druk op **Start**.
2. Android vraagt of de app de microfoon mag gebruiken. Kies **Bij gebruik van de app**.
3. Sta ook meldingen toe. Zo zie je altijd dat de app luistert, en kun je ze daar stoppen.

<img src="beelden/luisteren.webp" alt="De stap om te beginnen met luisteren" width="260">

Doe daarna nog dit: ga naar **Instellingen** en kijk bij **Batterij van je telefoon**. Staat er een waarschuwing, zet het
batterijgebruik van de app dan op **Onbeperkt**. Anders kan Android het luisteren na een tijd stoppen.

### Stap 5: zet je locatie aan (mag je overslaan)

Dit is alleen nodig als je je auto of koffer wilt openen zonder vingerafdruk. De app kijkt dan of je telefoon dicht bij je auto is.

1. Druk op **Zet locatie aan**.
2. Kies **Precies** en **Bij gebruik van de app**.
3. Staat de locatie van je telefoon uit, druk dan nog eens. De app opent de juiste instelling van Android.

<img src="beelden/locatie.webp" alt="De stap om locatie aan te zetten" width="260">

**Klaar!** Zeg "Hey Auto, hoeveel batterij heb ik nog?"

## Gebruiken

1. Zeg "Hey Auto". De app geeft een stijgende toon. Wacht daarop voor je verder praat.
2. Zeg wat je wilt. Je hoeft de zinnen niet exact te onthouden: "verwarm mijn zetel" werkt ook.
3. Na een seconde stilte hoor je een dalende toon. Daarna antwoordt de app.

- Je mag ook meteen doorpraten, zonder pauze: "Hey Auto, verwarm de auto". Op Android 12 en ouder moet je op de toon wachten.
- Je kunt ook op het startscherm tikken in plaats van "Hey Auto" te zeggen.
- **"De opdracht is verstuurd"** betekent dat Home Assistant ze kreeg. Kijk zelf of je auto het deed.
- Na een herstart van je telefoon of een update open je de app en druk je weer op **Start**. Android laat dat niet vanzelf gebeuren.
- Zeg je liever "Hi Mate"? Kies dat bij **Instellingen > Luisteren**. De app reageert altijd op één van de twee.
- Reageert de app te vaak vanzelf, of net te weinig? Pas dan bij **Instellingen** de gevoeligheid aan.

## Slot en koffer

Vergrendelen kan altijd. Voor ontgrendelen en de koffer kies je zelf wat de app vraagt, bij **Instellingen > Slot en koffer**:

<img src="beelden/slot-en-koffer.webp" alt="Kiezen hoe je bevestigt" width="260">

| Keuze | Wat er gebeurt | Waar |
|---|---|---|
| **Vingerafdruk** (standaard) | Je tikt op de melding en bevestigt met je vingerafdruk of schermvergrendeling | Overal |
| **Gesproken code** | De app vraagt je code en jij zegt de cijfers. Wie naast je staat, kan ze horen | Alleen dicht bij je auto |
| **Niets vragen** | De app opent meteen, ook met vergrendeld scherm | Alleen dicht bij je auto |

Dicht bij je auto is ongeveer 100 meter. Is de app niet zeker, dan vraagt ze toch je vingerafdruk.

**Denk hierover na:** bij **Niets vragen** kan iedereen die bij je telefoon kan praten je auto openen, zolang je telefoon dicht bij
je auto is. Ook als hij thuis voor de deur staat.

## Onderweg gebruiken

Thuis werkt de app via je wifi. Wil je ze ook aan de winkel gebruiken, dan moet je Home Assistant veilig bereikbaar zijn van
buitenaf, met een adres dat begint met `https://`. Dat vul je in bij **Instellingen > Home Assistant > Adres onderweg**.

- Het eenvoudigst is Home Assistant Cloud (betalend).
- Heb je al een eigen https-adres of een VPN, dan kan dat ook.
- Zet nooit poort 8123 zonder https open op je router.

Meer uitleg staat bij [Home Assistant](https://www.home-assistant.io/docs/configuration/remote/) (in het Engels).

## Updates

De app zoekt zelf naar nieuwe versies. Is er een, dan zie je bovenaan een gele balk. Druk op **Installeer** en bevestig in het venster
van Android. De eerste keer vraagt Android of Hey Auto apps mag installeren. Je instellingen blijven bewaard.

<img src="beelden/update.webp" alt="Gele balk: nieuwe update beschikbaar" width="260">

## Privacy

- "Hey Auto" wordt op je telefoon zelf herkend. Er wordt geen geluid bewaard.
- Wat je daarna zegt, gaat naar de spraakherkenning van je telefoon. Die is meestal van Google en kan online werken. Staat Nederlands
  op je telefoon geïnstalleerd, dan kun je bij **Instellingen > Spraakherkenning** kiezen voor **Op telefoon**.
- De app praat met je eigen Home Assistant, en met GitHub om updates te zoeken. Er is geen reclame en niemand volgt wat je doet.
- Vertelt de app je voor het eerst iets over je auto, dan meldt ze ons één keer dat het werkt. Wij tellen alleen hoe vaak dat gebeurt.
  Er gaat niets mee over jou, je auto of je telefoon. De server ziet wel je IP-adres, zoals bij elke website. Je kunt het uitzetten
  tijdens het instellen of bij **Instellingen**.
- Je token staat versleuteld op je telefoon. Je locatie wordt niet bewaard.
- Zolang de app luistert, toont Android een microfoonicoon. Dat is normaal en kan niet uit. Met **Pauzeer** of **Stop** verdwijnt het.

## Er werkt iets niet

| Wat zie of hoor je? | Probeer dit |
|---|---|
| "Ik kan Home Assistant niet bereiken" | Kijk of je telefoon op je wifi zit en of het adres en de poort kloppen |
| "Op dit adres antwoordt geen Home Assistant" | Neem alleen het begin van het adres over, tot en met `8123` |
| "Home Assistant weigert het token" | Maak een nieuw token en plak het volledig |
| De app reageert niet op "Hey Auto" | Kijk of er **Zeg "Hey Auto"** op het startscherm staat. Zet de gevoeligheid op Hoog |
| Ze stopt na een tijd met luisteren | Zet het batterijgebruik van de app op Onbeperkt |
| "Sorry, dat heb ik niet verstaan" | Wacht op de stijgende toon. Kijk bij **Instellingen > Spraakherkenning** of Nederlands kan, en probeer **Online** |
| Het rijbereik is veel te hoog | Je koos de kilometerstand. Kies bij **Auto's** een andere sensor |
| "De opdracht is verstuurd", maar er gebeurt niets | Probeer dezelfde knop in Home Assistant. Werkt die ook niet, dan ligt het niet aan Hey Auto |

## Een probleem melden

1. Ga in de app naar **Instellingen > Diagnose** en druk op **Bèta-bugreport**. Je browser opent een melding met je versie, je telefoon
   en de laatste regels van het logboek al ingevuld. Je hebt een GitHub-account nodig.
2. Schrijf wat je zei, wat je verwachtte en wat er gebeurde.
3. **Kijk alles na voor je verstuurt, want iedereen kan je melding lezen.** In het logboek staat ook wat je zei. Haal weg wat je niet
   wilt delen, en zet er nooit een token, wachtwoord, adres of nummerplaat in.

Zonder de app kan het ook: [maak hier een melding](https://github.com/SgtMajorSnipr/hey-auto-beta/issues/new).

---

Hey Auto is een hobbyproject en heeft geen band met Leapmotor, Home Assistant, Google of de makers van LeapMotor Mate.
