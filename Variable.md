# Classe `Variable`

Objet permettant de gérer une variable en mémoire

## Attributs

* `__nom`: chaine de caractères correspondant au nom de la variable
* `__value` : valeur à l'initialisation. Par défaut `0`.

## Méthodes

* `__init__(nom, value = 0)`: Constructeur. Argument `nom` chaine de caractères correspondant au nom de la variable. Argument `value` pour la valeur initiale. Par défaut `0`.
* `getName()`: Accesseur. Renvoie la chaine de caractères correspondant au nom de la variable
* `clone()`: Renvoie un objet de type `Variable` de même nom
* `__str__()`: Conversion en chaine de caractères
* `getBinary(wordSize)`: Renvoie une chaine de caractères constituée de `wordSize` 0
* `getValue()`: getter pour la valeur initiale.