- Taille arène : 20 x 30 cases.
- total énergie au départ par robot : 1500
- Total joueur : 1 à 4
- Obstacles posés au hasard dans l'arène.
- Total pas des programmes : 5 à 20
- distance de réparage des robot : 4

commandes : 
- AL : deplacement aléatoire (haut,bas, droite, gauche)
- DD : déplacement dirigé (haut, bas, droite, gauche)
- MI : pose une mine, un robot de saute peut pas sauter sur sa propre mine, quand un robot passe sur sa propre mine, cela la retire, les autres perdent 200 point d'énergie.
- IN : rend le robot invisible.
- PS : poursuit le robot le plus proche détéctable (pas invisile et dans le rayon de repérage) en prenant la diagonale. 
- FT : fuit le robot le plus proche détéctable (qui n'est pas invisible et dans le rayon de réparage) en prenant la diagonale, inverse.
- TT : instruction test, oui s'il y a un robot détecté (pas invisible et dans le rayon de repérage)
- TR : tir horizontal
- TC : tir vertical 

Commande de secours
- lorsque un robot marche sur une mine, il perd l'instruction en cours, celle-ci est remplacé par une instruction de secours qui est préalablement défini.

Coût énergie

- DD : 5
- AL : 1
- PS : 4
- FT : 4
- MI : 10
- TR : 3
- TC : 3
- IN : 20
- TT : 4

Dommage infligé : 
- MI : - 200
- TC : - 20
- TR : - 20