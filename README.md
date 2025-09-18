# Fouques’t Suite — v9.3 (PWA + Google Sheets)

## Déploiement (GitHub Pages)
1. Crée un repo et pousse tout le dossier.
2. Settings → Pages → Source : GitHub Actions (workflow inclus).
3. La PWA sera publiée automatiquement.

## Backend (Google Apps Script)
- Crée un projet Apps Script → colle `apps-script/Code.gs`.
- Exécute `installAll()` (autorise).
- Déploie en **Application Web** → récupère l’URL `/exec`.
- (Option) Active `REQUIRE_API_KEY=true` + choisis une clé.

## PWA
- Ouvre l’URL GitHub Pages, clique **⚙️ Config**.
- Colle l’URL `/exec` + la clé si activée.

## Google Sheets pilote (onglets clés)
Zones, Templates_Journalier, Mouvements, Stock_Suivi,
Inventaires, Inventaires_Zones,
Recettes_Index (+ prixVente, tva), Recettes_Ingredients_Cache,
Recettes_Sources, Utilisateurs, etc.

Bon service 👨‍🍳
