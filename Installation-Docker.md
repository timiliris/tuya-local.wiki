# Installer le serveur Docker

Prérequis : Docker Compose et un compte Tuya / Smart Life qui voit déjà les caméras. Le serveur doit pouvoir communiquer avec le VLAN des caméras.

```sh
git clone https://github.com/timiliris/tuya-local.git
cd tuya-local
cp .env.example .env
```

Dans `.env`, renseigner `TUYA_HOST_IP` avec l’adresse IPv4 locale de la machine Docker, puis lancer :

```sh
docker compose up -d --build
```

Ouvrir `http://127.0.0.1:18788/`, choisir la région correspondant au compte et scanner le QR code depuis Tuya / Smart Life.

L’interface et RTSP sont limités à localhost par défaut. Les ports vidéo WebRTC sont liés à l’adresse locale configurée. Pour une autre machine, consulter [Réseau et confidentialité](Reseau-et-confidentialite) avant de modifier les accès.

Les volumes `tuya_data` et `tuya_config` contiennent les sessions et les réglages ; une mise à jour ne doit pas les supprimer.

```sh
git pull --ff-only
docker compose up -d --build
```

Une seule image contient le moteur Go corrigé, le serveur Python, FFmpeg, les modèles IA et l’interface web. Aucun ancien bridge externe n’est requis.
