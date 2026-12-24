<p align="center">
  <img src="logo/heno_logo_sombre.svg" alt="HENO ORGANIZER" width="360">
</p>

<p align="center">
  <b>Vos fichiers rangés. Votre temps retrouvé.</b><br>
  Le logiciel Windows qui trie, renomme et retrouve les fichiers de votre PC.
</p>

<p align="center">
  <a href="../../releases/latest">Télécharger</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#contact">Contact</a>
</p>

<p align="center">
  <img src="captures/v22_tiro.webp" alt="HENO ORGANIZER 2.2 avec un fond d'écran photo et Tiro, l'assistant" width="900">
</p>

---

## Sommaire

- [Présentation](#présentation)
- [Nouveautés de la version 2.2](#nouveautés-de-la-version-22)
- [Fonctionnalités](#fonctionnalités)
- [Tiro, l'assistant](#tiro-lassistant)
- [Installation](#installation)
- [Confidentialité et sécurité](#confidentialité-et-sécurité)
- [Organisation du dépôt](#organisation-du-dépôt)
- [Mettre le site en ligne](#mettre-le-site-en-ligne)
- [Contact](#contact)

## Présentation

HENO ORGANIZER analyse un dossier de votre PC et vous propose de le ranger : factures, devis, photos, cours, papiers… Chaque document trouve sa place, et **rien ne bouge sans votre accord**.

Il est pensé d'abord pour les entrepreneurs, et il est utile à tout le monde : élèves, étudiants, familles, créateurs, écoles, cabinets de santé, mairies et associations.

| | |
|---|---|
| **Système** | Windows 10 et 11 (64 bits) |
| **Prix** | Gratuit |
| **Droits administrateur** | Pas nécessaires |
| **Connexion Internet** | Pas nécessaire : tout reste sur votre PC |

## Nouveautés de la version 2.2

<img src="captures/v22_fonds.webp" alt="Choix du thème et du fond d'écran dans les Paramètres" width="900">

- **Fonds d'écran photo** : champs, étang, chemin, ponton… ou votre propre image, avec la possibilité d'en changer toutes les 10 minutes.
- **Panneaux translucides** : le fond reste visible sous chaque page.
- **Nouvelles icônes** : des dossiers et des raccourcis faciles à reconnaître dans l'Explorateur.
- **Thème sombre, clair ou « comme Windows »**.

## Fonctionnalités

| Fonction | À quoi elle sert |
|---|---|
| **Tableau de bord** | Votre dossier en un coup d'œil : fichiers, place utilisée, gros fichiers, doublons, répartition par type. |
| **Explorateur** | Parcourir et ouvrir vos fichiers, avec accès rapide et dossiers récents. |
| **Organiser** | Un plan de rangement par type de fichier, ou par année puis par type. Vous voyez le résultat avant d'appliquer. |
| **Retrouver** | Cherchez comme vous parlez : « mes photos de vacances de l'été dernier ». |
| **Se range tout seul** | Le dossier Téléchargements se range automatiquement selon vos règles (désactivé par défaut). |
| **Échéances** | Notez les dates à ne pas rater, Tiro vous les rappelle à l'ouverture. |
| **Renommage en lot** | Des noms propres pour des dizaines de fichiers d'un coup, avec un aperçu avant de valider. |
| **Doublons** | Repère les fichiers identiques et garde toujours un exemplaire. |
| **Album photo** | Regroupe les rafales et repère les photos floues. |
| **Profils** | Au premier lancement, choisissez votre profil : HENO prépare les dossiers qui vous correspondent. |
| **Historique** | Chaque opération est notée et peut être annulée. |

<table>
  <tr>
    <td><img src="captures/v22_tableau.webp" alt="Tableau de bord"></td>
    <td><img src="captures/v22_organiser.webp" alt="Organisation"></td>
  </tr>
  <tr>
    <td align="center">Tableau de bord</td>
    <td align="center">Organisation</td>
  </tr>
  <tr>
    <td><img src="captures/v22_explorateur.webp" alt="Explorateur"></td>
    <td><img src="captures/retrouver.webp" alt="Retrouver"></td>
  </tr>
  <tr>
    <td align="center">Explorateur</td>
    <td align="center">Retrouver</td>
  </tr>
</table>

## Tiro, l'assistant

<p>
  <img src="tiro/tiro_content.svg" alt="Tiro content" width="90">
  <img src="tiro/tiro_reflechit.svg" alt="Tiro réfléchit" width="90">
  <img src="tiro/tiro_alerte.svg" alt="Tiro alerte" width="90">
  <img src="tiro/tiro_bravo.svg" alt="Tiro bravo" width="90">
</p>

Tiro répond à vos questions sur vos dossiers (« Que contient mon dossier ? », « Ai-je des doublons ? ») et vous guide d'une page à l'autre. Il fonctionne hors ligne.

## Installation

1. Téléchargez `HENO_ORGANIZER_Setup.exe` depuis la page [Releases](../../releases/latest).
2. Double-cliquez sur le fichier.
3. Windows peut afficher un écran bleu **« Windows a protégé votre ordinateur »**. C'est normal : le logiciel est récent et pas encore signé numériquement.
   Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
4. Suivez l'assistant (Suivant, puis Installer). HENO se lance à la fin et reste dans le menu Démarrer.

**Désinstaller** : Paramètres Windows › Applications › HENO ORGANIZER › Désinstaller. Vos fichiers restent où ils sont.

## Confidentialité et sécurité

- **100 % local** : aucun fichier n'est envoyé sur Internet.
- **Vous validez** : rien n'est déplacé, renommé ni supprimé sans confirmation.
- **Annulable** : un rangement se défait depuis l'Historique, et les fichiers retirés passent par la corbeille Windows.
- **Protégé** : les dossiers système, les programmes et les projets de code sont ignorés par défaut.

## Organisation du dépôt

Ce dépôt contient le site vitrine de HENO ORGANIZER (un site statique, sans compilation). L'installateur est publié à part, dans les Releases.

```
heno-organizer/
├── index.html              Page du site vitrine
├── README.md               Ce fichier
├── captures/               Captures d'écran de l'application (.webp)
├── videos/                 Vidéos de présentation et leurs vignettes
├── logo/                   Logo, symbole et icône HENO
└── tiro/                   Les 4 humeurs de Tiro (.svg)
```

## Mettre le site en ligne

Le site est hébergé sur **Cloudflare Pages**, relié à ce dépôt GitHub :

1. Dans Cloudflare : **Workers & Pages › Créer › Pages › Se connecter à Git**, puis choisissez le dépôt `heno-organizer`.
2. Réglages de build : préréglage **Aucun**, commande de build **vide**, répertoire de sortie **`/`**.
3. Chaque envoi sur la branche `main` met le site à jour automatiquement.

L'installateur se publie dans **Releases › Draft a new release** (version `v2.2.6`), sous le nom exact `HENO_ORGANIZER_Setup.exe`. Les boutons « Télécharger » du site pointent vers :

```
https://github.com/jeanhenoc005/heno-organizer/releases/latest/download/HENO_ORGANIZER_Setup.exe
```

Ce lien se change dans la constante `DL`, en bas de `index.html`.

## Contact

Une question, une idée ou un souci ? Écrivez à **akpajhenoc@gmail.com**.

---

<p align="center">© 2026 HENO ORGANIZER · Fait pour Windows</p>
