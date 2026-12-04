# [Revenir à l'accueil](https://ohm.libre.ovh)

<img src="assets/ohm-logo.png" alt="Open Hardware Montpellier" width="160">

# AndroidServer — Un vieux téléphone recyclé en serveur

J’avais un Galaxy A3 qui traînait. L’idée était de voir s’il pouvait reprendre quelques usages d’un Raspberry Pi : faire tourner Node-RED, héberger un broker MQTT et utiliser la caméra déjà intégrée au téléphone.

Le résultat, c’est **Serveur A3**, une application Android qui pilote Mosquitto et Node-RED. Ouvre l’application pour démarrer les services, puis utilise l’éditeur Node-RED depuis un PC sur le même Wi-Fi. Une fois lancés, les services continuent à tourner quand l’interface est fermée et l’écran éteint.

Ce dépôt contient la présentation et le guide de reproduction. Le prompt à la fin sert à recréer une application adaptée au téléphone disponible.

## L’application en images

Captures prises directement sur le Galaxy A3. Clique sur une image pour l’ouvrir en taille réelle.

| Général | Node-RED | Mosquitto | Maintenance |
| --- | --- | --- | --- |
| [<img src="assets/captures/01-general.png" alt="État des services dans Général" width="160">](assets/captures/01-general.png) | [<img src="assets/captures/03-node-red.png" alt="Commandes et connexion à Node-RED" width="160">](assets/captures/03-node-red.png) | [<img src="assets/captures/05-mosquitto.png" alt="Commandes et réglages Mosquitto" width="160">](assets/captures/05-mosquitto.png) | [<img src="assets/captures/07-maintenance.png" alt="Journaux et vérification des composants" width="160">](assets/captures/07-maintenance.png) |

Vues de détail : [Accès à distance](assets/captures/02-acces-a-distance.png), [Réglages Node-RED et web](assets/captures/04-node-red-reglages.png) et [Réglages Mosquitto](assets/captures/06-mosquitto-reglages.png).

## Architecture

```mermaid
flowchart TB
    subgraph DISTANT["Depuis Internet"]
        USER["Navigateur distant"]
        CF["Cloudflare Tunnel<br/>Adresse HTTPS publique"]
        GOOGLE["Google Cloud<br/>Connexion OAuth à l’éditeur"]
        USER -->|"Accès distant"| CF
        USER <-->|"Connexion Google si activée"| GOOGLE
    end

    subgraph LOCAL["Chez toi · Réseau Wi-Fi local"]
        PC["PC et appareils sur le Wi-Fi"]

        subgraph A3["Galaxy A3 · Termux"]
            TUNNEL["Connecteur cloudflared"]
            NR["Node-RED · port 1880"]
            MQTT["Mosquitto · port 1883<br/>MQTT local uniquement"]
            CAM["Caméra du téléphone"]

            TUNNEL -->|"Relais HTTP sur localhost"| NR
            NR -->|"Capture à la demande"| CAM
        end

        PC -->|"Accès local à Node-RED"| NR
        PC <-->|"Messages MQTT"| MQTT
    end

    TUNNEL <-->|"Tunnel ouvert par le téléphone"| CF
    NR -.->|"Vérifie l’identité Google"| GOOGLE
```

## Prérequis

