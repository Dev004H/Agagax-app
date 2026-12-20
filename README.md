# Des trucs et des machins applicatifs

Applications faites maison, à installer sur Android.

👉 **Site : https://dev004h.github.io/Agagax-app/**

| Appli | Page | Téléchargement direct |
|---|---|---|
| AgaTV – programme TV | [Voir](https://dev004h.github.io/Agagax-app/agatv/) | [AgaTV.apk](https://github.com/Dev004H/Agagax-app/releases/download/agatv/AgaTV.apk) |
| AgaScan – que contient ce produit, et qui le fabrique ? | [Voir](https://dev004h.github.io/Agagax-app/agascan/) | [AgaScan.apk](https://github.com/Dev004H/Agagax-app/releases/download/agascan/AgaScan.apk) |
| AgaToolsIP – WhoIS, DNS, traceroute, extensions, test RBL, réseau local, Bluetooth et Wi-Fi | [Voir](https://dev004h.github.io/Agagax-app/agatoolsip/) | [AgaToolsIP.apk](https://github.com/Dev004H/Agagax-app/releases/download/agatoolsip/AgaToolsIP.apk) |
| AgaPalette – vos photos en aquarelle, en tableau ou en bande dessinée | [Voir](https://dev004h.github.io/Agagax-app/agapalette/) | [AgaPalette.apk](https://github.com/Dev004H/Agagax-app/releases/download/agapalette/AgaPalette.apk) |
| AgaBibli – la bibliothèque de livres numériques de la maison (identifiant nécessaire) | [Voir](https://dev004h.github.io/Agagax-app/agabibli/) | [AgaBibli.apk](https://github.com/Dev004H/Agagax-app/releases/download/agabibli/AgaBibli.apk) |

Première installation : [préparer son téléphone Android](https://dev004h.github.io/Agagax-app/android/).

## Organisation du dépôt

- `index.html` : accueil du site (GitHub Pages, branche `main`, racine).
- `android/` : installer et mettre à jour une appli sur Android.
- `<appli>/` : page de chaque appli et ses captures d'écran.
- `assets/` : feuille de style et icônes.
- Les APK ne sont pas dans le dépôt : chacun est attaché à une Release permanente dont le tag porte le nom de l'appli (`agatv`, `agascan`, `agatoolsip`, `agapalette`, `agabibli`). À chaque version, on remplace le fichier de cette Release et on met à jour son titre et ses nouveautés ; la page de l'appli les affiche automatiquement.
