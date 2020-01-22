# Classe `Litteral`

Objet permettant de gérer un littéral

## Attributs

`__value`: de type `int`

`__big` : booléen indiquant que le littéral devra, le cas échéant, être placé sur une pleine ligne et pas à l'intérieur d'une commande.

## Méthodes

* `__init__(value, big=False)` Constructeur. Argument `value` de type `int`
* `clone()`: Renvoie un objet de type `Litteral` de même valeur
* `negClone()`: Renvoie un objet de type `Litteral` de valeur opposé
* `__str__()`: Conversion en chaine de caractères
* `setBig()`: Met à `True` le booléen `__big`
* `isBig()`: Retourne la valeur du booléen `__big`
* `getValue()`: getter pour obtenir la valeur
* `getBinary(wordSize)`:

Renvoie une représentation binaire de l'entier (complément à deux pour les entiers négatifs)

Dans le cas où la représentation serait trop grande pour la place attribuée par `wordSize`, retourne un mot tout à `1`.
