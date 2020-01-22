# Classe `Litteral`

Objet permettant de gérer un littéral

## Attributs

`__value`: de type `None` ou `int`

## Méthodes

* `__init__(value)` Constructeur. Argument `value` de type `int` ou `None`
* `clone()`: Renvoie un objet de type `Litteral` de même valeur
* `negClone()`: Renvoie un objet de type `Litteral` de valeur opposé
* `__str__()`: Conversion en chaine de caractères
* `getValue()`: getter pour obtenir la valeur
* `getBinary(wordSize)`:
    * Si `None` Renvoie une chaine de caractères constituée de `wordSize` 1
    * Sinon renvoie une représentation binaire de l'entier (complément à deux pour les entiers négatifs)