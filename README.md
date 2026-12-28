# UM71 - 2.0

Application autonome (PWA) : fonctionne hors ligne, données stockées sur l'appareil.
C'est une version distincte d'UM71 : elle a son propre stockage et ne remplace pas UM71.

## Publier sur GitHub Pages
1. Créer un dépôt GitHub (ex. `UM71-2.0`), y déposer tous les fichiers de ce dossier (Add file > Upload files).
2. Settings > Pages > Source : *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Ouvrir `https://<utilisateur>.github.io/UM71-2.0/` sur le téléphone, puis *Ajouter à l'écran d'accueil*.

## Mettre à jour un dépôt existant
Déposer à nouveau les fichiers (Add file > Upload files) en acceptant de remplacer ceux qui existent.
Les fichiers qui changent d'une version à l'autre sont `index.html` et `sw.js` ; les autres peuvent rester tels quels.
Après la mise à jour, ouvrir l'application deux fois pour que le téléphone remplace l'ancienne version en mémoire.
