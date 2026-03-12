# Suivi BDC — pack prêt pour GitHub / Vercel

Ce dossier contient une application React/Vite déjà prête à publier.

## Ce qu'elle fait

- création et modification des bons de commande
- import PDF avec lecture heuristique
- import XLS / XLSX / CSV
- comparatif prévu / réalisé
- lignes sans BC + simulation d'affectation
- table de correspondance
- sauvegarde JSON
- export Excel complet
- stockage local dans le navigateur

## Important

Cette version fonctionne **sans base de données**.
Les données sont enregistrées dans le navigateur de l'utilisateur.
Pour partager les données entre plusieurs PC, il faudra ensuite ajouter une base de données.

## Déploiement sans installer Node sur ton PC

### 1. Créer un dépôt GitHub

- va sur GitHub
- crée un nouveau dépôt, par exemple `suivi-bdc-app`
- laisse-le public ou privé

### 2. Envoyer les fichiers sur GitHub

- dézippe ce pack sur ton ordinateur
- dans GitHub, ouvre ton dépôt
- clique sur **Add file** puis **Upload files**
- glisse **tout le contenu du dossier** dans la page
- valide avec **Commit changes**

### 3. Déployer sur Vercel

- connecte-toi sur Vercel
- clique sur **Add New...** puis **Project**
- choisis ton dépôt GitHub `suivi-bdc-app`
- Vercel détectera automatiquement **Vite**
- clique sur **Deploy**

### 4. Application en ligne

Une URL du type `https://...vercel.app` sera créée.
Tu pourras ouvrir l'application depuis n'importe quel PC.

## Développement local plus tard

Si un jour tu installes Node.js, tu pourras aussi lancer l'app en local avec :

```bash
npm install
npm run dev
```

## Étapes suivantes possibles

- ajouter OpenAI pour lire les PDF plus proprement
- ajouter une base de données pour partager les données entre plusieurs PC
- ajouter authentification / gestion utilisateurs
