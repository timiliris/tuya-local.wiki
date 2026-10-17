# Caméras et réglages

## Lecture

Le lecteur privilégie WebRTC local. Si le navigateur ne décode pas la HD H.265, une conversion H.264 locale sert de repli. La qualité SD utilise moins de ressources. VLC peut ouvrir les liens RTSP HD/SD fournis par chaque caméra ; préférer RTSP sur TCP.

## Mode sentinelle

Choisir les caméras, puis une mosaïque ou une rotation. Le plein écran et le maintien de l’écran éveillé sont proposés lorsque le navigateur le permet. Le lecteur reconnecte automatiquement un flux interrompu. Le visionnage continu consomme la batterie des caméras solaires.

## Réglages

Le panneau affiche uniquement les réglages typés reconnus dans le schéma de chaque caméra : image, détection, enregistrement, batterie et stockage selon le modèle. Les capacités ne sont pas identiques d’une caméra à l’autre.

Modifier les options, puis enregistrer le lot. Le serveur peut réveiller une caméra sur batterie avant de transmettre le changement. Il relit les valeurs remontées par Tuya : « confirmé » décrit cet état remonté, pas une vérification physique indépendante.

Une modification intervenue depuis l’application du téléphone pendant le réveil ne doit pas être écrasée. Le mode confidentialité n’est pas contourné par le réveil automatique. Les commandes PTZ et les réglages peuvent utiliser le cloud Tuya ; aucun flux vidéo cloud n’est requis.
