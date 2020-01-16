# Classe LineParser

Chaque ligne traitée par [`CodeParser`](CodeParser) est transmise à un objet de classe `LineParser` qui pourra renvoyer un dictionnaire avec les caractéristiques de la ligne de code (numéro de ligne, niveau d'indentation, caractère vide ou non, motif identifié (if,....), condition, expression ou variable le cas échéant).

## Attributs

La classe `LineParser` a pour attributs:

* `__expressionParser`: Objet de classe [`ExpressionParser`](ExpressionParser) permettant d'interpréter une [expression logique ou arithmétique](Langage_Structure#expressions-admissibles) le cas échéant
* `.__originalLine` (contient la ligne d'origine)
* `.__cleanLine` (contient la ligne épurée des commentaires et des éventuels espaces en fin de ligne)
* `.__caracteristiques` dictonnaire pouvant contenir:

    * `lineNumber`: contient le n° de ligne traitée, passé en paramètre au constructeur
    * `indentation`: contient le nombre d'espace pour l'indentation
    * `emptyLine`: True si ligne est vide, False sinon
    * `type`: correspond au motif identifié (if, elif, while, else, print, input, affectation)
    * `condition`: contient un objet [`Expression`](Expression) de type bool pout les motifs attendant une condition
    * `expression`: contient un objet [`Expression`](Expression) s'il s'agit d'une affectation ou d'un print
    * `variable`: contient un objet [`Variable`](Variable) s'il s'agit d'une affectation ou d'un input

## Méthodes

### Constructeur

`__init__(originalLine, lineNumber)`: Le constructeur prend comme argument d'entrée la chaine de caractère correspondant à la ligne à interpréter (`originalLine`) et un entier correspondant au numéro de la ligne dans le code (`lineNumber`)

### Mise en forme

`__suppCommentsAndEndSpaces(line)` permet de nettoyer une chaine de caractère `line` en supprimant commentaires et espaces terminaux. Renvoie une chaine de caractère.

### Niveau d'indentation

`__countIndentation(line)` dénombre les espaces d'une chaine de caractère `line`. Renvoie un entier.

### Identification d'un motif

`__identificationMotif(line)` Permet de tester différents motifs possibles dans une chaine de caractère `line`: la ligne est-elle un [test de structure](#test-de-structure), un [`else`](#else), une [entrée](`#entree`), [sortie](`#sortie`) ou une [affectation](#affectation).

Renvoie `True` si un motif est identifié, une erreur sinon.

#### Test de structure

`__isTestStructure(testStructureKeyword, line)` avec `testStructureKeyword` et `line` des chaines de caractère.

Vérifie que le test correspond bien à une structure admissible branchement conditionnel `if`, `elif` ou boucle `while`.

Si le test est admissible, la méthode vérifie que la structure est bien de la forme `test expr:` avec `expr` une expression régulière associée aux expressions logiques et arithmétiques par les  objets [`ExpressionParser`](ExpressionParser)

Si la structure est admissible, l'expression logique est interprétée par `__expressionParser` et les champs [`__caracteristiques["type"]` et `__caracteristiques["condition"]`](#attributs) sont renseignés

Renvoie une valeur booléenne `True` si le dictionnaire `__caracteristiques` a pu être complété, `False`sinon.

#### Else

`__isElse(line)` test une chaine de caractère `line` est de la forme `^\s*else\s*:$``

#### Entrée

`__isInput(line)` avec `line` une chaines de caractère.

Vérifie que la structure est bien de la forme `var = input()` avec `var` une expression régulière associée aux variables par les objets [`ExpressionParser`](ExpressionParser)

Si la structure est admissible les champs [`__caracteristiques["type"]` et `__caracteristiques["variable"]`](#attributs) sont renseignés.

Renvoie une valeur booléenne `True` si le dictionnaire `__caracteristiques` a pu être complété, `False`sinon.

#### Sortie

`__isPrint(line)` avec `line` une chaines de caractère.

Vérifie que la structure est bien de la forme `print(expr)` avec `expr` une expression régulière associée aux expressions logiques et arithmétiques par les  objets [`ExpressionParser`](ExpressionParser)

Si la structure est admissible, l'expression logique est interprétée par `__expressionParser` et les champs [`__caracteristiques["type"]` et `__caracteristiques["expression"]`](#attributs) sont renseignés

Renvoie une valeur booléenne `True` si le dictionnaire `__caracteristiques` a pu être complété, `False`sinon.

#### Entrée

`__isAffectation(line)` avec `line` une chaines de caractère.

Vérifie que la structure est bien de la forme `var = expr` avec `var` une expression régulière associée aux variables et `expr` une expression régulière associée aux expressions logiques et arithmétiques par les objets [`ExpressionParser`](ExpressionParser)

Si la structure est admissible, l'expression logique est interprétée par `__expressionParser` et les champs [`__caracteristiques["type"]`, `__caracteristiques["variable"]` et `__caracteristiques["expression"]`](#attributs) sont renseignés

Renvoie une valeur booléenne `True` si le dictionnaire `__caracteristiques` a pu être complété, `False`sinon.

#### Accesseur

`getCaracs()` permet d'accéder au dictionnaire `__caracteristiques`

#### Conversion

`__str__` Permet la conversion du dictionnaire `__caracteristiques` en chaine de caractère