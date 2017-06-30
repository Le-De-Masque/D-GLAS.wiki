# Besoins

## Administratif
* liste exhaustive des jeux
* pour chaque jeux, connaitre leurs état (neuf, usée, mort, .. [avec commentaire]) et la date; évol état précis avec les jetons perdu..
* pour chaque jeux, connaitre le propriétaire
* pour chaque jeux, connaitre la position physique ( [lieu]1 ---- *[zone, accessibilité par public] )
* connaitre les mouvements de jeux et historiser

## mise en place
* les lieux est sous lieux sont dans la même table
* trigger after insert sur table d'association jeux/mvt pour maj d'un champ position dans la table jeu