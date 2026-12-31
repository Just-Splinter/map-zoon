# Map-Zoon — Guide complet des fonctionnalités

Application web de **prospection terrain** pour Rabat : recenser les points de vente,
découper la ville en zones (arrondissements → quartiers → rues), **affecter les
territoires aux conseillers** et **suivre leurs visites**.

- 🌐 **En ligne** : https://just-splinter.github.io/map-zoon/
- 💻 **En local** : double-clic sur `index.html`
- Aucune installation. Internet requis uniquement pour le fond de carte.

---

## Table des matières

1. [Prise en main rapide](#1-prise-en-main-rapide)
2. [L'interface](#2-linterface)
3. [Les concepts clés](#3-les-concepts-clés)
4. [🏠 Tableau de bord](#4--tableau-de-bord)
5. [🗺️ Carte](#5-️-carte)
6. [👥 Affectation](#6--affectation)
7. [✏️ Zones (éditeur de contours)](#7-️-zones-éditeur-de-contours)
8. [📋 Suivi des visites](#8--suivi-des-visites)
9. [⚙️ Données (import / export / sauvegarde)](#9-️-données-import--export--sauvegarde)
10. [GPS mobile (terrain)](#10-gps-mobile-terrain)
11. [Stockage & sauvegarde des données](#11-stockage--sauvegarde-des-données)
12. [Déploiement & mises à jour](#12-déploiement--mises-à-jour)
13. [Annexe technique](#13-annexe-technique)
14. [Limites connues & prochaines étapes](#14-limites-connues--prochaines-étapes)
15. [Dépannage (FAQ)](#15-dépannage-faq)

---

## 1. Prise en main rapide

1. Ouvre l'app (en ligne ou en local).
2. Va sur **🗺️ Carte**, clique **➕ Ajouter un point**, puis clique sur la carte à
   l'emplacement d'un commerce → remplis le formulaire → **Enregistrer**.
3. Va sur **👥 Affectation**, crée tes conseillers puis clique **Répartir
   automatiquement** pour distribuer les quartiers.
4. Sur le terrain, ouvre l'app **sur ton téléphone**, utilise **📍 Ma position** pour
   te géolocaliser et ajouter un point à l'endroit exact.
5. Marque chaque visite d'un clic (**✅ Visité**) et suis l'avancement dans **🏠
   Tableau de bord** et **📋 Suivi**.
6. Fais régulièrement une **sauvegarde JSON** (vue ⚙️ Données).

---

## 2. L'interface

L'écran se compose de trois éléments :

- **Le rail d'icônes** (à gauche, fond sombre) : la navigation principale, 6 vues.
- **Le panneau latéral** (à côté du rail, sur les vues Carte / Affectation / Zones) :
  les filtres, listes et actions propres à la vue.
- **La zone centrale** : la carte (vues Carte / Affectation / Zones) ou la page
  (Tableau de bord / Suivi / Données).

### Le rail de navigation

| Icône | Vue | Rôle |
|---|---|---|
| 🏠 | **Bord** | Indicateurs, graphiques, « qui fait quoi ». |
| 🗺️ | **Carte** | Collecte des points, exploration des zones et rues. |
| 👥 | **Affect.** | Répartition des territoires entre conseillers. |
| ✏️ | **Zones** | Dessiner / modifier les contours des quartiers. |
| 📋 | **Suivi** | Tableau de tous les points, filtrable et triable. |
| ⚙️ | **Données** | Import, export, sauvegarde. |

Sur mobile, le rail se transforme en barre en bas de l'écran et le panneau latéral
s'ouvre via le bouton **☰ Panneau**.

---

## 3. Les concepts clés

### Le point de vente
Un commerce recensé. Chaque point possède :

| Champ | Description |
|---|---|
| **Nom** | Enseigne / nom du commerce. |
| **Type** | Épicerie, Supérette, Supermarché, Droguerie, Marché, Café/Restaurant (CHR), Pharmacie, Autre. |
| **Arrondissement** | Agdal-Ryad, Hassan, Yacoub El Mansour, Souissi, El Youssoufia, ou Non défini. |
| **Quartier** | Quartier de rattachement (liste selon l'arrondissement). |
| **Téléphone** | Contact. |
| **Statut commercial** | Prospect, Client actif, Client inactif. |
| **État de visite** | À visiter, Visité, Injoignable. |
| **Date de visite** | Renseignée automatiquement au passage « Visité ». |
| **Adresse / Notes** | Texte libre. |
| **Position** | Latitude / longitude (clic carte ou GPS). |

### Les zones (3 niveaux)
1. **Arrondissement** — contours officiels (5 arrondissements de Rabat).
2. **Quartier** — zone colorée à l'intérieur d'un arrondissement. Par défaut générée
   automatiquement (Voronoï), **modifiable** dans la vue ✏️ Zones.
3. **Rue** — le réseau de voirie d'un quartier, affichable et affectable individuellement.

### Le conseiller
Un commercial à qui on **affecte des territoires** (quartiers et/ou rues) pour ses
tournées. Nombre libre, nom et couleur personnalisables.

---

## 4. 🏠 Tableau de bord

Vue d'ensemble, en lecture seule, calculée en temps réel à partir de tes données.

- **Indicateurs (KPI)** : nombre total de points, points visités, taux de visite,
  nombre de conseillers, de quartiers, de quartiers affectés.
- **Graphiques** : répartition des points par état, par type de commerce et/ou par
  arrondissement.
- **Tableau « Qui fait quoi »** : pour chaque conseiller, sa charge (quartiers / points
  attribués) et son **avancement** (part de points visités). Permet de repérer en un
  coup d'œil les déséquilibres et les retards.

> C'est la vue à ouvrir en réunion ou pour un point d'étape rapide.

---

## 5. 🗺️ Carte

Le cœur de la collecte et de l'exploration.

### Ajouter un point de vente
- **Par clic** : bouton **➕ Ajouter un point** → clique sur la carte à l'emplacement
  du commerce → le formulaire s'ouvre, pré-rempli avec la position. Complète et
  **Enregistre**.
- **Par GPS** (terrain) : bouton **📍 Ma position** → la carte se centre sur ta position
  réelle ; ajoute ensuite le point à cet endroit. *(nécessite HTTPS, voir §10).*

### Modifier / supprimer un point
Clique sur un marqueur → une infobulle s'ouvre avec les infos, un bouton **✅ Visité**
et un bouton **✏️ Modifier** (qui permet aussi de supprimer).

### Le fond de carte
En haut à droite, un sélecteur permet de basculer entre :
- **🗺️ Plan des rues** (Esri)
- **🛰️ Satellite** (Esri, avec noms de lieux)

### Explorer les zones
- Les **arrondissements** sont tracés en contour épais ; les **quartiers** sont des
  zones colorées (chaque quartier a sa couleur).
- Depuis le panneau latéral, **clique sur un arrondissement** : la carte zoome dessus,
  n'affiche que ses points et déplie la liste de ses **quartiers**.
- **Clique sur un quartier** : la carte zoome sur ce quartier et affiche ses **rues**.

### Afficher les rues d'un quartier
Une fois dans un quartier, les rues s'affichent avec un code couleur (voir légende en
bas à droite de la carte) :

| Couleur | Signification |
|---|---|
| 🔵 Trait bleu plein | **Rue nommée** (prend la couleur du conseiller si elle lui est affectée). |
| 🟠 Trait orange pointillé | **Segment sans nom** (ruelle / tronçon non nommé dans OpenStreetMap). |

Les rues sont **limitées au contour du quartier** : elles ne débordent pas sur les
quartiers voisins.

### Filtres (panneau latéral)
- **Recherche** par nom, quartier, adresse ou téléphone.
- **Filtre par arrondissement** et **par type** de commerce.
La carte et les listes se mettent à jour instantanément.

---

## 6. 👥 Affectation

Répartir les territoires entre les conseillers pour organiser les tournées.

### Gérer les conseillers
- **Nombre libre** : bouton ➕ pour ajouter, ✕ pour supprimer.
- **Nom et couleur modifiables** pour chacun (la couleur sert à colorer son territoire
  sur la carte).

### Répartition automatique (équilibrée)
Bouton **Répartir automatiquement** : distribue les quartiers entre les conseillers de
façon équilibrée, selon un **critère au choix** :
- par **nombre de points de vente**,
- par **nombre de rues**,
- par **nombre de quartiers**.

Objectif : des charges de travail comparables d'un conseiller à l'autre.

### Ajustement manuel
Après la répartition auto (ou à la place), tu peux **réaffecter chaque quartier à la
main** via un menu déroulant. Les deux approches se combinent.

### Affinage par rue
Un quartier peut être **partagé entre plusieurs conseillers** : on descend au niveau de
la rue et on affecte chaque rue à un conseiller. Utile pour les grands quartiers.

### Visualisation
- La carte **recolore** les quartiers et les rues selon la couleur du conseiller
  affecté.
- **Clique sur un conseiller** dans la liste pour n'afficher que son territoire et ses
  points (la carte zoome sur sa zone).

### Export des tournées
Depuis ⚙️ Données → **Exporter les tournées (CSV)** : un fichier listant, par
conseiller, ses quartiers et rues affectés, avec le nombre de points et de visites.

---

## 7. ✏️ Zones (éditeur de contours)

Permet de **tracer toi-même les vrais contours des quartiers** à la souris, à la place
des zones automatiques (Voronoï), et de **récupérer les coordonnées**.

### La barre d'outils (en haut à gauche de la carte)
- **Dessiner** un polygone : clique point par point, **double-clic** pour fermer. L'app
  demande le nom de la zone ; **l'arrondissement est détecté automatiquement** d'après
  la position du tracé.
- **Modifier** : déplacer les sommets d'une zone existante.
- **Déplacer** : bouger une zone entière.
- **Supprimer** : retirer une zone.

> Les zones existantes sont **chargées comme point de départ** : tu peux simplement les
> ajuster au lieu de tout redessiner.

### Les actions (panneau latéral)
- **✏️ Dessiner une zone** : lance le mode tracé.
- **💾 Enregistrer les zones** : sauvegarde tes tracés. Ils **remplacent alors les zones
  automatiques partout dans l'app** (carte, affectation, listes).
- **⬇️ quartiers.js** / **⬇️ GeoJSON** : télécharge les contours (récupération des
  coordonnées). Le fichier `quartiers.js` peut être intégré au projet pour rendre tes
  contours **officiels et partagés** avec toute l'équipe.
- **♻️ Revenir aux zones automatiques** : efface tes tracés et restaure les zones
  Voronoï.
- **Liste des zones** : renommer ✏️, supprimer 🗑️ ou zoomer sur chaque zone.

### Bon à savoir
- Tes tracés sont d'abord **enregistrés dans ton navigateur**. Pour qu'ils deviennent
  permanents pour tout le monde, exporte `quartiers.js` et intègre-le au dépôt.
- Les **rues** restent découpées sur les anciennes cellules automatiques. Si tu
  redessines fortement les contours et veux que les rues suivent exactement tes
  nouveaux tracés, il faut régénérer `roads.js` (voir annexe technique).

---

## 8. 📋 Suivi des visites

Un **tableau complet de tous les points**, pensé pour le pilotage au quotidien.

- **Colonnes** : nom, type, arrondissement, quartier, conseiller, état, date de visite,
  téléphone…
- **Filtres** : par recherche texte, par conseiller, par état, par arrondissement.
- **Tri** : clique sur un en-tête de colonne pour trier (clic de nouveau pour inverser).
- **Changement d'état en 1 clic** : marque un point `Visité` / `Injoignable` / `À
  visiter` directement depuis le tableau. La **date de visite** se met à jour
  automatiquement.

### Les états de visite
`À visiter` → `Visité` → `Injoignable`. Le passage en « Visité » (ou « Injoignable »)
enregistre la date du jour ; le retour à « À visiter » l'efface. L'avancement par
conseiller en découle automatiquement (Tableau de bord).

---

## 9. ⚙️ Données (import / export / sauvegarde)

Tout est stocké **sur l'appareil** ; cette vue gère les échanges de données.

### Export
- **⬇️ Exporter les points (Excel / CSV)** : tous les points, ouvrable dans Excel.
- **⬇️ Exporter les tournées (CSV)** : affectations par conseiller (quartiers + rues).
- **💾 Sauvegarde complète (JSON)** : points + conseillers + affectations, dans un seul
  fichier de restauration.

### Import
- **⬆️ Importer des points (CSV)** : importe une liste de commerces. Le fichier doit
  contenir au minimum les colonnes **latitude** et **longitude** (voir
  `modele-import.csv`). Colonnes reconnues : `nom`, `type`, `arrondissement`,
  `quartier`, `telephone`, `statut`, `etat`, `adresse`, `notes`, `latitude`,
  `longitude`.
- **♻️ Restaurer une sauvegarde (JSON)** : recharge une sauvegarde complète.

### Résumé
Un encart rappelle les totaux : points, visités, conseillers, quartiers, quartiers
affectés.

---

## 10. GPS mobile (terrain)

Le bouton **📍 Ma position** utilise la géolocalisation du téléphone. Elle **ne
fonctionne qu'en HTTPS** — c'est pourquoi l'app est hébergée sur GitHub Pages.

**Sur le terrain :**
1. Ouvre **https://just-splinter.github.io/map-zoon/** sur ton téléphone.
2. **Autorise la localisation** quand le navigateur le demande.
3. **📍 Ma position** te place sur la carte ; ajoute le point à l'endroit exact du
   commerce.

> En `file://` (double-clic local) ou en HTTP simple, le GPS est bloqué par le
> navigateur : utilise l'URL en ligne pour le terrain.

---

## 11. Stockage & sauvegarde des données

- Les données (points, conseillers, affectations, zones dessinées) sont enregistrées
  dans le **stockage local du navigateur** (localStorage).
- **Conséquence importante** : chaque appareil/navigateur a **ses propres données**.
  Elles ne sont pas partagées automatiquement entre collègues.
- **Transférer d'un appareil à l'autre** : `Sauvegarde complète (JSON)` sur le premier,
  `Restaurer une sauvegarde` sur le second.
- **Recommandation** : fais une **sauvegarde JSON régulière** (hebdomadaire au minimum),
  surtout avant de vider le cache du navigateur ou de changer d'appareil.

Clés de stockage (pour information) : `mapZoonPoints_v1`, `mapZoonConseillers_v1`,
`mapZoonAssign_v1`, `mapZoonZones_v1`.

---

## 12. Déploiement & mises à jour

L'app est publiée via **GitHub Pages** depuis le dépôt
`https://github.com/Just-Splinter/map-zoon` (branche `main`, dossier racine).

- **Site en ligne** : https://just-splinter.github.io/map-zoon/
- **Mettre à jour** : pousser les modifications sur `main`
  (`git add -A && git commit -m "…" && git push`). Le site se reconstruit tout seul en
  1 à 3 minutes.

---

## 13. Annexe technique

### Pile technique
- **Application autonome** en un seul fichier `index.html` (HTML + CSS + JavaScript),
  sans étape de build.
- **Carte** : [Leaflet](https://leafletjs.com) + tuiles **Esri ArcGIS** (plan + satellite).
- **Éditeur de zones** : plugin [Leaflet-Geoman](https://geoman.io) (version gratuite).
- **Données géographiques** : issues d'OpenStreetMap, pré-générées et embarquées en
  fichiers `.js` (car le chargement `fetch` de fichiers locaux est bloqué en `file://`).

### Fichiers du projet
| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète. |
| `arrondissements.js` | Contours des 5 arrondissements (`window.ARR_GEO`). |
| `quartiers.js` | Zones des quartiers (`window.QRT_GEO`). |
| `roads.js` | Réseau de rues par quartier (`window.RDS`). |
| `quartier_centers.json` | Centres des quartiers — **source modifiable** pour régénérer les zones Voronoï. |
| `arrondissements.geojson` / `quartiers.geojson` | Versions GeoJSON source. |
| `modele-import.csv` | Modèle d'import de points. |
| `README.md` / `GUIDE.md` | Documentation. |

### Modèle de données des rues
`window.RDS = { "arrondissement|quartier": { streets: { "Nom de rue": [ligne, …] }, unnamed: [ligne, …] } }`
où une ligne est une liste de points `[latitude, longitude]`.

### Régénérer les zones / les rues
- **Zones** : éditer `quartier_centers.json` puis relancer le script de génération
  (Voronoï découpé à l'arrondissement) → produit `quartiers.js`. Ou utiliser l'éditeur
  **✏️ Zones** et exporter `quartiers.js`.
- **Rues** : récupérer la voirie via Overpass (OpenStreetMap), affecter chaque rue à la
  cellule/zone de son quartier (par intersection), découper au contour de la zone, puis
  écrire `roads.js`. À refaire si les contours de quartiers changent beaucoup.

---

## 14. Limites connues & prochaines étapes

**Limites actuelles**
- Données **locales** à chaque navigateur, **pas de partage temps réel** entre collègues.
- Les rues sans nom dans OpenStreetMap apparaissent en orange (tracé présent, nom
  absent).
- Après un gros remodelage des contours dans ✏️ Zones, les rues ne se re-découpent pas
  automatiquement sur les nouveaux contours.

**Prochaines étapes possibles**
- **Partage temps réel** via une base cloud (Supabase) : tous les conseillers voient et
  mettent à jour les mêmes points en direct.
- **Comptes conseillers** (chacun voit sa tournée).
- **Re-découpe automatique des rues** sur les zones personnalisées.

---

## 15. Dépannage (FAQ)

**La carte ne s'affiche pas / tuiles grises.**
Vérifie ta connexion Internet (le fond de carte vient d'Esri). Recharge la page.

**Le bouton GPS ne fait rien.**
Tu es probablement en `file://` ou en HTTP. Ouvre l'app via l'URL **https** (GitHub
Pages) et autorise la localisation.

**J'ai mis à jour l'app mais je vois l'ancienne version.**
Vide le cache : **Ctrl + Maj + R** (ou recharge en navigation privée).

**J'ai perdu mes points.**
Ils étaient dans le navigateur (localStorage). Restaure ta dernière **sauvegarde JSON**
(⚙️ Données). Pense à sauvegarder régulièrement.

**L'éditeur de zones affiche « plugin non chargé ».**
Le plugin Geoman se télécharge depuis Internet : vérifie ta connexion et recharge.

**Un quartier n'a presque pas de rues.**
Certaines zones sont petites ou peu couvertes par OpenStreetMap. Tu peux élargir le
contour dans ✏️ Zones, ou demander une régénération des rues.
