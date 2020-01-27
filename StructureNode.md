# Classe `StructureNode`

Les éléments de la classe `StructureNode` correspondent aux nœuds de l'arbre [`__structuredListeNode`](CodeParser#attributs). Ils permettent la description des structures de contrôle et leur organisation

Afin de décrire les différentes structures de contrôle permises par le [langage jouet](Langage_Structure), les classes héritées des `StructureNode` sont:

* [`IfNode`](#classe-ifnode)
* [`IfElseNode`](#classe-ifelsenode)
* [`WhileNode`](#classe-whilenode)
* [`LabelNode`](#classe-labelnode)
* [`AffectationNode`](#classe-affectationnode)
* [`InputNode`](#classe-inputnode)
* [`PrintNode`](#classe-printnode)
* [`JumpNode`](#classe-jumpnode)

## Attributs

`_lineNumber`: numéro d'ordre du nœud considéré de type `int`. Valeur par défaut `0`. Correspond au numéro de ligne de l'instruction considérée dans le code assembleur final.

## Méthodes

* `getLineNumber()`: renvoie le numéro de ligne

* `getLinearStructureList(csl)`: avec `csl` une liste de chaine de caractères correspondant aux symboles de comparaison disponibles dans le [modèle de processeur retenu](Processeur_virtuel). Permet le cas échéant d'[adapter les expressions logiques](ExpressionNode#actions-sur-le-noeud).

    Renvoie une liste correspondant à une version linéaire de la structure: boucles et conditions sont remplacés par des branchements.

* `__str__()` renvoie une chaine de caractères `"noeud de structure"`

# Class `IfNode`

Correspond à la structure:
```python
if e:
    c
```

avec `e` une expression et `c` une commande 

## Attributs

* `_condition`: objet de type [`ExpressionNode`](ExpressionNode) correspondant au test logique `e`

* `_children`: éléments de type `StructureNode` correspondant à la commande `c`

## Méthodes

### Constructeur

`__init__(lineNumber, condition, children)` avec
*  `lineNumber`: un entier
* `condition`: une [`ExpressionNode`](ExpressionNode) logique (type `bool`)
* `children`: une liste de [`StructureNode`](StructureNode)

### Conversion en structure linéaire

Ci-après, `csl` correspond à une liste de chaine de caractères correspondant aux symboles de comparaison disponibles dans le [modèle de processeur retenu](Processeur_virtuel).

* `getLinearStructureList(csl)`: Renvoie une liste correspondant à une version linéaire de la structure: boucles et conditions sont remplacés par des branchements.
    
    * Crée deux [`LabelNode`](#classe-labelnode) pour baliser le début et la fin du bloc `if`
    * Décompose en branchements la condition logique `_condition`
    * Décompose en branchements chacun des éléments de `_children`

* `_decomposeCondition(csl, cibleOUI, cibleNON)`: On souhaite raisonner sur la négation de la condition, adaptée aux symboles de comparaison disponibles dans le [modèle de processeur retenu](Processeur_virtuel).

    Renvoie une liste de nœud de type [`LabelNode`](#classe-labelnode) et [`JumpNode`](#classe-jumpnode)

* `_recursiveDecomposeComplexeCondition(conditionSaut, cibleDirecte, cibleSautCond)` avec :
    * `conditionSaut`: une [`ExpressionNode`](ExpressionNode) logique (type `bool`)
    * `cibleDirecte` et `cibleSautCond` des [`LabelNode`](#classe-labelnode) correspondant respectivement au cas `conditionSaut = False` et `conditionSaut = True`

    On distingue le cas des conditions élémentaires (comparaisons de deux expressions `==`, `<`,...) et le cas des conditions complexes (`not`, `and` ou `or`) pour lesquelles on décompose l'expression en conditions élémentaires.

    Renvoie une liste de nœud de type [`LabelNode`](#classe-labelnode) et [`JumpNode`](#classe-jumpnode)

* `_recursiveLinearStructureListOnChildren(csl, childrenList)`: Renvoie la version développée de la structure linéaire de l'ensemble des éléments du liste `childrenList` de `StructureNode`.


### Conversion en chaine de caractère

`__str__()` conversion en chaine de caractères. 

`_childrenStr(childrenList)`: appel récursif pour obtenir la conversion en chaine de caractères d'une liste `childrenList` de `StructureNode`. 

# Class `IfElseNode`

Hérite de [`IfNode`](#classe-ifnode).

Correspond à la structure:
```python
if e :
    c1
else:
    c2
```

## Attributs

* `_ifLineNumber`: entier correspondant au numéro de la ligne de la structure `if` à laquelle est liée le `else``
* `_elseLineNumber`: entier correspondant au numéro de la ligne du `else`
* `_condition`: objet de type [`ExpressionNode`](ExpressionNode) correspondant au test logique `e`
* `_ifChildren`: éléments de type `StructureNode` correspondant à la commande `c1`
* `_elseChildren`: éléments de type `StructureNode` correspondant à la commande `c2`

## Méthodes

### Constructeur

`__init__(ifLineNumber, condition, ifChildren, elseLineNumber, elseChildren)` avec
*  `ifLineNumber` et `elseLineNumber`: entiers
* `condition`: une [`ExpressionNode`](ExpressionNode) logique (type `bool`)
* `ifChildren` et `elseChildren`: deux listes de [`StructureNode`](StructureNode)

### Conversion en structure linéaire

Ci-après, `csl` correspond à une liste de chaine de caractères correspondant aux symboles de comparaison disponibles dans le [modèle de processeur retenu](Processeur_virtuel).

* `getLinearStructureList(csl)`: Renvoie une liste correspondant à une version linéaire de la structure: boucles et conditions sont remplacés par des branchements.
    
    * Crée trois [`LabelNode`](#classe-labelnode) pour baliser le début du bloc `if`, le début du bloc `else` et la fin du bloc conditionnel
    * Décompose en branchements la condition logique `_condition`
    * Décompose en branchements chacun des éléments de `_ifChildren` et `_elseChildren` 

# Class `While`

Hérite de [`IfNode`](#classe-ifnode).

Correspond à la structure:
```python
while e :
    c1
```
## Méthodes

### Conversion en structure linéaire

Ci-après, `csl` correspond à une liste de chaine de caractères correspondant aux symboles de comparaison disponibles dans le [modèle de processeur retenu](Processeur_virtuel).

* `getLinearStructureList(csl)`: Renvoie une liste correspondant à une version linéaire de la structure: boucles et conditions sont remplacés par des branchements.
    
    * Crée trois [`LabelNode`](#classe-labelnode) pour baliser la condition, le début du bloc de commande, la fin du bloc de commande
    * Crée un [`JumpNode`](#classe-jumpnode) pointant vers le `LabelNode` initiant la condition.
    * Décompose en branchements la condition logique `_condition`
    * Décompose en branchements chacun des éléments de `_children`

# Classe `LabelNode`

## Attribut
`__Index`: entier. Index de l'instance
`__currentIndex`: entier (attribut de classe). Compteur des index attribués

## Méthodes

* `__init__()`: Constructeur.
* `getNextFreeIndex()`: incrémente le compteur d'index. Renvoie l'index disponible suivant.
*  `__str__()`: convertit la nœud en chaine de caractères.

# Classe `JumpNode`

## Attribut

* `_condition`: [`ExpressionNode`](ExpressionNode) logique simple ou `None`.
* `_lineNumber`: entier.
* `_cible`: [`LabelNode`](#classe-labelnode)

## Méthodes

### Constructeur

`__init__(lineNumber, cible, condition=None)`

### Accesseurs

* `getCible()`: renvoie le [`LabelNode`](#classe-labelnode) `_cible`
* `getCondition()`: renvoie l'[`ExpressionNode`](ExpressionNode) `_condition`

### Modification

`assignNewCibleClone(newCible)`: crée un nouveau [`JumpNode`](#classe-jumpnode) de même numéro de ligne, même condition mais nouvelle cible.

### Conversion
`__str__()`: convertit la nœud en chaine de caractères.



# Classe `AffectationNode`

Correspond à la commande:
```python
x = e
```
avec `x` une variable et `e` une expression arithmétique.

## Attributs

* `_lineNumber`: entier
* `_cible`: [`Variable`](Variable)
* `_expression`: [`ExpressionNode`](Expressionnode) arithmétique de type `int`

## Méthodes

### Constructeur

`__init__(lineNumber, variableCible, expression)`

### Accesseurs

* `getCible()`: renvoie la [`Variable`](#classe-labelnode) `_cible`
* `getExpression()`: renvoie l'[`ExpressionNode`](ExpressionNode) associée


### Conversion
`__str__()`: convertit le nœud en chaine de caractères.


# Classe `InputNode`
Correspond à la commande:
```python
x = input
```
avec `x` une variable.

## Attribut

* `_lineNumber`: entier
* `_cible`: [`Variable`](Variable)

### Accesseurs

`getCible()`: renvoie la [`Variable`](#classe-labelnode) `_cible`

### Conversion
`__str__()`: convertit le nœud en chaine de caractères.

# Classe `PrintNode`

Correspond à la commande:
```python
print(e)
```
avec `e` une expression arithmétique.

## Attributs

* `_lineNumber`: entier
* `_expression`: [`ExpressionNode`](ExpressionNode) arithmétique de type `int`

## Méthodes

### Constructeur

`__init__(lineNumber, expression)`

### Accesseurs

`getExpression()`: renvoie l'[`ExpressionNode`](ExpressionNode) associée


### Conversion
`__str__()`: convertit le nœud en chaine de caractères.