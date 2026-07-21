# Delrobi — Muscu & Renforcement 💪

Application de musculation et cardio sur machines Basic-Fit, pensée pour débuter facilement.
Un seul fichier (`index.html`), données sauvegardées sur l'appareil, en français, thème clair/sombre.

## Fonctionnalités
- 5 programmes : Prise de masse, Perte de poids, Cardio, Spécial femmes (fessiers), Spécial hommes
- Exercices sur machines avec **icônes** et **consignes « comment faire »**
- Séance muscu (poids/reps) et cardio (minutes), bandeau de repos, barre de progression
- **Planning de la semaine** : choisis tes jours à la salle → séances + repos automatiques
- **Compléments** (whey/créatine) : rappels de prise autour de ton heure d'entraînement
- Test de force, statistiques (volume, cardio, donut par groupe)

## 📱 Installer sur iPhone (gratuit, sans App Store)
1. Ouvre **https://raleh44-del.github.io/delrobi/** dans **Safari**
2. Bouton **Partager** → **« Sur l'écran d'accueil »**
3. L'icône Delrobi apparaît : app plein écran, hors-ligne, données sur le téléphone

## 🤖 Installer sur Android
- APK direct : **https://github.com/raleh44-del/delrobi/releases/download/apk-latest/Delrobi-debug.apk**
- (ou ouvre le lien iPhone ci-dessus dans Chrome → « Ajouter à l'écran d'accueil »)

## Développement
- L'app est `index.html` (HTML/CSS/JS, sans dépendance).
- `android/` : enveloppe WebView, APK construit par GitHub Actions (`.github/workflows/build-apk.yml`).
- Hébergement iPhone/web : GitHub Pages (Deploy from a branch → `main` → `/root`).
