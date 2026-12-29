**Nederlands** · [English](README.en.md) · [Français](README.fr.md)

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
- [Waar is mijn auto?](#waar-is-mijn-auto)
- [Meer dan één auto](#meer-dan-één-auto)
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
| "Waar is mijn auto?" of "Waar heb ik geparkeerd?" | Je hoort het adres, ziet een [kaartje](#waar-is-mijn-auto) en kunt ernaartoe navigeren |
| "Welk uur is het?" of "Welke dag is het?" | Uur en datum |

Alle zinnen staan bij [Alles wat je kunt zeggen](#alles-wat-je-kunt-zeggen). De app spreekt en verstaat voorlopig alleen Nederlands.

## Wat heb je nodig?

- Een telefoon met Android 10 of nieuwer. Een iPhone kan niet.
- Een werkende [Home Assistant](https://www.home-assistant.io/) met LeapMotor Mate, waar je auto al in staat.
  Staat je auto er nog niet in? Volg dan [de stappen voor LeapMotor Mate en MQTT](mate-en-mqtt.md).
- Een spraakdienst op je telefoon die Nederlands verstaat. Op de meeste telefoons is dat die van Google.

## Installeren

1. Open [de download](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk) op je telefoon.
2. Tik op het gedownloade bestand `hey-auto.apk`.
3. Android waarschuwt, omdat de app niet uit de Play Store komt. Sta installeren uit deze bron toe en ga terug.
4. Tik op **Installeren** en daarna op **Openen**.

Op je telefoon heet de app **Hey Auto**, met een geel label **BÈTA** op het icoon.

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

1. Druk op **Zoek commando's**. De app zoekt de knoppen van je auto in Home Assistant. Heb je meer dan één auto, kies dan eerst voor
   welke.
2. Zet uit wat je niet wilt gebruiken.
3. Druk onderaan op de knop om ze toe te voegen.

<img src="beelden/commandos-zoeken.webp" alt="De gevonden commando's" width="260">

Vindt de app niets? Ze herkent voorlopig alleen de knoppen van LeapMotor Mate. Ga dan naar **Commando's > Maak zelf een commando** en kies zelf de knop en de
zinnen.

### Stap 4: begin met luisteren

1. Lees de uitleg en druk op **Start**.
2. Android vraagt of de app de microfoon mag gebruiken. Kies **Bij gebruik van de app**.
3. Sta ook meldingen toe. Zo zie je altijd dat de app luistert, en kun je ze daar stoppen.

<img src="beelden/luisteren.webp" alt="De stap om te beginnen met luisteren" width="260">

Doe daarna nog dit: ga naar **Instellingen**. Staat er bovenaan "Android kan de app stoppen", druk dan op **Los op** en zet het
batterijgebruik van de app op **Onbeperkt**. Anders kan Android het luisteren na een tijd stoppen.

### Stap 5: zet je locatie aan (mag je overslaan)

Je locatie is nodig om:

- je auto of koffer te openen zonder vingerafdruk. De app kijkt dan of je telefoon dicht bij je auto is;
- bij "Waar is mijn auto?" de afstand en de richting te tonen;
- zelf de dichtstbijzijnde auto te kiezen, als je er meer dan één hebt.

1. Druk op **Zet locatie aan**.
2. Kies **Precies** en **Bij gebruik van de app**.
3. Staat de locatie van je telefoon uit, druk dan nog eens. De app opent de juiste instelling van Android.

**Klaar!** Zeg "Hey Auto, hoeveel batterij heb ik nog?"

## Gebruiken

1. Zeg "Hey Auto". De app geeft een stijgende toon. Wacht daarop voor je verder praat.
2. Zeg wat je wilt. Je hoeft de zinnen niet exact te onthouden: "verwarm mijn zetel" werkt ook.
3. Na een seconde stilte hoor je een dalende toon. Daarna antwoordt de app.

- Je mag ook meteen doorpraten, zonder pauze: "Hey Auto, verwarm de auto". Op Android 12 en ouder moet je op de toon wachten.
- Je kunt ook op het startscherm tikken in plaats van "Hey Auto" te zeggen.
- **"De opdracht is verstuurd"** betekent dat Home Assistant ze kreeg. Kijk zelf of je auto het deed.
- Na een herstart van je telefoon of een update open je de app en druk je weer op **Start**. Android laat dat niet vanzelf gebeuren.
- Zeg je liever iets anders dan "Hey Auto"? Dat [kan](#een-ander-wakeword).
- Reageert de app te vaak vanzelf, of net te weinig? Pas dan bij **Instellingen > Wakeword** de gevoeligheid aan.

## Een ander wakeword

Bij **Instellingen > Wakeword** kies je "Hey Auto" of "Hi Mate". Je kunt ook zelf iets kiezen, zoals "Hey Bliksem". Dat is een proef,
dus laat zeker weten hoe goed het bij jou werkt.

1. Druk op **Maak een eigen wakeword** en typ je zin.
2. Zeg ze vijf keer, telkens een beetje anders: gewoon, sneller, zachter en van iets verder.
3. De app leert ze op je telefoon. Dat kan een minuut duren.
4. Druk op **Probeer** en zeg je zin. Hoort de app je, druk dan op **Gebruik**.

**Kies een duidelijke zin.**

- Goed: "Hey Bliksem". Twee of drie woorden die je anders nooit na elkaar zegt.
- Niet goed: "Max" of "Goeiemorgen". Te kort of te gewoon, dus de app zou vaak vanzelf reageren.

De app leert jouw stem en hoort andere mensen minder goed. Gebruiken jullie de app met twee, spreek de zin dan om de beurt in. De app
reageert altijd op één wakeword tegelijk.

<img src="beelden/eigen-wakeword.webp" alt="Een eigen wakeword kiezen" width="260">

## Alles wat je kunt zeggen

Deze lijst staat ook in de app, bij **Commando's**. Daar zie je bij elke zin voor welke auto ze werkt, als dat niet voor al je auto's
zo is.

**Deze commando's voeg je eerst toe**, als je auto de knop heeft. Dat kan met **Voeg toe** in de lijst, of allemaal tegelijk met
**Zoek commando's**.

- Verwarming en airco: "Verwarm de auto", "Koel de auto", "Zet de airco aan", "Zet de airco uit"
- Zonnescherm: "Open het zonnescherm", "Sluit het zonnescherm"
- Je eigen stoel: "Zet de stoelverwarming aan", "Zet de stoelverwarming uit", "Zet de stoelkoeling aan", "Zet de stoelkoeling uit"
- Passagiersstoel: "Verwarm de passagiersstoel", "Zet de stoelverwarming van de passagier uit", "Koel de passagiersstoel",
  "Zet de stoelkoeling van de passagier uit"
- Slot en koffer: "Vergrendel de auto", "Ontgrendel de auto", "Open de koffer", "Sluit de koffer"

**Deze vragen zijn ingebouwd.** Wat Home Assistant niet weet, kan de app niet zeggen.

- Batterij en laden: "Hoeveel batterij heb ik nog?", "Hoe ver kan ik nog rijden?", "Is de auto aan het laden?",
  "Zit de laadkabel in?"
- Hoe staat je auto erbij: "Is de auto op slot?", "Zijn alle deuren dicht?", "Zijn alle ramen dicht?", "Is de koffer open?",
  "Is het zonnescherm open?", "Staat de airco aan?", "Hoe warm is het binnen?", "Staat de stoelverwarming aan?",
  "Staat de stoelkoeling aan?", "Wat is de bandenspanning?", "Wat is de kilometerstand?"
- Waar: "Waar is mijn auto?", "Waar heb ik geparkeerd?"
- Algemeen: "Welk uur is het?", "Welke dag is het?"

## Waar is mijn auto?

Vraag "Waar is mijn auto?". De app opent, zegt het adres en vraagt of ze ernaartoe moet navigeren. Zeg "ja" na de toon, of druk op de
knop. Op het scherm zie je een kaartje, met je auto in oranje en jezelf in blauw. Hou je telefoon plat voor je: de pijl wijst naar je
auto. Wijst ze verkeerd, maak dan enkele keren een acht met je telefoon om het kompas te ijken.

Stel dit één keer in, bij **Instellingen > Navigatie**:

1. Kies **Google Maps** of **Waze**.
2. Druk op **Laat de app vanzelf openen** en sta **Weergeven op de voorgrond** toe. Doe je dat niet, dan krijg je een melding waar je
   op tikt. Android laat apps anders niet uit zichzelf openen.
3. Sta je locatie toe als je ook de afstand en de pijl wilt zien. Op het scherm met het kaartje staat er een knop voor.

Is je telefoon vergrendeld, dan zegt de app niet waar je auto staat. Je ziet het na het ontgrendelen. Welke gegevens hiervoor naar
buiten gaan, lees je bij [Privacy](#privacy).

## Meer dan één auto

- Noem je de auto, dan gaat het over die auto: "Verwarm de Volvo".
- Noem je geen auto, dan kiest de app de auto die duidelijk het dichtst bij je staat.
- Staan er meerdere dichtbij, of is de app niet zeker, dan vraagt ze "Voor welke wagen?". Antwoord met de naam, "de eerste" of "laat
  maar".
- Geef elke auto een eigen naam en haar eigen sensoren. Zoek daarna per auto de commando's.
- Bij slot en koffer hoor je om welke auto het gaat, voor je bevestigt.
- Verwijder je een auto, dan verdwijnen ook haar commando's uit de app.
- Bij "Waar is mijn auto?" kiest ze nooit zelf de dichtstbijzijnde, maar vraagt ze welke je zoekt.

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

- "Hey Auto" wordt op je telefoon zelf herkend. Er wordt geen geluid bewaard. Maak je een eigen wakeword, dan leert je telefoon dat zelf.
  Je opnames gaan nergens heen en worden na het leren gewist.
- Wat je daarna zegt, gaat naar de spraakherkenning van je telefoon. Die is meestal van Google en kan online werken. Staat Nederlands
  op je telefoon geïnstalleerd, dan kun je bij **Instellingen > Spraakherkenning** kiezen voor **Op telefoon**.
- De app praat met je eigen Home Assistant, en met GitHub om updates te zoeken. Er is geen reclame en niemand volgt wat je doet.
- De app vraagt je of ze mag melden dat het werkt. Zeg je ja, dan meldt ze dat één keer, wanneer ze je voor het eerst iets over je
  auto vertelt. Wij tellen alleen hoe vaak dat gebeurt. Er gaat niets mee over jou, je auto of je telefoon. De server ziet wel je
  IP-adres, zoals bij elke website. Je kunt je keuze veranderen bij **Instellingen > Gegevens delen**, zolang er niets gemeld is.
- Op je telefoon staat een logboek om fouten te zoeken, met ook wat de app verstond. Die tekst wist ze na 7 dagen.
- Je token staat versleuteld op je telefoon. Je locatie wordt niet bewaard.
- Vraag je waar je auto is, dan stuurt je telefoon de plaats van je auto naar de adressendienst van Android, meestal van Google. Het
  kaartje komt van [OpenStreetMap](https://www.openstreetmap.org/copyright). Die dienst ziet je IP-adres en welke stukjes kaart je
  telefoon laadt, dus ongeveer waar jij en je auto zijn. De stukjes blijven tijdelijk op je telefoon staan. Google Maps of Waze krijgt de
  plaats van je auto pas als je navigeert. Vraag je dit niet, dan gaat er niets van weg.
- Zolang de app luistert, toont Android een microfoonicoon. Dat is normaal en kan niet uit. Met **Pauzeer** of **Stop** verdwijnt het.

Verantwoordelijk voor je gegevens is Erwin Dubois, de maker van Hey Auto. Vragen mail je naar hey.auto2027@gmail.com. Meer staat in de
[privacytekst](https://hey-auto.ilumina.be/privacy.html).

## Moet ik de sensoren en commando's zelf aanmaken?

Nee. Die komen van LeapMotor Mate, die ze via MQTT aan Home Assistant doorgeeft. Vindt Hey Auto geen commando's, of staat er
voor het rijbereik maar één keuze die 0,0 km toont, dan komt je auto meestal niet (volledig) via LeapMotor Mate binnen. Volg dan
[de stappen voor LeapMotor Mate en MQTT](mate-en-mqtt.md).

## Er werkt iets niet

| Wat zie of hoor je? | Probeer dit |
|---|---|
| "Ik kan Home Assistant niet bereiken" | Kijk of je telefoon op je wifi zit en of het adres en de poort kloppen |
| "Op dit adres antwoordt geen Home Assistant" | Neem alleen het begin van het adres over, tot en met `8123` |
| "Home Assistant weigert het token" | Maak een nieuw token en plak het volledig |
| Geen commando's gevonden, of rijbereik 0,0 | Zie [Moet ik de sensoren en commando's zelf aanmaken?](#moet-ik-de-sensoren-en-commandos-zelf-aanmaken) |
| De app reageert niet op "Hey Auto" | Kijk of er **Zeg "Hey Auto"** op het startscherm staat. Zet de gevoeligheid op Hoog |
| Ze stopt na een tijd met luisteren | Zet het batterijgebruik van de app op Onbeperkt |
| "Sorry, dat heb ik niet verstaan" | Wacht op de stijgende toon. Kijk bij **Instellingen > Spraakherkenning** of Nederlands kan, en probeer **Online** |
| De app opent niet bij "Waar is mijn auto?" | Tik op de melding, of sta **Weergeven op de voorgrond** toe bij **Instellingen > Navigatie** |
| De pijl wijst verkeerd | Hou je telefoon plat en maak enkele keren een acht om het kompas te ijken |
| Het rijbereik is veel te hoog | Je koos de kilometerstand. Kies bij **Auto's** een andere sensor |
| "De opdracht is verstuurd", maar er gebeurt niets | Probeer dezelfde knop in Home Assistant. Werkt die ook niet, dan ligt het niet aan Hey Auto |

## Een probleem melden

1. Ga in de app naar **Instellingen > Problemen oplossen** en druk op **Bèta-bugreport**. Je browser opent een melding met je versie, je telefoon
   en de laatste regels van het logboek al ingevuld. Je hebt een GitHub-account nodig.
2. Schrijf wat je zei, wat je verwachtte en wat er gebeurde.
3. **Kijk alles na voor je verstuurt, want iedereen kan je melding lezen.** Wat je zei, staat er niet in. Verstaat de app je
   verkeerd, dan kun je dat zelf aanzetten met **Ook meesturen wat ik zei**. Haal weg wat je niet wilt delen, en zet er nooit een token, wachtwoord, adres of nummerplaat in.

Zonder de app kan het ook: [maak hier een melding](https://github.com/SgtMajorSnipr/hey-auto-beta/issues/new).

---

Hey Auto is een hobbyproject en heeft geen band met Leapmotor, Home Assistant, Google of de makers van LeapMotor Mate.
