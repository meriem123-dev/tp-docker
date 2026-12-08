Q1 : 
 pour que Docker réutilise cette couche de dépendances àa chaque reconstruction .

Q2 :
 oui il est conservé , car les conteneurs et le réseau uniquement qui sont suuprimés , le volume nommé n'est pas supprimé .

Q3 : Non il n'est pas conservé , car l'option -v supprime les volumes également .

Q4 : Docker compose crée autoùatiqument un réseau interne au projet , ce qui permet aux services de ce projet de communiquer .

Q5 : Deux conteneurs Flask seraient démarrés au lieu d'un seul.

Les deux conteneurs : utiliseraient la même image , accéderaient au même service Redis , partageraient donc le même compteur de visites.
  