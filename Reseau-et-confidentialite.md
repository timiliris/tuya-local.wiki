# Réseau et confidentialité

## Ce qui reste local

La vidéo caméra, les sorties RTSP/WebRTC, la conversion FFmpeg, l’analyse IA et les vignettes sont traitées sur le serveur. Les connexions caméra refusent les relais vidéo publics. Le lecteur navigateur n’utilise pas de STUN/TURN public.

Le compte, le réveil et la signalisation restent dépendants de Tuya. PTZ et réglages peuvent également passer par Tuya. Le projet ne modifie pas le firmware.

## Docker et accès distant

- Interface : `127.0.0.1:18788` par défaut.
- RTSP : `127.0.0.1:8554` par défaut.
- Média caméra : plage UDP 52000–52019 sur l’adresse `TUYA_HOST_IP`.
- WebRTC navigateur : plage TCP 52100–52119 sur cette même adresse.

Les VLAN doivent communiquer sur les ports nécessaires. Ouvrir un lien RTSP dans une page web ne remplace pas un lecteur compatible comme VLC.

Le serveur ne possède pas d’authentification web propre. Ne pas l’exposer directement sur Internet. Pour un accès distant, utiliser un réseau de confiance ou un accès privé protégé, et préserver le routage local des candidats vidéo. Un accès HTTPS au site ne résout pas à lui seul le routage WebRTC.

## Données

Les sessions et clés des caméras restent dans les volumes Docker ou le dossier de données de l’application bureau. Les fichiers `.env`, playlists locales, captures réseau, réglages IA et bases d’événements sont ignorés par Git. Les captures téléchargées depuis le lecteur restent sur l’appareil qui les télécharge.

Ne jamais joindre des journaux bruts, des réponses Tuya, des identifiants d’appareils ou des images privées à un ticket public. Gitleaks vérifie l’historique Git ; les seules exceptions concernent des constantes publiques de protocole et un vecteur de test précisément délimité.

Pour signaler une faille, utiliser le signalement privé GitHub s’il est disponible. Sinon ouvrir un ticket public sans preuve sensible et convenir d’un canal privé avant toute transmission.
