# Classe `Expression`

La classe `Expression` contient l'arbre décrivant une [expression logique ou arithmétique](Langage_Structure#expressions-admissibles) et l'ensemble des méthodes permettant de manipuler celui-ci.

## Attributs

`__rootNode`: élément de type [`Node`](Node) correspondant à la racine de l'expression

## Méthodes

### Constructeur

`__init__(rootNode)` avec rootNode un élément de type [`Node`](Node) correspondant à la racine de l'expression

### Actions sur l'expression

Une série de méthode ont été définie afin de pouvoir adapter l'expression de certaines conditions logiques aux propriétés du [processeur](Processeur_Virtuel). Par exemple, dans le cas où l'unité arithmétique et logique ne permet de tester que le caractère positif d'une valeur, une expression de type `e1<e2` sera transformée en `0 < e2-e1`.

L'ensemble des méthodes ci-après s'appuie sur les méthodes équivalentes au niveau de la classe [`Node`](Node). Les méthodes présentées renvoient une copie de l'expression initiale.

* Négation logique d'une expression: `logicNegateClone()`
* Adaptation des conditions logiques: `adjustConditionClone(csl)` avec csl une liste de chaine de caractères correspondant aux symboles de comparaisons disponibles.
* `negToSubClone()` transforme une expression de la forme `-e` en `0-e`.  

### Propriétés de l'expression

Un certain nombre de méthodes permettent de tester des propriétés de l'expression:

* `isComplexeCondition()` et `isSimpleCondition()`: permet de distinguer, pour des expressions logiques, les cas `and` et `or`
* `boolDecompose()` dans le cas d'une expression logique, permet de renvoyer un tuple avec le type d'opération et les expressions enfants. Renvoie `None` si l'expression n'est pas une expression logique.
* `getType()` Parcours récursif de l'arbre pour déterminer le type de l'expression: `int` ou `bool`. `None` en cas d'erreur
* `getComparaisonSymbol()` Renvoie une chaine de caractères avec le symbole associé au nœud pour les opérateurs de comparaison.

### Compilation de l'expression

* `getRegisterCost()` permet d'obtenir le coût de calcul d'une expression (nombre de registres libres nécesssaire à l'évaluation de l'expression) qui correspond au coût de calcul de son nœud racine.
* `compile(cem)` avec `cem` un objet de type [`CompileExpressionManager`](Compilation) permet de compiler l'expression et de compléter le code assembleur.

### Conversion

`__str__()`: permet la conversion de l'arbre expression en une chaine de caractères.