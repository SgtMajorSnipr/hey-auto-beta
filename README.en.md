[Nederlands](README.md) · **English** · [Français](README.fr.md)

# Hey Auto, test version

Talk to your Leapmotor through your own Home Assistant. Say "Hey Auto" and then what you want to know or do, even when your phone
is locked.

> **The app itself is in Dutch for now.** Its screens, its voice and the commands you speak are Dutch. In this guide, names of
> buttons and spoken sentences are kept in Dutch, with the English meaning next to them.

**[Download the app](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk)** (28 MB, Android 10 or newer)

<p>
<img src="beelden/start.webp" alt="Start screen: the app waits for Hey Auto" width="240">
<img src="beelden/antwoord.webp" alt="The app tells how much battery and range are left" width="240">
<img src="beelden/commandos.webp" alt="List of commands" width="240">
</p>

*All names and figures on the screens are examples.*

- [What can the app do?](#what-can-the-app-do)
- [What do you need?](#what-do-you-need)
- [Installing](#installing)
- [Setting up, step by step](#setting-up-step-by-step)
- [Using it](#using-it)
- [Where is my car?](#where-is-my-car)
- [More than one car](#more-than-one-car)
- [Locks and boot](#locks-and-boot)
- [Using it away from home](#using-it-away-from-home)
- [Updates](#updates)
- [Privacy](#privacy)
- [Something does not work](#something-does-not-work)
- [Reporting a problem](#reporting-a-problem)

> **This is a test version and it operates your real car.** Stay next to your car during the first tests and always keep your key or
> card at hand. Do not set up the app while driving.

## What can the app do?

| Say after "Hey Auto" | What happens |
|---|---|
| "Hoeveel batterij heb ik nog?" (how much battery is left) or "Hoe ver kan ik nog rijden?" (how far can I drive) | You hear the battery level and range |
| "Verwarm de auto" (heat the car) or "Koel de auto" (cool the car) | Heating or cooling on |
| "Zet de airco aan" / "Zet de airco uit" | Air conditioning on or off |
| "Open het zonnescherm" / "Sluit het zonnescherm" | Sunshade open or closed |
| "Zet de stoelverwarming aan" (seat heating on) or "Koel de passagiersstoel" (cool the passenger seat) | Seat heating and cooling, both front seats |
| "Vergrendel de auto" (lock), "Ontgrendel de auto" (unlock) or "Open de koffer" (open the boot) | Locks and boot, with an [extra check](#locks-and-boot) |
| "Is het zonnescherm open?", "Is de auto op slot?" (is the car locked), "Hoe warm is het binnen?" (how warm is it inside) or "Wat is de bandenspanning?" (tyre pressure) | The app tells you the state of your car |
| "Waar is mijn auto?" (where is my car) or "Waar heb ik geparkeerd?" (where did I park) | You hear the address, see a [map](#where-is-my-car) and can navigate there |
| "Welk uur is het?" (what time is it) or "Welke dag is het?" (what day is it) | Time and date |

All sentences are listed under [Everything you can say](#everything-you-can-say).

## What do you need?

- A phone with Android 10 or newer. An iPhone does not work.
- A working [Home Assistant](https://www.home-assistant.io/) with LeapMotor Mate, with your car already in it.
  Is your car not in it yet? Then follow [the steps for LeapMotor Mate and MQTT](mate-en-mqtt.en.md).
- A speech service on your phone that understands Dutch. On most phones this is Google's.

## Installing

1. Open [the download](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk) on your phone.
2. Tap the downloaded file `hey-auto.apk`.
3. Android warns you, because the app does not come from the Play Store. Allow installing from this source and go back.
4. Tap **Install** and then **Open**.

On your phone the app is called **Hey Auto**, with a yellow **BÈTA** label on the icon.

Only download the app from this page.

## Setting up, step by step

The first time, the app opens the setup help by itself. Later you find it under **Instellingen > Hulp bij het instellen**
(Settings > Setup help). Take some time for this at home, on your own wifi.

<img src="beelden/instellen.webp" alt="The setup help" width="260">

### Step 1: connect Home Assistant

The app needs the address of your Home Assistant and a token. A token is a long key that lets the app in without your password.

1. Open Home Assistant in your browser and log in.
2. Click your name at the bottom left and choose **Security**.
3. Go to **Long-lived access tokens** and create a new token named *Hey Auto*.
4. Copy the token straight away. Home Assistant shows it only once.
5. In the app, press **Verbind Home Assistant** (connect to Home Assistant).
6. Under **Adres thuis** (home server address), enter the start of the address in your browser, for example `http://192.168.1.100:8123`.
   Leave out what comes after `8123`.
7. Leave **Adres onderweg** (remote server address) empty for now.
8. Paste the token under **Toegangstoken** and press **Bewaar en test** (save and test).

**Verbonden** (connected) appears. Then go back with the arrow at the top left.

<img src="beelden/home-assistant.webp" alt="Entering address and token" width="260">

**Do not give your token to anyone**, not in a report here either. Whoever has it can operate your Home Assistant.

### Step 2: add your car

1. Press **Voeg auto toe** (add car).
2. Give your car a name, the way the app should pronounce it. Under other names you can put *Leapmotor*, for example.
3. Choose a model and a colour that look like your car.
4. Under **Gegevens uit Home Assistant** (data from Home Assistant), tap **Batterij** (battery) and choose your car's battery sensor.
   You see its current value.
5. Do the same for **Rijbereik** (range). Note: do not pick the mileage (*odometer*).
6. Press **Bewaar** (save).

<img src="beelden/auto.webp" alt="Name, model, colour and sensors of your car" width="260">

### Step 3: find commands

1. Press **Zoek commando's** (find commands). The app looks for your car's buttons in Home Assistant. With more than one car, first
   choose which one.
2. Switch off what you do not want to use.
3. Press the button at the bottom to add them.

<img src="beelden/commandos-zoeken.webp" alt="The commands found" width="260">

Does the app find nothing? For now it only recognises the buttons of LeapMotor Mate. Go to **Commando's > Maak zelf een commando**
(create a custom command) and choose the button and sentences yourself.

### Step 4: start listening

1. Read the explanation and press **Start**.
2. Android asks whether the app may use the microphone. Choose **While using the app**.
3. Also allow notifications. That way you always see that the app is listening, and you can stop it there.

<img src="beelden/luisteren.webp" alt="The step to start listening" width="260">

After that, go to **Instellingen** (settings). If it says "Android kan de app stoppen" (Android may stop the app) at the top, press
**Los op** (fix) and set the app's battery use to **Unrestricted**. Otherwise Android may stop the listening after a while.

### Step 5: turn on your location (you may skip this)

Your location is needed to:

- open your car or boot without a fingerprint. The app then checks whether your phone is close to your car;
- show the distance and direction for "Waar is mijn auto?";
- pick the closest car itself, if you have more than one.

1. Press **Zet locatie aan** (turn on location).
2. Choose **Precise** and **While using the app**.
3. If your phone's location is off, press again. The app opens the right Android setting.

**Done!** Say "Hey Auto, hoeveel batterij heb ik nog?"

## Using it

1. Say "Hey Auto". The app plays a rising tone. Wait for it before you continue.
2. Say what you want. You do not need to remember the exact sentences: "verwarm mijn zetel" works too.
3. After a second of silence you hear a falling tone. Then the app answers.

- You may also keep talking without a pause: "Hey Auto, verwarm de auto". On Android 12 and older you have to wait for the tone.
- You can also tap the start screen instead of saying "Hey Auto".
- **"De opdracht is verstuurd"** (the command has been sent) means Home Assistant received it. Check yourself that your car did it.
- After restarting your phone or an update, open the app and press **Start** again. Android does not let this happen by itself.
- Would you rather say something else than "Hey Auto"? You [can](#another-wake-word).
- Does the app react too often by itself, or too rarely? Change the sensitivity under **Instellingen > Wakeword**.

## Another wake word

Under **Instellingen > Wakeword** you choose "Hey Auto" or "Hi Mate". You can also choose something yourself, such as "Hey Bliksem".
This is a trial, so let us know how well it works for you.

1. Press **Maak een eigen wakeword** (create a custom wake word) and type your phrase.
2. Say it five times, a little differently each time: normal, faster, softer and from a bit further away.
3. The app learns it on your phone. This can take a minute.
4. Press **Probeer** (try) and say your phrase. If the app hears you, press **Gebruik** (use).

**Choose a clear phrase.**

- Good: "Hey Bliksem". Two or three words you never say together otherwise.
- Not good: "Max" or "Goeiemorgen". Too short or too ordinary, so the app would often react by itself.

The app learns your voice and hears other people less well. If two of you use the app, take turns saying the phrase. The app always
reacts to one wake word at a time.

<img src="beelden/eigen-wakeword.webp" alt="Choosing your own wake word" width="260">

## Everything you can say

This list is also in the app, under **Commando's**. There you see for each sentence which car it works for, if not all of them.

**You add these commands first**, if your car has the button. Use **Voeg toe** (add) in the list, or all at once with **Zoek
commando's**.

- Heating and air conditioning: "Verwarm de auto", "Koel de auto", "Zet de airco aan", "Zet de airco uit"
- Sunshade: "Open het zonnescherm", "Sluit het zonnescherm"
- Your own seat: "Zet de stoelverwarming aan", "Zet de stoelverwarming uit", "Zet de stoelkoeling aan", "Zet de stoelkoeling uit"
- Passenger seat: "Verwarm de passagiersstoel", "Zet de stoelverwarming van de passagier uit", "Koel de passagiersstoel",
  "Zet de stoelkoeling van de passagier uit"
- Locks and boot: "Vergrendel de auto", "Ontgrendel de auto", "Open de koffer", "Sluit de koffer"

**These questions are built in.** What Home Assistant does not know, the app cannot tell.

- Battery and charging: "Hoeveel batterij heb ik nog?", "Hoe ver kan ik nog rijden?", "Is de auto aan het laden?",
  "Zit de laadkabel in?"
- State of your car: "Is de auto op slot?", "Zijn alle deuren dicht?", "Zijn alle ramen dicht?", "Is de koffer open?",
  "Is het zonnescherm open?", "Staat de airco aan?", "Hoe warm is het binnen?", "Staat de stoelverwarming aan?",
  "Staat de stoelkoeling aan?", "Wat is de bandenspanning?", "Wat is de kilometerstand?"
- Where: "Waar is mijn auto?", "Waar heb ik geparkeerd?"
- General: "Welk uur is het?", "Welke dag is het?"

## Where is my car?

Ask "Waar is mijn auto?". The app opens, says the address and asks whether it should navigate there. Say "ja" (yes) after the tone,
or press the button. On the screen you see a map, with your car in orange and yourself in blue. Hold your phone flat: the arrow points
to your car. If it points wrong, move your phone in a figure of eight a few times to calibrate the compass.

Set this up once, under **Instellingen > Navigatie** (navigation):

1. Choose **Google Maps** or **Waze**.
2. Press **Laat de app vanzelf openen** (open the app automatically) and allow **Display over other apps**. Otherwise you get a
   notification to tap. Android does not let apps open by themselves.
3. Allow location if you also want the distance and arrow. The map screen has a button for it.

If your phone is locked, the app does not say where your car is. You see it after unlocking. Which data goes out for this is described
under [Privacy](#privacy).

## More than one car

- If you name the car, it is about that car: "Verwarm de Volvo".
- If you name no car, the app picks the car that is clearly closest to you.
- If several are close, or the app is not sure, it asks "Voor welke wagen?" (for which car). Answer with the name, "de eerste" (the
  first) or "laat maar" (never mind).
- Give each car its own name and its own sensors. Then find the commands per car.
- For lock and boot you hear which car it is about before you confirm.
- If you remove a car, its commands disappear from the app too.
- For "Waar is mijn auto?" it never picks the closest itself, but asks which one you are looking for.

## Locks and boot

Locking is always possible. For unlocking and the boot you choose what the app asks, under **Instellingen > Slot en koffer**:

<img src="beelden/slot-en-koffer.webp" alt="Choosing how to confirm" width="260">

| Choice | What happens | Where |
|---|---|---|
| **Vingerafdruk** (fingerprint, default) | You tap the notification and confirm with your fingerprint or screen lock | Anywhere |
| **Gesproken code** (spoken code) | The app asks your code and you say the digits. Someone next to you can hear them | Only near your car |
| **Niets vragen** (no confirmation) | The app opens straight away, even with a locked screen | Only near your car |

Near your car is about 100 metres. If the app is not sure, it asks for your fingerprint anyway.

**Think about this:** with **Niets vragen**, anyone who can talk to your phone can open your car, as long as your phone is near the
car. Also when it is parked at your own front door.

## Using it away from home

At home the app works over your wifi. To use it at the shop too, your Home Assistant must be securely reachable from outside, with an
address starting with `https://`. Enter it under **Instellingen > Home Assistant > Adres onderweg**.

- The easiest way is Home Assistant Cloud (paid).
- If you already have your own https address or a VPN, that works too.
- Never open port 8123 without https on your router.

More is explained by [Home Assistant](https://www.home-assistant.io/docs/configuration/remote/).

## Updates

The app looks for new versions itself. If there is one, you see a yellow bar at the top. Press **Installeer** (install) and confirm in
the Android window. The first time, Android asks whether Hey Auto may install apps. Your settings are kept.

<img src="beelden/update.webp" alt="Yellow bar: new update available" width="260">

## Privacy

- "Hey Auto" is recognised on your phone itself. No sound is stored. If you make your own wake word, your phone learns it itself.
  Your recordings go nowhere and are erased after learning.
- What you say after that goes to your phone's speech recognition. That is usually Google's and may work online. If Dutch is installed
  on your phone, you can choose **Op telefoon** (on phone) under **Instellingen > Spraakherkenning**.
- The app talks to your own Home Assistant, and to GitHub to look for updates. There are no ads and nobody follows what you do.
- The app asks whether it may report that it works. If you say yes, it does so once, when it first tells you something about your car.
  We only count how often that happens. Nothing about you, your car or your phone is sent. The server does see your IP address, as with
  any website. You can change your choice under **Instellingen > Gegevens delen** as long as nothing has been reported.
- A log for finding faults is kept on your phone, including what the app understood. That text is erased after 7 days.
- Your token is stored encrypted on your phone. Your location is not stored.
- If you ask where your car is, your phone sends the car's position to Android's address service, usually Google's. The map comes from
  [OpenStreetMap](https://www.openstreetmap.org/copyright). That service sees your IP address and which pieces of map your phone loads,
  so roughly where you and your car are. The pieces stay on your phone for a while. Google Maps or Waze only gets your car's position
  when you navigate. If you do not ask, nothing leaves.
- As long as the app listens, Android shows a microphone icon. That is normal and cannot be turned off. It disappears with
  **Pauzeer** (pause) or **Stop**.

Erwin Dubois, the maker of Hey Auto, is responsible for your data. Send questions to hey.auto2027@gmail.com. More in the
[privacy text](https://hey-auto.ilumina.be/en/privacy.html).

## Do I have to create the sensors and commands myself?

No. They come from LeapMotor Mate, which passes them to Home Assistant through MQTT. If Hey Auto finds no commands, or there is only
one choice for the range showing 0.0 km, your car usually does not come in (completely) through LeapMotor Mate. Then follow
[the steps for LeapMotor Mate and MQTT](mate-en-mqtt.en.md).

## Something does not work

| What do you see or hear? | Try this |
|---|---|
| "Ik kan Home Assistant niet bereiken" (cannot reach Home Assistant) | Check that your phone is on your wifi and that address and port are right |
| "Op dit adres antwoordt geen Home Assistant" (no Home Assistant at this address) | Use only the start of the address, up to and including `8123` |
| "Home Assistant weigert het token" (token refused) | Make a new token and paste all of it |
| No commands found, or range 0.0 | See [Do I have to create the sensors and commands myself?](#do-i-have-to-create-the-sensors-and-commands-myself) |
| The app does not react to "Hey Auto" | Check that the start screen says **Zeg "Hey Auto"**. Set sensitivity to **Hoog** (high) |
| It stops listening after a while | Set the app's battery use to Unrestricted |
| "Sorry, dat heb ik niet verstaan" (I did not understand) | Wait for the rising tone. Check under **Instellingen > Spraakherkenning** that Dutch is possible, and try **Online** |
| The app does not open for "Waar is mijn auto?" | Tap the notification, or allow **Display over other apps** under **Instellingen > Navigatie** |
| The arrow points wrong | Hold your phone flat and move it in a figure of eight a few times |
| The range is far too high | You picked the mileage. Choose another sensor under **Auto's** |
| "De opdracht is verstuurd", but nothing happens | Try the same button in Home Assistant. If that fails too, Hey Auto is not the cause |

## Reporting a problem

1. In the app, go to **Instellingen > Problemen oplossen** (troubleshooting) and press **Bèta-bugreport**. Your browser opens a report
   with your version, phone and the last lines of the log filled in. You need a GitHub account.
2. Write what you said, what you expected and what happened. English is fine.
3. **Check everything before sending, because anyone can read your report.** What you said is not included. If the app understands you
   wrongly, you can add it with **Ook meesturen wat ik zei**. Remove what you do not want to share, and never put in a token, password,
   address or number plate.

Without the app you can also [make a report here](https://github.com/SgtMajorSnipr/hey-auto-beta/issues/new).

---

Hey Auto is a hobby project and is not connected to Leapmotor, Home Assistant, Google or the makers of LeapMotor Mate.