- Un téléphone Android fonctionnel, son câble USB **de données** et un accès Wi-Fi.
- Un PC avec **Android SDK Platform-Tools** pour piloter le téléphone avec `adb`. Android Studio peut installer les Platform-Tools via **SDK Manager → SDK Tools**. Pour utiliser ADB seul, [télécharger les Platform-Tools](https://developer.android.com/tools/releases/platform-tools) et ajouter leur dossier au PATH ou appeler l’exécutable avec son chemin complet.
- Pour fabriquer l’APK, installer [Android Studio](https://developer.android.com/studio), la **plateforme Android SDK** correspondant au `compileSdk` du projet et les **Android SDK Build-Tools**. Utiliser un JDK compatible avec le plugin Android Gradle du projet. Le JDK livré avec Android Studio peut servir en ligne de commande via `JAVA_HOME` si sa version convient. Le prototype utilisait SDK 36, un JDK 21 et le wrapper Gradle fourni par le projet. [Compilation Android en ligne de commande](https://developer.android.com/build/building-cmdline)
- [Termux](https://github.com/termux/termux-app) sur le téléphone. Si tu ajoutes Termux:API, prends les deux applications depuis la même source pour que leurs signatures soient compatibles. Ouvre Termux une première fois pour initialiser son environnement.
- Un domaine géré par Cloudflare uniquement si tu veux l’accès distant avec un nom de domaine.

### Préparer le téléphone et vérifier ADB

1. Sur le Galaxy A3, ouvre **Paramètres → À propos du téléphone → Informations sur le logiciel**. Appuie sept fois sur **Numéro de version**. Le chemin varie suivant le fabricant.
2. Ouvre **Options de développement** et active **Débogage USB**. Branche le téléphone déverrouillé au PC et accepte l’autorisation de débogage qui s’affiche.
3. Vérifie la connexion dans un terminal du PC :

```sh
adb devices -l
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.product.cpu.abilist
```

Le téléphone doit apparaître avec l’état `device`. Si ADB affiche `unauthorized`, accepte la demande sur le téléphone. Si la liste est vide, essaie un autre câble ou port USB et, sous Windows, vérifie le pilote USB du fabricant. [Options de développement Android](https://developer.android.com/studio/debug/dev-options)

## Comment on l’a fait

### 1. Installer les services dans Termux

Le prototype tourne sur un **Galaxy A3 SM-A320FL**, sous **Android 8**, avec un environnement ARM 32 bits. Dans Termux sur le téléphone :

```sh
pkg update
pkg install nodejs-lts mosquitto
npm install -g node-red@5.0.10
```

Vérifie la compatibilité des versions sur ton appareil. Sur l’A3, on a dû mettre à jour le paquet `libc++` parce que Node.js ne démarrait pas avec la bibliothèque déjà installée. Une fois configuré, Mosquitto écoute par défaut sur **1883** et Node-RED sur **1880**. Configure les identifiants avant d’ouvrir ces services au réseau. [Node-RED sur Android](https://nodered.org/docs/getting-started/android)

### 2. Créer l’application de gestion

L’APK est une interface Android native. Elle écrit les réglages et demande à Termux de démarrer ou d’arrêter les services via [RUN_COMMAND](https://github.com/termux/termux-app/wiki/RUN_COMMAND-Intent). Cette intégration demande d’autoriser l’application à exécuter des commandes dans Termux et d’activer `allow-external-apps` dans les réglages Termux.

- **Général** affiche l’état, les adresses et les commandes du tunnel.
- **Node-RED** gère le service, la connexion à l’éditeur et la protection des pages et API.
- **Mosquitto** gère le service, le port et les identifiants MQTT.
- **Maintenance** affiche les journaux et permet de vérifier les composants.

Les sauvegardes Node-RED et Mosquitto sont séparées. Après un redémarrage du téléphone, le lancement reste manuel.

**Fabriquer et installer l’APK.** Depuis la racine du projet Android obtenu, lance le wrapper Gradle. Cet exemple reprend le nom du module du prototype, `server-manager`. Adapte-le si ton projet utilise un autre nom.

```powershell
.\gradlew.bat :server-manager:assembleDebug
adb install -r .\server-manager\build\outputs\apk\debug\server-manager-debug.apk
```

Sous macOS ou Linux, utilise `./gradlew` et des chemins avec `/`. Si plusieurs appareils sont branchés, utilise `adb -s <numero-de-serie> install -r <chemin-apk>`. Pour distribuer l’application au-delà de la démo, prépare une version signée et garde la clé de signature privée.

### 3. Ajouter le tunnel et la caméra

[Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/) publie Node-RED en HTTPS. Le connecteur tourne sur le téléphone et la route vise `http://127.0.0.1:1880`. L’interface Android permet d’activer et de couper le tunnel. MQTT reste sur le LAN. L’éditeur utilise son propre mot de passe ou une connexion Google via OAuth. Les routes HTTP des flows ont un réglage séparé : **Mot de passe** ou **Sans mot de passe**. Si tu choisis ce dernier mode, protège dans tes flows les routes qui exposent des données ou déclenchent des actions. Une adresse difficile à deviner reste une adresse publique si le tunnel l’expose. [Authentification Node-RED](https://nodered.org/docs/user-guide/runtime/securing-node-red/)

Avec [Termux:API](https://github.com/termux/termux-api), le paquet `termux-api` et l’autorisation caméra, un nœud `exec` peut déclencher `termux-camera-photo`. Le flow lit le JPEG et le renvoie avec `Content-Type: image/jpeg` pour l’afficher dans le navigateur. La démo utilise une image à la demande.

Sur l’A3, on a vérifié le démarrage et l’arrêt, le trafic MQTT, l’accès à l’éditeur par tunnel et la capture depuis un flow. Les services sont restés joignables pendant un essai écran éteint. La capture écran éteint et la disponibilité sur plusieurs jours restent à vérifier.

### 4. Connecter l’éditeur Node-RED avec Google

Serveur A3 propose deux modes pour **l’éditeur et son API d’administration** : mot de passe ou Google. Le mode Google passe par OAuth directement dans Node-RED, via la stratégie Passport Google. Il fonctionne derrière le tunnel Cloudflare. [Documentation Node-RED sur les stratégies OAuth](https://nodered.org/docs/user-guide/runtime/securing-node-red/#oauthopenid-based-authentication)

1. Dans **Google Cloud → Google Auth Platform**, configure les informations de l’application et son audience. Si l’application OAuth est en mode **Test**, ajoute les comptes qui doivent pouvoir se connecter dans la liste des utilisateurs de test.
2. Crée un client OAuth de type **Application Web** et ajoute l’URI de redirection exacte. Remplace le domaine de l’exemple par celui de ton éditeur Node-RED.

   ```text
   https://nodered.example.org/auth/strategy/callback
   ```

3. Télécharge le JSON du client OAuth, copie-le sur le téléphone, puis ouvre **Serveur A3 → Node-RED → Connexion avec Google → Importer le JSON Google**. L’import remplit l’identifiant du client et le secret. Garde ce fichier privé.
4. Ajoute dans Serveur A3 les adresses Google qui peuvent administrer Node-RED. Sépare-les par des virgules ou des retours à la ligne. Le JSON ne contient pas cette liste.
5. Avec le tunnel actif, appuie sur **Activer**, puis ouvre l’éditeur via son adresse HTTPS et clique sur **Se connecter avec Google**. Si la connexion échoue, tu peux revenir au mot de passe depuis le téléphone.

La liste Google Cloud autorise les testeurs à utiliser l’application OAuth. La liste dans Serveur A3 décide quels comptes Google vérifiés peuvent administrer Node-RED, y compris si l’application OAuth passe en production. Les pages et API créées par les flows, comme la caméra, suivent leur propre réglage web. [Configuration OAuth Google](https://developers.google.com/identity/openid-connect/openid-connect)

## Prompt à copier pour reproduire le projet

```text
Je veux recycler un téléphone [marque et modèle] sous Android [version]
en serveur. Mon PC est sous [Windows / macOS / Linux]. Travaille par
étapes, avec la ROM d’origine et sans root.

1. Aide-moi à activer le mode développeur et le débogage USB. Installe ou
   localise Android SDK Platform-Tools, vérifie adb devices -l, puis
   relève le modèle, la version Android et l’architecture du téléphone.
2. Vérifie les versions compatibles de Termux, Node.js, Mosquitto et
   Node-RED. Installe les services et valide les échanges MQTT et
   l’accès à Node-RED depuis mon PC sur le Wi-Fi.
3. Crée une application Android avec quatre onglets : Général, Node-RED,
   Mosquitto et Maintenance. Elle doit démarrer et arrêter les services,
   afficher leur état, gérer identifiants et ports, et enregistrer
   séparément les réglages de chaque service. Démarrage manuel après
   reboot et fonctionnement des services quand l’interface est fermée.
4. Configure le SDK, les Build-Tools et le JDK pour le projet. Utilise
   le wrapper Gradle pour produire un APK et installe-le via ADB.
5. En option, ajoute un tunnel Cloudflare pour Node-RED sur [mon domaine].
   Le tunnel doit pouvoir être activé et coupé dans l’application.
   Garde MQTT sur le LAN et protège l’éditeur. Pour les pages HTTP,
   propose Mot de passe ou Sans mot de passe. Laisse la protection
   active par défaut. Si possible, ajoute un flow de photo avec Termux:API.
6. Livre les sources, l’APK, les étapes de reproduction et les résultats
   des tests réalisés sur mon téléphone. Garde mes mots de passe et
   jetons hors du dépôt et du chat.
```
