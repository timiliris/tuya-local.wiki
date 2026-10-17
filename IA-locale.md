# IA locale

L’analyse est effectuée par le serveur ; le navigateur reçoit les résultats. Elle reste disponible sans lecteur web ouvert, selon le fonctionnement choisi par caméra.

- **Désactivée** : aucune analyse pour cette caméra.
- **Suivre un lecteur existant** : analyse passive d’un flux local ouvert par VLC ou le lecteur intégré ; arrêt avec le dernier lecteur. Elle ne réveille pas la caméra pour l’IA.
- **Analyse continue** : le serveur ouvre son propre flux pour une caméra alimentée. Les modèles sur batterie reconnus sont forcés en mode passif. Des capacités manquantes sont traitées de façon conservatrice.

NanoDet standard et compact sont inclus dans l’image ou le paquet au moment de sa construction. Les modèles sont téléchargés depuis une révision OpenCV Zoo fixée et leur empreinte est vérifiée. Aucun appel à un service d’inférence externe n’est effectué.

Par caméra : classes d’objets, confiance minimale, taille minimale, zone d’analyse, cadence de 1 à 5 secondes, confirmations successives et intervalle entre événements similaires. Les détections sont des propositions du modèle ; un score n’est pas une garantie d’exactitude et il n’y a pas d’identification des personnes.

La page IA affiche l’état du serveur par caméra, les résultats récents et les observations regroupées par caméra et type d’objet. Les encadrements sont dessinés sur le lecteur. L’historique est limité à sept jours et 500 observations. Les vignettes sont facultatives et stockées localement dans la base d’événements.

Les réglages IA, la base et ses vignettes sont exclus du dépôt Git et des constructions Docker. Les lecteurs et processus d’analyse sont bornés ; le serveur reconnecte les flux et libère les ressources à la désactivation.
