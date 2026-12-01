Q1 : 
   bridge : réseau isolé de conteneurs 
   host :   partage du réseau de l'hote 
   none :   aucune connectivité réseau externe

Q2 : le réseau par défaut bridge ne fournit pas la résolution DNS entre les conteneurs par leurs noms .

Q3 : les réseaux personalisés permettent la résolution DNS entre les noms de conteneurs .

Q4 : parce que le conteneur web et client appartiennent au meme réseau tp-net , ils peuvent don communiquer directement via le réseau virtuel docker .

Q5 : la page n'est pas accesssible , car le port n'est pas publié sur un port de la machine hote .

Q6 : l'accès par nom de conteneur :  est utilisé pour la communication entre les conteneurs , utilise DNS interne de Docker ,necessite un réseau commun .

 l'accès par numéro de port publié : utilisé pour accèder au conteneur depuis l'hote , utilisé pour une correspondance entre le port de l'hote et le conteneur .

Q7 : l'intéret des réseaux isolés est de regrouper les services ayant besoin de communiquer entre eux .
      
Schéma :
 avant la connexion : tp-net (web) /// autre-net (intrus)
 aprés la connexion : tp-net : web + intrus
 aprés la déconnexion : tp-net : web /// autre-net (intrus)




