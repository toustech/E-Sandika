# Mettre E-Sandika en ligne avec GitHub

## Prérequis

1. **Compte GitHub** : [https://github.com/signup](https://github.com/signup)
2. **Git installé** sur Windows : [https://git-scm.com/download/win](https://git-scm.com/download/win)  
   Après installation, redémarrez Cursor ou PowerShell.

---

## Étape 1 — Créer le dépôt sur GitHub

1. Connectez-vous sur [https://github.com](https://github.com)
2. Cliquez sur **+** → **New repository**
3. Nom du dépôt : par exemple **`e-sandika`** (notez ce nom, il apparaît dans l’URL)
4. Laissez **Public**
5. **Ne cochez pas** « Add a README » (le projet existe déjà en local)
6. Cliquez **Create repository**

---

## Étape 2 — Envoyer le code depuis votre PC

Ouvrez PowerShell dans le dossier du projet :

```powershell
cd "C:\Users\bmd tech\.cursor\projects\empty-window\fresh-market"

git init
git add .
git commit -m "E-Sandika — site marché en ligne WhatsApp"
git branch -M main
git remote add origin https://github.com/VOTRE-PSEUDO/e-sandika.git
git push -u origin main
```

Remplacez **`VOTRE-PSEUDO`** par votre identifiant GitHub et **`e-sandika`** par le nom exact du dépôt.

GitHub vous demandera de vous connecter (navigateur ou token).

---

## Étape 3 — Activer GitHub Pages

1. Sur GitHub, ouvrez votre dépôt **`e-sandika`**
2. **Settings** → menu gauche **Pages**
3. **Build and deployment** → Source : **GitHub Actions**
4. Attendez 1 à 3 minutes : l’onglet **Actions** doit afficher un déploiement vert ✓

---

## Étape 4 — Votre site en ligne

L’URL sera :

```text
https://VOTRE-PSEUDO.github.io/e-sandika/
```

Exemple : `https://amadou.github.io/e-sandika/`

Le lien apparaît aussi dans **Settings → Pages** une fois le déploiement terminé.

---

## Mettre à jour le site plus tard

Après chaque modification dans Cursor :

```powershell
cd "C:\Users\bmd tech\.cursor\projects\empty-window\fresh-market"
git add .
git commit -m "Mise à jour produits / design"
git push
```

GitHub reconstruit et republie automatiquement le site (2–3 minutes).

---

## Dépannage

| Problème | Solution |
|----------|----------|
| `git` introuvable | Installer Git et rouvrir le terminal |
| Page blanche | Vérifier que le nom du dépôt dans l’URL correspond au repo GitHub |
| Images cassées | Refaire `git push` après un `npm run build` local qui fonctionne |
| Action en échec | Onglet **Actions** → cliquer sur le workflow rouge → lire l’erreur |

---

## Nom de domaine personnalisé (optionnel)

Dans **Settings → Pages → Custom domain**, vous pouvez ajouter par exemple `www.e-sandika.sn` (selon votre registrar).

---

## WhatsApp

Aucun changement côté hébergement : les commandes continuent d’aller vers **+221 77 493 81 50** configuré dans `src/config/site.ts`.
