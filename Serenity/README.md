# Serenity

Lecteur de musique personnel (PWA), pensé pour Chrome sur Android. Design sombre sauge / forêt / crème.

## Fonctions
Import de fichiers audio · bibliothèque · lecture, pause, précédent, suivant, progression · favoris · playlists · recherche · minuteur de sommeil (15/30/45/60 min) · recherche YouTube (ouvre les résultats dans YouTube).

## Publier sur GitHub Pages
1. Sur https://github.com/ethan415544564/Serenity, supprime l'ancien `index.html` s'il existe et `Serenity.zip` (facultatif).
2. Dézippe `Serenity.zip` sur ton téléphone ou ton ordinateur.
3. « Add file » > « Upload files » : envoie `index.html`, `manifest.json`, `service-worker.js` et le dossier `icons/` (les fichiers doivent être à la racine du dépôt, pas dans un sous-dossier). Puis « Commit changes ».
4. Onglet Actions : attends la coche verte, puis ouvre https://ethan415544564.github.io/Serenity/ (si l'ancienne page s'affiche, actualise sans cache).

## Installer sur le Xiaomi
Chrome > ouvre l'adresse > menu ⋮ > « Installer l'application » (ou « Ajouter à l'écran d'accueil »). Elle s'ouvre ensuite plein écran, comme une appli.

## Obtenir un fichier APK
Va sur https://www.pwabuilder.com, entre l'adresse du site, choisis « Package for stores » > Android, puis télécharge l'APK. Pour l'installer en dehors du Play Store, autorise « Sources inconnues » pour ton navigateur ou gestionnaire de fichiers. Remarque : l'installation depuis Chrome (ci-dessus) est plus simple et donne le même résultat.

## Limites
- Les morceaux restent **uniquement dans le stockage de ton navigateur** sur cet appareil : aucune synchronisation, aucune sauvegarde cloud. Vider les données du site ou désinstaller l'appli les efface.
- Hors connexion : tout fonctionne, sauf la recherche YouTube.
- Aucun téléchargement depuis YouTube (contraire à ses conditions d'utilisation) : importe tes propres fichiers.
- Lecture écran éteint : possible avec les commandes de notification, mais dépend d'Android/Xiaomi (économiseur de batterie à désactiver pour Chrome si la musique s'arrête).
