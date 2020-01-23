# Classe `Litteral`

Objet permettant de gérer un littéral

## Attributs

`__value`: de type `int`

## Méthodes

* `__init__(value)` Constructeur. Argument `value` de type `int`
* `clone()`: Renvoie un objet de type `Litteral` de même valeur
* `negClone()`: Renvoie un objet de type `Litteral` de valeur opposé
* `__str__()`: Conversion en chaine de caractères
* `isBig(bitSize)`: Retourne `True` si la valeur du littéral ne pourra pas loger, en nombre positif, dans l'espace laissé par `bitSize`.
* `getValue()`: getter pour obtenir la valeur
* `getBinary(wordSize)`:

Renvoie une représentation binaire de l'entier (complément à deux pour les entiers négatifs)

Dans le cas où la représentation serait trop grande pour la place attribuée par `wordSize`, retourne un mot tout à `1`.
* `getBinaryForPos(wordSize)`:

Renvoie une représentation binaire de l'entier, uniquement en nombre positif.

Dans le cas où le nombre serait négatif ou bien trop grand, retourne un mot tout à `1`.
