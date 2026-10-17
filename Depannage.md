# Dépannage

## Aucune caméra après connexion

Vérifier la région du compte Tuya / Smart Life et que la caméra apparaît dans l’application du téléphone. La découverte conserve les caméras endormies même lorsque certaines capacités sont temporairement absentes.

## Réveil lent ou refusé

Une caméra solaire peut nécessiter plusieurs tentatives après une longue veille. Le moteur applique des tentatives bornées. Fermer les autres sessions de visionnage peut libérer une connexion occupée. Les diagnostics du serveur permettent de distinguer réveil, connexion et première image ; ils ne prouvent pas une fiabilité universelle sur tous les firmwares.

## HD noire

Essayer SD et le mode de compatibilité du lecteur. La HD peut être H.265 et dépendre du décodeur du navigateur ; le repli est une conversion locale H.264. Pour VLC, utiliser RTSP sur TCP.

## IA en attente

En mode passif, l’IA attend un lecteur local existant. Elle ne suit pas automatiquement une session ouverte uniquement dans l’application Tuya du téléphone. Pour une caméra alimentée, choisir le mode continu si l’analyse doit tourner sans lecteur.

## Serveur bureau introuvable

Vérifier l’adresse racine et l’accès réseau. Une compilation bureau sans les ressources du serveur peut connecter un serveur existant, mais ne peut pas démarrer le serveur intégré. Préparer les ressources avant la construction finale.

## Après une mise à jour

Relancer la construction Docker ou installer le nouveau paquet, puis recharger l’interface. Ne pas supprimer les volumes ou le dossier de données pour résoudre un problème d’affichage.
