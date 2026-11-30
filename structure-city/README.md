# Structure City

Jeu interactif : 7 histoires pour comprendre les 7 patrons de structure (GoF).
Site statique (un seul fichier `index.html`), aucune installation nécessaire.

## Déployer sur Vercel

**Option A : ligne de commande**
```bash
npm i -g vercel
cd structure-city
vercel          # première fois : connexion + questions (valider les choix par défaut)
vercel --prod   # mise en ligne définitive
```

**Option B : via GitHub**
1. Crée un dépôt GitHub et envoie ce dossier dedans.
2. Sur vercel.com → Add New → Project → importe le dépôt.
3. Framework Preset : **Other**, pas de commande de build → Deploy.

## Tester en local
Double-clique sur `index.html`.
