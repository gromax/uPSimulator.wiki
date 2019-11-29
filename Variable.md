# Variable

## Noms autorisés

Caractères a-z A-Z _ 0-9 si pas en première lettre

x1 est autorisé mais pas 1x

Expression régulière correspondante [a-zA-Z_][a-zA-Z_0-9]*

## Données

Le programme garde un dictionnaire avec tous les noms de variables détectés.

Quand il en trouve une nouvelle, comme affectation ou dans une expression, il l'ajoute.

Au moment de la production du code, le programme attribue à chaque variable une adresse mémoire.
