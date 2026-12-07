# ⚡ Zoum Turbo

Jeu de course 100 % hors ligne pour tablette Amazon Fire (et tout Android).
Vue de dos sur une longue piste : Zoum le guépard court tout seul, chaque pas lui donne de la vitesse.
On change de couloir en touchant à gauche ou à droite, on ramasse des diamants, on passe sur les
plateformes de victoires, et la porte au bout de la piste demande une « vitesse requise ».
Boutons ⚡+vitesse, x2 Vitesse, 7 évolutions, traînées, Renaissance, 10 étapes, 2 joueurs, pilote automatique.

- `www/index.html` : tout le jeu (un seul fichier, aucune connexion requise)
- `android/` : projet Android (Capacitor 7) — paysage, plein écran, écran toujours allumé
- `.github/workflows/apk.yml` : GitHub fabrique l'APK automatiquement à chaque envoi sur `main`

## Obtenir l'APK
1. Envoyer ce dossier dans un dépôt GitHub (branche `main`).
2. Onglet **Actions** → attendre « Fabriquer l'APK » (environ 5 min).
3. Onglet **Releases** → télécharger `Zoum-Turbo.apk`.

## Installer sur la Fire 8
1. Paramètres → Sécurité et confidentialité → **Applications de sources inconnues** → autoriser **Silk**.
2. Ouvrir la page Releases dans Silk, toucher `Zoum-Turbo.apk`, puis **Installer**.
3. Lancer « Zoum Turbo » — aucune connexion nécessaire ensuite.

## Tester sur un ordinateur
Ouvrir `www/index.html` dans Chrome. Flèches gauche/droite = changer de couloir.
