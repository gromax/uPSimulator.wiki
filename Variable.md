# Classe `Variable`

Objet permettant de gérer une variable en mémoire

## Attributs

`__nom`: chaine de caractères correspondant au nom de la variable

## Méthodes

* `__init__(nom)`: Constructeur. Argument `nom` chaine de caractères correspondant au nom de la variable
* `getName()`: Accesseur. Renvoie la chaine de caractères correspondant au nom de la variable
* `clone()`: Renvoie un objet de type `Variable` de même nom
* `__str__()`: Conversion en chaine de caractères
* `getBinary(wordSize)`: Renvoie une chaine de caractères constituée de `wordSize` 0