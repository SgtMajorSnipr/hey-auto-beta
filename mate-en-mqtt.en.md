[Nederlands](mate-en-mqtt.md) · **English** · [Français](mate-en-mqtt.fr.md)

# Your Leapmotor in Home Assistant, for Hey Auto

How it works: LeapMotor Mate fetches your car's data, sends it through a "broker" (Mosquitto) to Home Assistant, and Hey Auto reads
it there.

**You do not create the sensors and commands yourself.** They appear by themselves once these steps are done.

**What you need:** Home Assistant OS (under Settings there is then a section **Apps**, formerly **Add-ons**) and a second Leapmotor
account.

Only type a password, token or PIN in Home Assistant or in Mate. Never send them to anyone.

## 1. Second Leapmotor account

Mate needs its own account. If it uses the same account as your phone, they keep throwing each other out.

1. Create a new account.
2. In the official Leapmotor app, share your car with that account, with all permissions and permanently.
3. Log in once with the new account in the app, check that the car is there, and log out again.

Do you already use another Leapmotor integration in Home Assistant? Turn it off, or do not give it the same account.

## 2. Install Mosquitto

1. Go to **Settings > Apps > Install app**.
2. Find **Mosquitto broker**, press **Install** and then **Start**.

## 3. Turn on MQTT in Home Assistant

1. Go to **Settings > Devices & services**.
2. If **MQTT** is at the top under "Discovered", add it. Otherwise: **Add integration**, search for **MQTT**.
3. Choose to use the Mosquitto app and confirm.

## 4. Make a user for Mate

1. Go to **Settings > People > Users > Add user**.
2. Choose a name, for example `mqttauto`, and a strong password. The names `homeassistant` and `addons` are not allowed.

If you do not see the Users tab, turn on **Advanced mode** in your profile.

## 5. Install LeapMotor Mate

1. Go to **Settings > Apps > Install app**, menu **⋮** at the top right, **Repositories**.
2. Add: `https://github.com/ProtossBlaster/leapmotor-mate-addon`
3. Install **LeapMotor Mate**, start it and open it (car icon in the sidebar).
4. Follow the steps and log in with the **second** account.

## 6. Connect Mate to the broker

In Mate: **Settings > MQTT → Home Assistant**.

| Field | Fill in |
| --- | --- |
| Enabled | on |
| Broker | `core-mosquitto` |
| Port | `1883` |
| Username and password | those from step 4 |
| Discovery | on |

Press **Test connection** and then **Save**.

## 7. Check

In Home Assistant: **Settings > Devices & services > MQTT**. After a few minutes there is a device **Leapmotor Mate**, with sensors
such as battery and range, and buttons.

## 8. Set up Hey Auto

The app is in Dutch.

1. Open your car in Hey Auto and choose Leapmotor Mate's sensors for **Batterij** (battery) and **Rijbereik** (range).
2. Go to **Commando's** and let the app find commands.

## Does it not work?

- **Test connection fails:** check that Mosquitto is started and that name and password are right.
- **No device in Home Assistant:** check that Enabled and Discovery are on, and restart Mate.
- **Values stay empty or 0:** open Mate. If it shows nothing either, check that the car is shared with the second account.
