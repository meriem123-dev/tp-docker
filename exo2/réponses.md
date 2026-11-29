Q1 : le fichier était sauvegardé dans le système de fichiers du conteneur , sa suppression entraine la suppression du fichier .

Q2 : oui , car il est stocké dans un volume nommé (mes-données) qui est indépendant du conteneur .

Q3 : un conteneur (backend) qui écrit dans un volume les données , un deuxième conteneur (IA) qui lit les données et effectue des analyses et des prédictions .

Q4 : les modifications sont visibles immédiatement par ce que les deux dossiers (conteneur et dossier de travail ) sont synchronisés grace au bind mount .

Q5 : la commande échoue car le dossier est monté en lecture seule, donc le conteneur ne peut pas modifier son contenu .

Q6 : 
 Critère	             Volume nommé	                                   Bind mount

Gestion par Docker	        Oui	                                    Non, géré par l'hôte

Emplacement	            Stockage géré par Docker	               Chemin précis sur l'hôte

Cas d'usage	        Persistance des bases de données          Développement et partage de fichiers

Q7 : Les données restent disponibles après la suppression du conteneur, car elles sont stockées dans le volume nommé pgdata .

Q8 : "Mountpoint": "/var/lib/docker/volumes/pgdata/_data"

étape 12  : docker run --rm -v pgdata:/data:ro -v "$(pwd):/backup" alpine tar czf /backup/pgdata-backup.tgz -C /data .