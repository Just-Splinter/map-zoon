# Map-Zoon — Tableau de bord commercial (Rabat)

Application web pour **recenser les points de vente** à Rabat, **affecter les
territoires** (arrondissements, quartiers, rues) à vos **conseillers** et **suivre
leurs visites**.

🌐 **En ligne :** https://just-splinter.github.io/map-zoon/
📖 **Guide détaillé de toutes les fonctionnalités : [GUIDE.md](GUIDE.md)**

## Ouvrir

Double-cliquez sur **`index.html`** (navigateur). Aucune installation. Internet requis
uniquement pour le fond de carte.

## Les 6 vues (rail d'icônes à gauche)

| Vue | Rôle |
|---|---|
| 🏠 **Tableau de bord** | KPIs, graphiques, tableau « Qui fait quoi » (charge et avancement par conseiller). |
| 🗺️ **Carte** | Ajouter des points (clic / GPS), explorer zones → quartiers → rues. |
| 👥 **Affectation** | Répartir les quartiers entre conseillers (auto équilibré + manuel), affiner par rue, carte colorée par conseiller. |
| ✏️ **Zones** | Dessiner / modifier les contours des quartiers à la souris, exporter les coordonnées. |
| 📋 **Suivi** | Tableau filtrable/triable de tous les points : état de visite, conseiller, date. |
| ⚙️ **Données** | Import/Export CSV, export des tournées, sauvegarde/restauration JSON. |

## Suivi des visites

Chaque point a un **état** : `À visiter` → `Visité` → `Injoignable`.
Changez-le d'un clic (popup carte, ou menu dans le Suivi). L'avancement par conseiller
est calculé automatiquement.

## Affectation aux conseillers

- Nombre de conseillers **libre** (➕ ajouter / ✕ supprimer) ; couleur + nom modifiables.
- **Répartition automatique** équilibrée selon un critère au choix (points de vente,
  rues, ou quartiers), puis ajustable à la main.
- **Affinage par rue** : un quartier peut être partagé entre conseillers.

## ⚠️ Important

- **Données locales à cet appareil** (navigateur). Faites des **sauvegardes JSON**
  régulières (vue Données). Pas encore de partage temps réel entre collègues.
- **GPS mobile** : nécessite un hébergement **HTTPS** (ex. GitHub Pages) — le dossier
  s'appelle déjà `github/map-zoon`.

## Fichiers

- `index.html` — l'application.
- `arrondissements.js` / `quartiers.js` / `roads.js` — zones et rues (OpenStreetMap).
- `quartier_centers.json` — centres des quartiers (**modifiable** pour régénérer les zones).
- `modele-import.csv` — modèle d'import.

## Prochaines étapes possibles

- **Hébergement GitHub Pages** (URL d'équipe + GPS).
- **Partage temps réel** (base cloud Supabase).
