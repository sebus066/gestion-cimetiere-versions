<p align="center">
  <img src="docs/banniere.png" alt="Gestion Cimetière : le logiciel des communes pour gérer leur cimetière" width="100%">
</p>

<p align="center">
  <a href="https://github.com/sebus066/gestion-cimetiere-versions/releases/latest"><img src="https://img.shields.io/github/v/release/sebus066/gestion-cimetiere-versions?label=derni%C3%A8re%20version&color=6d28d9&style=for-the-badge" alt="Dernière version"></a>
  <img src="https://img.shields.io/badge/Mac%20%C2%B7%20Windows%20%C2%B7%20Linux-1e1b4b?style=for-the-badge" alt="Mac, Windows, Linux">
  <img src="https://img.shields.io/badge/sans%20abonnement-34d399?style=for-the-badge" alt="Sans abonnement">
</p>

<p align="center">
  <a href="https://github.com/sebus066/gestion-cimetiere-versions/releases/latest"><b>⬇️ Télécharger la dernière version</b></a>
  &nbsp;·&nbsp; <a href="#-installer">Installer</a>
  &nbsp;·&nbsp; <a href="#-ce-que-fait-le-logiciel">Fonctions</a>
  &nbsp;·&nbsp; <a href="#-du-terrain-à-lordinateur">Du terrain à l’ordinateur</a>
  &nbsp;·&nbsp; <a href="#-vos-données">Vos données</a>
</p>

---

