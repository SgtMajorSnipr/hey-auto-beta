[Nederlands](mate-en-mqtt.md) · [English](mate-en-mqtt.en.md) · **Français**

# Votre Leapmotor dans Home Assistant, pour Hey Auto

Principe : LeapMotor Mate récupère les données de la voiture, les envoie par un « broker » (Mosquitto) à Home Assistant, et Hey Auto
les y lit.

**Vous ne créez pas vous-même les capteurs et les commandes.** Ils apparaissent tout seuls une fois ces étapes faites.

**Ce qu'il vous faut :** Home Assistant OS (les Paramètres ont alors une rubrique **Applications**, anciennement **Modules
complémentaires**) et un deuxième compte Leapmotor.

Ne tapez un mot de passe, un jeton ou un code PIN que dans Home Assistant ou dans Mate. Ne les envoyez jamais.

## 1. Deuxième compte Leapmotor

Mate a besoin de son propre compte. S'il utilise le même que votre téléphone, ils se déconnectent l'un l'autre sans cesse.

1. Créez un nouveau compte.
2. Dans l'application officielle Leapmotor, partagez la voiture avec ce compte, avec tous les droits et de façon permanente.
3. Connectez-vous une fois avec le nouveau compte dans l'application, vérifiez que la voiture y est, puis déconnectez-vous.

Vous utilisez déjà une autre intégration Leapmotor dans Home Assistant ? Désactivez-la, ou ne lui donnez pas le même compte.

## 2. Installer Mosquitto

1. Allez à **Paramètres > Applications > Installer une application**.
2. Cherchez **Mosquitto broker**, appuyez sur **Installer** puis **Démarrer**.

## 3. Activer MQTT dans Home Assistant

1. Allez à **Paramètres > Appareils et services**.
2. Si **MQTT** figure en haut sous « Découvert », ajoutez-le. Sinon : **Ajouter une intégration**, cherchez **MQTT**.
3. Choisissez d'utiliser l'application Mosquitto et confirmez.

## 4. Créer un utilisateur pour Mate

1. Allez à **Paramètres > Personnes > Utilisateurs > Ajouter un utilisateur**.
2. Choisissez un nom, par exemple `mqttauto`, et un mot de passe solide. Les noms `homeassistant` et `addons` sont interdits.

Si l'onglet Utilisateurs n'apparaît pas, activez le **Mode avancé** dans votre profil.

## 5. Installer LeapMotor Mate

1. Allez à **Paramètres > Applications > Installer une application**, menu **⋮** en haut à droite, **Dépôts**.
2. Ajoutez : `https://github.com/ProtossBlaster/leapmotor-mate-addon`
3. Installez **LeapMotor Mate**, démarrez-le et ouvrez-le (icône voiture dans la barre latérale).
4. Suivez les étapes et connectez-vous avec le **deuxième** compte.

## 6. Relier Mate au broker

Dans Mate : **Réglages > MQTT → Home Assistant**.

| Champ | Valeur |
| --- | --- |
| Activé | oui |
| Broker | `core-mosquitto` |
| Port | `1883` |
| Nom d'utilisateur et mot de passe | ceux de l'étape 4 |
| Discovery | oui |

Appuyez sur **Tester la connexion** puis **Enregistrer**.

## 7. Vérifier

Dans Home Assistant : **Paramètres > Appareils et services > MQTT**. Après quelques minutes, un appareil **Leapmotor Mate** apparaît,
avec des capteurs comme la batterie et l'autonomie, et des boutons.

## 8. Configurer Hey Auto

L'application est en néerlandais.

1. Ouvrez votre voiture dans Hey Auto et choisissez pour **Batterij** (batterie) et **Rijbereik** (autonomie) les capteurs de
   Leapmotor Mate.
2. Allez à **Commando's** et laissez l'application chercher les commandes.

## Ça ne marche pas ?

- **Le test de connexion échoue :** vérifiez que Mosquitto est démarré et que le nom et le mot de passe sont justes.
- **Pas d'appareil dans Home Assistant :** vérifiez qu'Activé et Discovery sont cochés, et redémarrez Mate.
- **Les valeurs restent vides ou à 0 :** ouvrez Mate. S'il ne montre rien non plus, vérifiez que la voiture est partagée avec le
  deuxième compte.
