[Nederlands](README.md) · [English](README.en.md) · **Français**

# Hey Auto, version d'essai

Parlez à votre Leapmotor via votre propre Home Assistant. Dites « Hey Auto » puis ce que vous voulez savoir ou faire, même quand
votre téléphone est verrouillé.

> **L'application elle-même est pour l'instant en néerlandais.** Ses écrans, sa voix et les commandes à prononcer sont en
> néerlandais. Dans ce guide, les noms des boutons et les phrases à dire restent en néerlandais, avec leur sens en français.

**[Télécharger l'application](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk)** (28 Mo, Android 10 ou plus récent)

<p>
<img src="beelden/start.webp" alt="Écran d'accueil : l'application attend Hey Auto" width="240">
<img src="beelden/antwoord.webp" alt="L'application indique la batterie et l'autonomie restantes" width="240">
<img src="beelden/commandos.webp" alt="Liste des commandes" width="240">
</p>

*Tous les noms et chiffres sur les écrans sont des exemples.*

- [Que fait l'application ?](#que-fait-lapplication-)
- [Ce qu'il vous faut](#ce-quil-vous-faut)
- [Installation](#installation)
- [Configuration, pas à pas](#configuration-pas-à-pas)
- [Utilisation](#utilisation)
- [Où est ma voiture ?](#où-est-ma-voiture-)
- [Plusieurs voitures](#plusieurs-voitures)
- [Verrouillage et coffre](#verrouillage-et-coffre)
- [En déplacement](#en-déplacement)
- [Mises à jour](#mises-à-jour)
- [Vie privée](#vie-privée)
- [Quelque chose ne marche pas](#quelque-chose-ne-marche-pas)
- [Signaler un problème](#signaler-un-problème)

> **C'est une version d'essai et elle commande votre vraie voiture.** Restez à côté de la voiture lors des premiers essais et gardez
> toujours votre clé ou carte à portée de main. Ne configurez pas l'application en conduisant.

## Que fait l'application ?

| Dites après « Hey Auto » | Ce qui se passe |
|---|---|
| « Hoeveel batterij heb ik nog? » (combien de batterie reste-t-il) ou « Hoe ver kan ik nog rijden? » (quelle autonomie) | Vous entendez la batterie et l'autonomie |
| « Verwarm de auto » (chauffe la voiture) ou « Koel de auto » (refroidis la voiture) | Chauffage ou refroidissement activé |
| « Zet de airco aan » / « Zet de airco uit » | Climatisation activée ou coupée |
| « Open het zonnescherm » / « Sluit het zonnescherm » | Pare-soleil ouvert ou fermé |
| « Zet de stoelverwarming aan » (siège chauffant) ou « Koel de passagiersstoel » (ventile le siège passager) | Chauffage et ventilation des deux sièges avant |
| « Vergrendel de auto » (verrouille), « Ontgrendel de auto » (déverrouille) ou « Open de koffer » (ouvre le coffre) | Verrouillage et coffre, avec une [vérification en plus](#verrouillage-et-coffre) |
| « Is het zonnescherm open? », « Is de auto op slot? » (est-elle fermée à clé), « Hoe warm is het binnen? » (température) ou « Wat is de bandenspanning? » (pression des pneus) | L'application vous dit l'état de la voiture |
| « Waar is mijn auto? » (où est ma voiture) ou « Waar heb ik geparkeerd? » | Vous entendez l'adresse, voyez une [carte](#où-est-ma-voiture-) et pouvez y naviguer |
| « Welk uur is het? » (quelle heure est-il) ou « Welke dag is het? » (quel jour) | Heure et date |

Toutes les phrases sont sous [Tout ce que vous pouvez dire](#tout-ce-que-vous-pouvez-dire).

## Ce qu'il vous faut

- Un téléphone avec Android 10 ou plus récent. Un iPhone ne convient pas.
- Un [Home Assistant](https://www.home-assistant.io/) fonctionnel avec LeapMotor Mate, où votre voiture se trouve déjà.
  Elle n'y est pas encore ? Suivez [les étapes pour LeapMotor Mate et MQTT](mate-en-mqtt.fr.md).
- Un service vocal sur votre téléphone qui comprend le néerlandais. Sur la plupart des téléphones, c'est celui de Google.

## Installation

1. Ouvrez [le téléchargement](https://github.com/SgtMajorSnipr/hey-auto-beta/raw/updates/hey-auto.apk) sur votre téléphone.
2. Touchez le fichier téléchargé `hey-auto.apk`.
3. Android vous avertit, car l'application ne vient pas du Play Store. Autorisez l'installation depuis cette source et revenez.
4. Touchez **Installer** puis **Ouvrir**.

Sur votre téléphone, l'application s'appelle **Hey Auto**, avec une étiquette jaune **BÈTA** sur l'icône.

Ne téléchargez l'application que sur cette page.

## Configuration, pas à pas

La première fois, l'application ouvre d'elle-même l'aide à la configuration. Plus tard, vous la trouvez sous **Instellingen > Hulp
bij het instellen** (Réglages > Aide à la configuration). Prenez un moment chez vous, sur votre propre wifi.

<img src="beelden/instellen.webp" alt="L'aide à la configuration" width="260">

### Étape 1 : reliez Home Assistant

L'application a besoin de l'adresse de votre Home Assistant et d'un jeton. Un jeton est une longue clé qui laisse entrer
l'application sans votre mot de passe.

1. Ouvrez Home Assistant dans votre navigateur et connectez-vous.
2. Cliquez sur votre nom en bas à gauche et choisissez **Sécurité**.
3. Allez à **Jetons d'accès longue durée** et créez un jeton nommé *Hey Auto*.
4. Copiez le jeton tout de suite. Home Assistant ne le montre qu'une fois.
5. Dans l'application, appuyez sur **Verbind Home Assistant** (se connecter à Home Assistant).
6. Sous **Adres thuis** (adresse du serveur à domicile), saisissez le début de l'adresse de votre navigateur, par exemple
   `http://192.168.1.100:8123`. Laissez de côté ce qui suit `8123`.
7. Laissez **Adres onderweg** (adresse du serveur à distance) vide pour l'instant.
8. Collez le jeton sous **Toegangstoken** et appuyez sur **Bewaar en test** (enregistrer et tester).

**Verbonden** (connecté) apparaît. Revenez avec la flèche en haut à gauche.

<img src="beelden/home-assistant.webp" alt="Saisir l'adresse et le jeton" width="260">

**Ne donnez votre jeton à personne**, pas non plus dans un signalement ici. Qui l'a peut commander votre Home Assistant.

### Étape 2 : ajoutez votre voiture

1. Appuyez sur **Voeg auto toe** (ajouter une voiture).
2. Donnez un nom à votre voiture, tel que l'application doit le prononcer. Dans les autres noms, vous pouvez mettre *Leapmotor*.
3. Choisissez un modèle et une couleur qui ressemblent à votre voiture.
4. Sous **Gegevens uit Home Assistant** (données de Home Assistant), touchez **Batterij** (batterie) et choisissez le capteur de
   batterie de votre voiture. Vous voyez sa valeur actuelle.
5. Faites de même pour **Rijbereik** (autonomie). Attention : ne prenez pas le kilométrage (*odometer*).
6. Appuyez sur **Bewaar** (enregistrer).

<img src="beelden/auto.webp" alt="Nom, modèle, couleur et capteurs de votre voiture" width="260">

### Étape 3 : cherchez les commandes

1. Appuyez sur **Zoek commando's** (chercher des commandes). L'application cherche les boutons de votre voiture dans Home Assistant.
   Avec plusieurs voitures, choisissez d'abord laquelle.
2. Désactivez ce que vous ne voulez pas utiliser.
3. Appuyez sur le bouton en bas pour les ajouter.

<img src="beelden/commandos-zoeken.webp" alt="Les commandes trouvées" width="260">

L'application ne trouve rien ? Pour l'instant elle ne reconnaît que les boutons de LeapMotor Mate. Allez à **Commando's > Maak zelf
een commando** (créer une commande personnalisée) et choisissez vous-même le bouton et les phrases.

### Étape 4 : commencez à écouter

1. Lisez l'explication et appuyez sur **Start**.
2. Android demande si l'application peut utiliser le micro. Choisissez **Lorsque l'appli est utilisée**.
3. Autorisez aussi les notifications. Vous voyez ainsi toujours qu'elle écoute, et pouvez l'arrêter là.

<img src="beelden/luisteren.webp" alt="L'étape pour commencer à écouter" width="260">

Ensuite, allez à **Instellingen** (réglages). S'il est écrit « Android kan de app stoppen » (Android peut arrêter l'application) en
haut, appuyez sur **Los op** (résoudre) et mettez l'utilisation de la batterie sur **Sans restriction**. Sinon Android peut arrêter
l'écoute après un moment.

### Étape 5 : activez la localisation (vous pouvez passer)

La localisation sert à :

- ouvrir la voiture ou le coffre sans empreinte. L'application vérifie alors que le téléphone est près de la voiture ;
- montrer la distance et la direction pour « Waar is mijn auto? » ;
- choisir elle-même la voiture la plus proche, si vous en avez plusieurs.

1. Appuyez sur **Zet locatie aan** (activer la localisation).
2. Choisissez **Position précise** et **Lorsque l'appli est utilisée**.
3. Si la localisation du téléphone est coupée, appuyez encore. L'application ouvre le bon réglage d'Android.

**Terminé !** Dites « Hey Auto, hoeveel batterij heb ik nog? »

## Utilisation

1. Dites « Hey Auto ». L'application émet un son montant. Attendez-le avant de continuer.
2. Dites ce que vous voulez. Pas besoin de retenir les phrases exactes : « verwarm mijn zetel » marche aussi.
3. Après une seconde de silence, vous entendez un son descendant. Puis l'application répond.

- Vous pouvez aussi enchaîner sans pause : « Hey Auto, verwarm de auto ». Sur Android 12 ou antérieur, attendez le son.
- Vous pouvez aussi toucher l'écran d'accueil au lieu de dire « Hey Auto ».
- **« De opdracht is verstuurd »** (la commande est envoyée) signifie que Home Assistant l'a reçue. Vérifiez que la voiture l'a fait.
- Après un redémarrage du téléphone ou une mise à jour, ouvrez l'application et appuyez à nouveau sur **Start**. Android ne le permet
  pas automatiquement.
- Vous préférez dire autre chose que « Hey Auto » ? [C'est possible](#un-autre-mot-dactivation).
- L'application réagit trop souvent ou trop peu ? Réglez la sensibilité sous **Instellingen > Wakeword**.

## Un autre mot d'activation

Sous **Instellingen > Wakeword**, choisissez « Hey Auto » ou « Hi Mate ». Vous pouvez aussi choisir le vôtre, comme « Hey Bliksem ».
C'est un essai, dites-nous donc si cela marche bien chez vous.

1. Appuyez sur **Maak een eigen wakeword** (créer un mot d'activation personnalisé) et tapez votre phrase.
2. Dites-la cinq fois, un peu différemment : normalement, plus vite, plus bas et d'un peu plus loin.
3. L'application l'apprend sur votre téléphone. Cela peut prendre une minute.
4. Appuyez sur **Probeer** (tester) et dites la phrase. Si elle vous entend, appuyez sur **Gebruik** (utiliser).

**Choisissez une phrase claire.**

- Bien : « Hey Bliksem ». Deux ou trois mots que vous ne dites jamais à la suite autrement.
- Pas bien : « Max » ou « Goeiemorgen ». Trop court ou trop courant, l'application réagirait souvent toute seule.

L'application apprend votre voix et entend moins bien les autres. Si vous êtes deux, dites la phrase à tour de rôle. Elle réagit
toujours à un seul mot d'activation à la fois.

<img src="beelden/eigen-wakeword.webp" alt="Choisir son mot d'activation" width="260">

## Tout ce que vous pouvez dire

Cette liste est aussi dans l'application, sous **Commando's**. On y voit pour chaque phrase pour quelle voiture elle marche, si ce
n'est pas pour toutes.

**Ajoutez d'abord ces commandes**, si votre voiture a le bouton. Avec **Voeg toe** (ajouter) dans la liste, ou toutes à la fois avec
**Zoek commando's**.

- Chauffage et climatisation : « Verwarm de auto », « Koel de auto », « Zet de airco aan », « Zet de airco uit »
- Pare-soleil : « Open het zonnescherm », « Sluit het zonnescherm »
- Votre siège : « Zet de stoelverwarming aan », « Zet de stoelverwarming uit », « Zet de stoelkoeling aan », « Zet de stoelkoeling uit »
- Siège passager : « Verwarm de passagiersstoel », « Zet de stoelverwarming van de passagier uit », « Koel de passagiersstoel »,
  « Zet de stoelkoeling van de passagier uit »
- Verrouillage et coffre : « Vergrendel de auto », « Ontgrendel de auto », « Open de koffer », « Sluit de koffer »

**Ces questions sont intégrées.** Ce que Home Assistant ne sait pas, l'application ne peut pas le dire.

- Batterie et charge : « Hoeveel batterij heb ik nog? », « Hoe ver kan ik nog rijden? », « Is de auto aan het laden? »,
  « Zit de laadkabel in? »
- État de la voiture : « Is de auto op slot? », « Zijn alle deuren dicht? », « Zijn alle ramen dicht? », « Is de koffer open? »,
  « Is het zonnescherm open? », « Staat de airco aan? », « Hoe warm is het binnen? », « Staat de stoelverwarming aan? »,
  « Staat de stoelkoeling aan? », « Wat is de bandenspanning? », « Wat is de kilometerstand? »
- Où : « Waar is mijn auto? », « Waar heb ik geparkeerd? »
- Général : « Welk uur is het? », « Welke dag is het? »

## Où est ma voiture ?

Demandez « Waar is mijn auto? ». L'application s'ouvre, dit l'adresse et demande si elle doit vous y guider. Dites « ja » (oui) après
le son, ou appuyez sur le bouton. L'écran montre une carte, avec la voiture en orange et vous en bleu. Tenez le téléphone à plat : la
flèche indique la voiture. Si elle se trompe, faites quelques huit avec le téléphone pour étalonner la boussole.

Réglez cela une fois, sous **Instellingen > Navigatie** (navigation) :

1. Choisissez **Google Maps** ou **Waze**.
2. Appuyez sur **Laat de app vanzelf openen** (ouvrir l'appli automatiquement) et autorisez **Superposition sur d'autres applis**.
   Sinon vous recevez une notification à toucher. Android ne laisse pas les applications s'ouvrir seules.
3. Autorisez la localisation si vous voulez aussi la distance et la flèche. L'écran de la carte a un bouton pour cela.

Si le téléphone est verrouillé, l'application ne dit pas où est la voiture. Vous le voyez après déverrouillage. Les données envoyées
pour cela sont décrites sous [Vie privée](#vie-privée).

## Plusieurs voitures

- Si vous nommez la voiture, il s'agit d'elle : « Verwarm de Volvo ».
- Sinon, l'application choisit la voiture nettement la plus proche de vous.
- Si plusieurs sont proches, ou en cas de doute, elle demande « Voor welke wagen? » (pour quelle voiture). Répondez par le nom, « de
  eerste » (la première) ou « laat maar » (laisse tomber).
- Donnez à chaque voiture son nom et ses capteurs. Cherchez ensuite les commandes par voiture.
- Pour la serrure et le coffre, vous entendez de quelle voiture il s'agit avant de confirmer.
- Si vous supprimez une voiture, ses commandes disparaissent aussi.
- Pour « Waar is mijn auto? », elle ne choisit jamais la plus proche d'elle-même, mais demande laquelle vous cherchez.

## Verrouillage et coffre

Verrouiller est toujours possible. Pour déverrouiller et pour le coffre, vous choisissez ce que l'application demande, sous
**Instellingen > Slot en koffer** :

<img src="beelden/slot-en-koffer.webp" alt="Choisir comment confirmer" width="260">

| Choix | Ce qui se passe | Où |
|---|---|---|
| **Vingerafdruk** (empreinte, par défaut) | Vous touchez la notification et confirmez avec l'empreinte ou le verrouillage d'écran | Partout |
| **Gesproken code** (code vocal) | L'application demande votre code et vous dites les chiffres. Une personne à côté peut les entendre | Seulement près de la voiture |
| **Niets vragen** (sans confirmation) | L'application ouvre tout de suite, même écran verrouillé | Seulement près de la voiture |

« Près de la voiture » signifie environ 100 mètres. En cas de doute, l'application demande quand même l'empreinte.

**Réfléchissez bien :** avec **Niets vragen**, toute personne qui peut parler à votre téléphone peut ouvrir la voiture, tant que le
téléphone est près d'elle. Aussi quand elle est devant chez vous.

## En déplacement

À la maison, l'application passe par votre wifi. Pour l'utiliser aussi au magasin, votre Home Assistant doit être accessible de façon
sécurisée depuis l'extérieur, avec une adresse commençant par `https://`. Saisissez-la sous **Instellingen > Home Assistant > Adres
onderweg**.

- Le plus simple est Home Assistant Cloud (payant).
- Si vous avez déjà votre adresse https ou un VPN, cela convient aussi.
- N'ouvrez jamais le port 8123 sans https sur votre routeur.

Plus d'explications chez [Home Assistant](https://www.home-assistant.io/docs/configuration/remote/) (en anglais).

## Mises à jour

L'application cherche elle-même les nouvelles versions. S'il y en a une, une barre jaune apparaît en haut. Appuyez sur **Installeer**
(installer) et confirmez dans la fenêtre d'Android. La première fois, Android demande si Hey Auto peut installer des applications. Vos
réglages sont conservés.

<img src="beelden/update.webp" alt="Barre jaune : nouvelle mise à jour disponible" width="260">

## Vie privée

- « Hey Auto » est reconnu sur le téléphone même. Aucun son n'est conservé. Si vous créez votre mot d'activation, le téléphone l'apprend
  lui-même. Vos enregistrements ne vont nulle part et sont effacés après l'apprentissage.
- Ce que vous dites ensuite va à la reconnaissance vocale du téléphone. C'est généralement celle de Google, qui peut fonctionner en
  ligne. Si le néerlandais est installé, vous pouvez choisir **Op telefoon** (sur le téléphone) sous **Instellingen >
  Spraakherkenning**.
- L'application parle à votre Home Assistant, et à GitHub pour chercher les mises à jour. Pas de publicité, et personne ne suit ce que
  vous faites.
- L'application demande si elle peut signaler qu'elle fonctionne. Si vous dites oui, elle le fait une seule fois, quand elle vous dit
  pour la première fois quelque chose sur votre voiture. Nous comptons seulement combien de fois cela arrive. Rien sur vous, votre
  voiture ou votre téléphone n'est envoyé. Le serveur voit votre adresse IP, comme tout site web. Vous pouvez changer d'avis sous
  **Instellingen > Gegevens delen** tant que rien n'a été signalé.
- Un journal pour chercher les erreurs est gardé sur le téléphone, avec aussi ce que l'application a compris. Ce texte est effacé après
  7 jours.
- Votre jeton est chiffré sur le téléphone. Votre position n'est pas conservée.
- Si vous demandez où est la voiture, le téléphone envoie sa position au service d'adresses d'Android, généralement celui de Google. La
  carte vient d'[OpenStreetMap](https://www.openstreetmap.org/copyright). Ce service voit votre adresse IP et les morceaux de carte
  chargés, donc à peu près où vous et la voiture êtes. Les morceaux restent un moment sur le téléphone. Google Maps ou Waze ne reçoit
  la position que si vous naviguez. Si vous ne demandez rien, rien ne part.
- Tant que l'application écoute, Android montre une icône de micro. C'est normal et cela ne peut pas être désactivé. Elle disparaît
  avec **Pauzeer** (pause) ou **Stop**.

Le responsable de vos données est Erwin Dubois, l'auteur de Hey Auto. Écrivez vos questions à hey.auto2027@gmail.com. Plus dans le
[texte sur la vie privée](https://hey-auto.ilumina.be/fr/confidentialite.html).

## Faut-il créer soi-même les capteurs et les commandes ?

Non. Ils viennent de LeapMotor Mate, qui les transmet à Home Assistant par MQTT. Si Hey Auto ne trouve aucune commande, ou s'il n'y a
qu'un seul choix pour l'autonomie affichant 0,0 km, la voiture n'arrive généralement pas (complètement) via LeapMotor Mate. Suivez
alors [les étapes pour LeapMotor Mate et MQTT](mate-en-mqtt.fr.md).

## Quelque chose ne marche pas

| Que voyez-vous ou entendez-vous ? | Essayez ceci |
|---|---|
| « Ik kan Home Assistant niet bereiken » (Home Assistant injoignable) | Vérifiez que le téléphone est sur votre wifi et que l'adresse et le port sont justes |
| « Op dit adres antwoordt geen Home Assistant » (pas de Home Assistant à cette adresse) | Ne gardez que le début de l'adresse, jusqu'à `8123` compris |
| « Home Assistant weigert het token » (jeton refusé) | Créez un nouveau jeton et collez-le en entier |
| Aucune commande trouvée, ou autonomie 0,0 | Voir [Faut-il créer soi-même les capteurs et les commandes ?](#faut-il-créer-soi-même-les-capteurs-et-les-commandes-) |
| L'application ne réagit pas à « Hey Auto » | Vérifiez que l'accueil affiche **Zeg "Hey Auto"**. Mettez la sensibilité sur **Hoog** (haute) |
| Elle arrête d'écouter après un moment | Mettez l'utilisation de la batterie sur Sans restriction |
| « Sorry, dat heb ik niet verstaan » (je n'ai pas compris) | Attendez le son montant. Vérifiez sous **Instellingen > Spraakherkenning** que le néerlandais est possible, et essayez **Online** |
| L'application ne s'ouvre pas pour « Waar is mijn auto? » | Touchez la notification, ou autorisez **Superposition sur d'autres applis** sous **Instellingen > Navigatie** |
| La flèche se trompe | Tenez le téléphone à plat et faites quelques huit |
| L'autonomie est beaucoup trop élevée | Vous avez choisi le kilométrage. Prenez un autre capteur sous **Auto's** |
| « De opdracht is verstuurd », mais rien ne se passe | Essayez le même bouton dans Home Assistant. S'il ne marche pas non plus, Hey Auto n'est pas en cause |

## Signaler un problème

1. Dans l'application, allez à **Instellingen > Problemen oplossen** (dépannage) et appuyez sur **Bèta-bugreport**. Le navigateur
   ouvre un signalement avec la version, le téléphone et les dernières lignes du journal déjà remplis. Il faut un compte GitHub.
2. Écrivez ce que vous avez dit, ce que vous attendiez et ce qui s'est passé. Le français convient.
3. **Vérifiez tout avant d'envoyer, car tout le monde peut lire votre signalement.** Ce que vous avez dit n'y est pas. Si
   l'application vous comprend mal, vous pouvez l'ajouter avec **Ook meesturen wat ik zei**. Retirez ce que vous ne voulez pas
   partager, et n'y mettez jamais de jeton, mot de passe, adresse ou plaque.

Sans l'application, vous pouvez aussi [créer un signalement ici](https://github.com/SgtMajorSnipr/hey-auto-beta/issues/new).

---

Hey Auto est un projet de loisir, sans lien avec Leapmotor, Home Assistant, Google ou les auteurs de LeapMotor Mate.
