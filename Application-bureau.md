# Application bureau Tauri v2

L’application cible macOS, Windows et Linux et réutilise le lecteur et les fonctions du serveur.

## Sur cet ordinateur

« Démarrer et ouvrir » lance le serveur embarqué sans Docker. Python, FFmpeg et le moteur Go sont inclus dans le paquet préparé pour chaque système. Les données sont rangées dans le dossier de données de l’application ; elles restent séparées des volumes Docker.

Les ports HTTP et RTSP du serveur embarqué sont choisis sur localhost. Un serveur Docker existant peut donc rester en fonctionnement. La fermeture de la fenêtre du lecteur ne coupe pas le serveur ; le menu de l’application permet de la rouvrir. « Arrêter le serveur local » ou quitter l’application arrête uniquement ses propres processus.

## Serveur existant

Saisir l’adresse racine d’un serveur Tuya Local : installation Docker locale ou serveur sur une autre machine. L’application vérifie l’API avant d’ouvrir le lecteur.

L’interface distante n’a pas accès aux commandes natives Tauri. HTTP est accepté pour les adresses IP privées et localhost ; une adresse publique exige HTTPS. Le serveur actuel n’a pas d’authentification applicative : réserver l’accès au réseau de confiance ou à un accès protégé. Les candidats vidéo publics restent rejetés.

## Construire depuis les sources

Installer les [prérequis Tauri v2](https://v2.tauri.app/start/prerequisites/), Python, Go et Node.js. Utiliser un environnement Python isolé :

```sh
python -m venv .venv
# Activer cet environnement selon le système.
pip install -r desktop/requirements-build.txt
python scripts/build_desktop_server.py
cd desktop
npm ci
npm run build
```

La construction est native : un paquet par système et architecture. Les versions locales de développement ne constituent pas des versions signées ou notariées.