**Gestion Cimetière** aide la mairie à tenir son cimetière à jour : le **plan** de chaque tombe, les **concessions** et leurs échéances, les **reprises** de sépultures, le **registre des défunts**, les **columbariums**, les **tarifs et recettes**. Il part d’un relevé fait sur place au téléphone avec [RTK Terrain](https://github.com/sebus066/rtk-terrain) : chaque tombe est mesurée à quelques centimètres près, sans plan papier à redessiner.

Tout fonctionne **sur l’ordinateur de la mairie**, sans compte, sans abonnement et sans connexion obligatoire. Les données ne partent nulle part.

<p align="center">
  <img src="docs/tableau-de-bord.png" alt="Tableau de bord : sépultures, places disponibles, concessions échues, reprises en cours, recettes" width="900">
  <br><sub>Le tableau de bord : places libres, concessions échues ou à échéance, prochaines étapes des reprises, recettes de l’année.</sub>
</p>

> Les captures montrent un cimetière de démonstration : le lieu et tous les noms sont inventés.

## ✨ Ce que fait le logiciel

### 🗺️ Le plan du cimetière
Les carrés, les rangs et chaque tombe à leur place réelle, colorés selon l’occupation (occupée, libre, réservée, à reprendre) ou selon l’échéance des concessions. Un clic sur une tombe ouvre sa fiche.
- **Places disponibles** calculées d’après la taille habituelle des tombes du cimetière.
- **Numérotation automatique** par carré, rang et numéro, en gardant l’ancien numéro du plan papier.
- **Anciens plans scannés** posés en calque sur le relevé pour retrouver les anciennes concessions.
- Fond photo aérienne ou plan IGN, cadastre.

<p align="center"><img src="docs/plan.png" alt="Plan du cimetière avec les tombes colorées selon l’occupation" width="900"></p>

### 🪦 La fiche de chaque sépulture
Numéro, type (pleine terre, caveau, cavurne…), état, dimensions mesurées, concession en cours, défunts inhumés et **photos de la tombe**, prises au téléphone sur place ou ajoutées depuis l’ordinateur.

<p align="center"><img src="docs/fiche-sepulture.png" alt="Fiche d’une sépulture avec sa concession, ses défunts et ses photos" width="900"></p>

### 📜 Les concessions, leurs actes et leurs échéances
Concessionnaire, durée (15, 30, 50 ans ou perpétuelle), date de début et de fin, ayants droit, renouvellements et paiements. Le logiciel signale ce qui arrive à échéance dans l’année et ce qui est échu, et sort la **fiche PDF** de chaque concession.
- **Facture du concessionnaire** en PDF, numérotée par année, avec l’en-tête de la mairie.
- **Acte de concession** prêt à signer, adapté à l’emplacement (pleine terre, caveau, cavurne, case de columbarium), à la catégorie (individuelle, collective, familiale) et à la durée (15, 30, 50 ans ou perpétuelle).

<p align="center"><img src="docs/concessions.png" alt="Liste des concessions avec leur état et leur échéance" width="900"></p>

### ⚖️ Les reprises de sépultures, étape par étape
Pour une concession échue ou une tombe en état d’abandon, le logiciel suit la procédure étape par étape (avis aux familles, procès-verbaux, délais, délibération, arrêté), avec les dates à respecter et un **dossier PDF**. Une reprise engagée par erreur peut être annulée.

<p align="center"><img src="docs/reprise.png" alt="Procédure de reprise pour état d’abandon, avec ses étapes et ses dates" width="900"></p>

> Les étapes et délais sont des repères tirés du Code général des collectivités territoriales. Faites vérifier chaque procédure par votre service juridique ou la préfecture avant d’agir.

### 📖 Le registre des défunts
Nom, prénom, nom de naissance, dates de naissance, de décès et d’inhumation, mode (cercueil, urne, dispersion), lieu (sépulture, case de columbarium, jardin du souvenir, ossuaire), exhumations gardées en historique. Recherche instantanée et export CSV.

<p align="center"><img src="docs/registre.png" alt="Registre des défunts avec recherche" width="900"></p>

### 🏛️ Columbariums, jardin du souvenir, ossuaire
Chaque columbarium avec ses faces, rangées et cases (A1, A2…). Les cases libres, concédées ou occupées sont en couleur, chacune avec ses urnes, sa concession et ses défunts.

<p align="center"><img src="docs/columbariums.png" alt="Columbarium avec ses cases" width="900"></p>

### 💶 Tarifs et recettes
La grille des tarifs de la commune, chaque paiement relié à sa concession, les totaux de l’année et l’export pour la comptabilité.

### 📁 Documents et anciens plans
Délibérations, arrêtés, anciens registres et plans scannés (PDF, images), rangés avec le cimetière.

## 📱 Du terrain à l’ordinateur

```
 Sur place, avec le téléphone            À la mairie, sur l’ordinateur
┌──────────────────────────────┐        ┌───────────────────────────────┐
│ RTK Terrain + récepteur GNSS │        │ Gestion Cimetière             │
│ • angles de chaque tombe     │ ─────► │ • « Importer un relevé du     │
│ • carrés, allées             │ fichier│   téléphone »                 │
│ • photo de chaque tombe      │ .json  │ • plan, fiches, photos prêts  │
└──────────────────────────────┘        └───────────────────────────────┘
```

1. **Sur place**, l’application Android [RTK Terrain](https://github.com/sebus066/rtk-terrain), avec un petit récepteur GNSS de précision, relève les angles de chaque tombe, les limites des carrés et les allées. Une tombe touchée sur la carte du téléphone ouvre sa fiche : **« Prendre une photo »**.
2. **Outils › Envoyer le projet à l’ordinateur** : le relevé et les photos partent dans un seul fichier, par courriel, Drive, Quick Share ou câble USB.
3. **Dans Gestion Cimetière**, « Importer un relevé du téléphone » : le plan, les tombes et les photos sont en place. Vous pouvez renvoyer le relevé après de nouvelles mesures : seuls les nouveaux points et les nouvelles photos s’ajoutent, rien de ce qui est saisi à la mairie n’est écrasé.

## 💻 Installer

Téléchargez le fichier qui correspond à votre ordinateur dans **[la dernière version](https://github.com/sebus066/gestion-cimetiere-versions/releases/latest)** :

| Ordinateur | Fichier |
|---|---|
| Mac avec puce Apple (M1, M2, M3, M4…) | `Gestion-Cimetiere-…-Mac-Apple-Silicon.dmg` |
| Mac avec processeur Intel | `Gestion-Cimetiere-…-Mac-Intel.dmg` |
| Windows 10 ou 11 | `Gestion-Cimetiere-…-windows-x64.zip` |
| Linux (PC) | `Gestion-Cimetiere-…-linux-x64.tar.gz` |
| Raspberry Pi 4 ou 5 (64 bits) | `Gestion-Cimetiere-…-linux-arm64.tar.gz` |
| Raspberry Pi (32 bits) | `Gestion-Cimetiere-…-linux-armv7l.tar.gz` |

<details>
<summary><b>Mac</b></summary>

1. Ouvrez le fichier `.dmg` et glissez **Gestion Cimetière** dans **Applications**.
2. Au premier lancement, macOS indique que l’application ne vient pas de l’App Store : ouvrez **Réglages Système › Confidentialité et sécurité** et cliquez sur **Ouvrir quand même**. Ce n’est demandé qu’une fois.
</details>

<details>
<summary><b>Windows</b></summary>

1. Faites un clic droit sur le fichier `.zip` › **Extraire tout**.
2. Dans le dossier obtenu, lancez **Gestion Cimetière.exe**. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur **Informations complémentaires › Exécuter quand même**.
</details>

<details>
<summary><b>Linux et Raspberry Pi</b></summary>

```bash
tar -xzf Gestion-Cimetiere-*-linux-*.tar.gz
cd Gestion*-linux-*/
./Gestion*
```
</details>

Le fichier `SHA256SUMS.txt` de chaque version permet de vérifier que le téléchargement est intact.

## 🔄 Mises à jour

Le logiciel regarde au lancement, puis une fois par jour, s’il existe une version plus récente. Si oui, un encadré propose de **télécharger le fichier qui correspond à votre ordinateur**, avec les étapes pour remplacer l’application. Vos données sont gardées.

Seul le numéro de version est demandé à GitHub : aucune donnée du cimetière n’est envoyée. La recherche automatique se coupe dans **Cimetières et sauvegarde › Mises à jour**.

## 🔒 Vos données

- **Tout reste sur l’ordinateur de la mairie.** Pas de compte, pas de serveur, pas de publicité, pas de suivi.
- **Sauvegarde automatique** chaque jour et avant chaque import, restauration ou suppression, dans **Documents › Gestion Cimetière › Sauvegardes** (les 60 dernières sont gardées). Pensez à copier ce dossier sur une clé USB ou un disque de temps en temps.
- **Export complet** de toutes les données en un fichier, et restauration en un clic, par exemple pour passer à un nouvel ordinateur.
- Les noms et adresses des concessionnaires et des défunts sont des données personnelles : gardez les sauvegardes en lieu sûr.

## ❓ Questions fréquentes

<details>
<summary><b>Faut-il un récepteur GNSS pour utiliser le logiciel ?</b></summary>

Pour lever le plan, oui : un récepteur RTK branché au téléphone donne la position de chaque tombe à quelques centimètres. Le réseau de correction Centipède, gratuit, suffit dans la plupart des communes. Une fois le plan importé, tout le reste se fait à l’ordinateur.
</details>

<details>
<summary><b>Peut-on reprendre un ancien plan papier ou un ancien registre ?</b></summary>

Oui. Les plans scannés se posent en calque sur le relevé pour retrouver les emplacements, et chaque sépulture garde son ancien numéro à côté de la nouvelle numérotation. Les anciens registres scannés se rangent dans « Documents et anciens plans ».
</details>

<details>
<summary><b>Plusieurs cimetières dans la même commune ?</b></summary>

Oui : chaque relevé importé devient un cimetière, et on passe de l’un à l’autre en haut de la fenêtre.
</details>

<details>
<summary><b>Et si l’ordinateur tombe en panne ?</b></summary>

Récupérez le dossier **Documents › Gestion Cimetière › Sauvegardes** (ou votre copie sur clé USB), installez le logiciel sur le nouvel ordinateur, puis **Cimetières et sauvegarde › Restaurer une sauvegarde**.
</details>

---

<p align="center"><sub>Gestion Cimetière · pour les communes · fonctionne avec <a href="https://github.com/sebus066/rtk-terrain">RTK Terrain</a></sub></p>
