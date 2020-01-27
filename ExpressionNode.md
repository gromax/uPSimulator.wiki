# Classe `ExpressionNode`

Les éléments de la classe `ExpressionNode` correspondent aux nœuds de l'arbre [`Expression`](Expression). On retrouve donc une grande partie des méthodes associées aux objets `Expression`.

Un `ExpressionNode` est construit à partir du [`Token`](Token) correspondant.

Les classes héritées des `ExpressionNode` sont:

* [`UnaryNode`](#classe-unarynode)
* [`BinaryNode`](#classe-binarynode)
* [`ValueNode`](#classe-valuenode)

## Méthodes

Les méthodes de la classe `ExpressionNode` permettent de définir le comportement par défaut de certaines actions. Ces méthodes font l'objet le cas échéant d'une redéfinition par les classes héritées.

### Propriétés du nœud

* Test si valeur littérale: `isLitteral()` renvoie `False`
* Test si le nœud fait appel à l'unité arithmétique et logique: `needUAL()` renvoie `False`

     En vue de la compilation et afin de gérer le registre de sortie de l'[unité arithmétique et logique](Processeur_virtuel). On teste si le nœud fait appel à celle-ci. 

* Coût de calcul: `getRegisterCost(engine)`: prend en argument un objet de type [`ProcessorEngine`](ProcessorEngine) afin d'avoir accès aux propriétés du processeur, en particulier savoir si l'unité arithmétique et logique permet de réaliser directement des calculs à partir de littéraux.

    Renvoie `1`

    Permet de déterminer le coût de calcul d'un nœud en terme de nombre de registre.

* `isComplexeCondition()` et `isSimpleCondition()`: permet de distinguer, pour des expressions logiques, les cas `and` et `or`. Renvoie `False`

* `getComparaisonSymbol()` Renvoie une chaine de caractères avec le symbole associé au nœud pour les opérateurs de comparaison. Renvoie `None`

* `getType()` renvoie le type de l'expression. `int` pour expression arithmétique et `bool` pour expression logique. Cette fonction par défaut renvoie `int`.

### Actions sur le nœud

Une série de méthode ont été définie afin de pouvoir adapter l'expression de certaines conditions logiques aux propriétés du [processeur](Processeur_Virtuel). Par exemple, dans le cas où l'unité arithmétique et logique ne permet de tester que le caractère positif d'une valeur, une expression de type `e1<e2` sera transformée en `0 < e2-e1`.

* Négation logique d'une expression: `logicNegateClone()` Renvoie le nœud.
* Adaptation des conditions logiques: `adjustConditionClone(csl)` avec csl une liste de chaine de caractères correspondant aux symboles de comparaisons disponibles. Renvoie le nœud.
* `negToSubClone()` transforme une expression de la forme `-e` en `0-e`. Renvoie le nœud.
* `compile(CEMObject)` permet d'amorcer la compilation d'un noeud à partir d'un objet [`CompileExpressionManager`](Compilation)
* `clone()` sert à garantir l'existence de la fonction dans les classes enfant
* `boolDecompose()` sert à garantir l'existence de la fonction dans les classes enfant. Renvoie `None` par défaut.

# Classe `UnaryNode`

## Attributs

* `__knownOperators`: list de chaines de caractère définissant les opérateurs unaires connus. Valeur par défaut: = `('not', '~', '-')` 

* `__operator`: Chaine de caractère parmi les valeurs admissibles `__knownOperators`. Correspond à l'opérateur associé au nœud
* `__operand`: élément de type [`ExpressionNode`](ExpressionNode#classe-ExpressionNode)

## Méthodes

### Constructeur
`__init__(operator,operand)`: Prend comme argument d'entrée une chaine de caractère `operator` et un `ExpressionNode` `operand`

Teste si l'opérateur est admissible

Teste qu'`operand` soit bien une instance de `ExpressionNode`.

### Actions sur le noeud

* Copie du nœud: `clone()`: Renvoie un nœud `ExpressionNode` avec les mêmes propriétés (appel récursif) 
* Négation logique d'une expression `logicNegateClone()`:

    Pour le cas `not` renvoie un clone de l'opérande (`not not e = clone(e)`) (appel récursif).
    
    Renvoie le clone du nœud sinon.

* Adaptation des conditions logiques `adjustConditionClone(csl)` avec csl une liste de chaine de caractères correspondant aux symboles de comparaisons disponibles:

    Pour le cas `not` renvoie `UnaryNode("not", newOp)` avec `newOp=self.__operand.adjustConditionClone(csl)` l'adaptation de l'opérande. (appel récursif)
    
    Renvoie le nœud sinon.

* `negToSubClone()` (appel récursif) transforme une expression de la forme `-e` en `0-clone(e)` .

### Propriétés du nœud

* `isComplexeCondition()` renvoie `True` si l'opérateur est `not`, `False` sinon.
* `boolDecompose()` renvoie `"not", self.__operand` si l'opérateur est `not`, `None` sinon.
* `getType()` Si l'opérateur est `not` renvoie `bool`, `int` si l'opérateur est `~` ou `-`,  `None` en cas d'erreur

### Compilation de l'expression

* Test si le nœud fait appel à l'unité arithmétique et logique: `needUAL()` renvoie `True`
* `getRegisterCost()` (appel récursif) Pour un nœud unaire renvoie le coût associé à l'opérande (nombre de registres libres nécesssaire à l'évaluation du nœud).
* `calcCompile(CEMObject)` (appel récursif) avec `CEMObject` un objet de type [`CompileExpressionManager`](Compilation) permet de compiler l'expression et de compléter le code assembleur.

    Si l'opérateur est `not`: erreur. Pas de calcul direct possible. 

### Conversion

`__str__()` (appel récursif): renvoie une chaine de caractère avec l'opérateur et la chaine de caractère correspondant à l'opérande

# Classe `BinaryNode`

## Attributs

* `__knownOperators`: liste de chaines de caractère définissant les opérateurs binaires connus. Valeur par défaut: `('+', '-', '*', '/', '%', 'and', 'or', '&', '|', '^', '<', '>', '<=', '>=', '==', '!=')` 

* `__symetricOperators`: liste de chaines de caractère définissant les opérateurs binaires symétriques. Valeur par défaut: `('+', '*', '&', '|', '^')`

* `__logicalOperators`: liste de chaines de caractère définissant les opérateurs binaires logiques. Valeur par défaut: `("and", "or")`
* `__comparaisonOperators`: liste de chaines de caractère définissant les opérateurs binaires de comparaisons. Valeur par défaut: `("<=", "<", ">=", ">", "==", "!=")`

* `__operator`: Correspond à l'opérateur associé au nœud

* `__operands`: doublet d'éléments de type [`ExpressionNode`](ExpressionNode#classe-ExpressionNode)

## Méthodes

### Constructeur
`__init__(operator,operand1,operand2)`: Prend comme argument d'entrée une chaine de caractère `operator` et deux éléments de type `ExpressionNode` `operand1` et `operand2`

Teste si l'opérateur est admissible

Teste qu'`operand1` et `operand2` soient bien des instances de `ExpressionNode`.

### Actions sur le noeud

* Copie du nœud: `clone()`: Renvoie un nœud `ExpressionNode` avec les mêmes propriétés (appel récursif) 
* Négation logique d'une expression `logicNegateClone()`:

    * Pour les opérateurs de comparaison: renvoie un nœeud binaire `BinaryNode(newOperator, cloneOp1, cloneOp2)` avec:

        *  `newOperator` la négation de l'opérateur de comparaison (ex.: `"<":">="`)
        * `cloneOp1, cloneOp2` les clones des opérandes du nœud considéré 
    
    * Pour les opérateurs logiques `and` et `or`: renvoie un nœeud binaire `BinaryNode(newOperator, negCloneOp1, negCloneOp2)` avec:

        *  `newOperator` la négation de l'opérateur logique (`"and":"or", "or":"and"`)
        * `negCloneOp1, negCloneOp2` les négations logiques des opérandes du nœud considéré 

    * Renvoie le nœud lui-même dans les autres cas.

* Adaptation des conditions logiques `adjustConditionClone(csl)` avec csl une liste de chaine de caractères correspondant aux symboles de comparaisons disponibles:

    * Pour les opérateurs de comparaison:
    
        * L'opérateur miroir est disponible dans `csl`: renvoie `BinaryNode(newOperator, op2, op1)` avec:

            *  `newOperator` l'opérateur miroir associé à l'opérateur du noeud considéré l'opérateur de comparaison
            * `op1, op2` les opérandes du nœud considéré 
        
            ex: `e1<=e2` devient `e2>=e1`
        
        * L'opérateur inverse est disponible dans `csl`: renvoie `UnaryNode("not",BinaryNode(newOperator, op1, op2))` avec:

            *  `newOperator` l'opérateur inverse associé à l'opérateur du noeud considéré l'opérateur de comparaison
            * `op1, op2` les opérandes du nœud considéré 
        
            ex: `e1<=e2` devient `not e1>e2`

         * L'opérateur inverse-miroir est disponible dans `csl`: renvoie `UnaryNode("not",BinaryNode(newOperator, op2, op1))` avec:

            *  `newOperator` l'opérateur inverse associé à l'opérateur du noeud considéré l'opérateur de comparaison
            * `op1, op2` les opérandes du nœud considéré 
        
            ex: `e1<=e2` devient `not e2<e1`

    * Pour les opérateurs logiques `and` et `or`: renvoie un nœeud binaire `BinaryNode(operator, newOp1, newOp2)` avec:

        * `operator` l'opérateur du nœud considéré
        * `newOp1, newOp2` l'adaptation des conditions logiques pour les opérandes du nœud considéré 

    * Renvoie le nœud lui-même dans les autres cas.

### Propriétés du nœud

* `isComplexeCondition()` renvoie `True` si l'opérateur est `and` ou `or`, `False` sinon.
* `boolDecompose()` renvoie `__operator, __operand[0],__operand[1]` si l'opérateur est `and` ou `or` , `None` sinon.
* `getType()` 

    * Si l'opérateur est un opérateur logique `and` ou `or` et les opérandes sont de type `bool` renvoie `bool`
    * Si l'opérateur correspond à une opération arithmétique et les opérandes sont de type `int` renvoie `int`
    * Si l'opérateur est un opérateur de comparaison est les opérandes sont de type `int` renvoie `bool`
    * Renvoie `None` dans les autres constructions invalides
* `isSymetric()` renvoie `True` si l'opérateur fait partie des opérateurs symétriques `__symetricOperators`


### Compilation de l'expression

* Test si le nœud fait appel à l'unité arithmétique et logique: `needUAL()` renvoie `True`
* `getRegisterCost()` (appel récursif). Supposons que lors du calcul, l'opérande *A* soit évalué avant l'opérande *B*. Soit *cA* le coût de calcul de l'opérande *A* et *cB* le coût de l'opérande *B*. Le résultat de *A* est stocké dans un registre le temps du calcul de *B*: *cB + 1* registres seront occupés pendant le calcul de *B*. Le coût total de calcul pour le nœud considéré est donc *max(cA, cB+1)*.

    On cherchera à minimiser le coût de calcul en rendant possible d'évaluer en premier lieu l'opérande de plus grand coût. Le coût de calcul devient alors ***min(max(cA,cB+1), max(cB,cA+1))*** . Dans ce cas, il convient aussi mémoriser l'ordre de calcul pour les opérateurs non symétriques.
* `calcCompile(CEMObject)` (appel récursif) avec `CEMObject` un objet de type [`CompileExpressionManager`](Compilation) permet de compiler l'expression et de compléter le code assembleur. Compte tenu des contraintes de coût de calcul, on évalue en premier lieu l'opérande de plus grand coût tout en mémorisant l'ordre de calcul pour les opérateurs non symétriques.

### Conversion

`__str__()` (appel récursif): renvoie une chaine de caractère.


# Classe `ValueNode`

## Attributs

* `__Value`: de type [`Litteral`](Litteral) ou [`Variable`](Variable)

## Méthodes

### Constructeur
`__init__(value)`: Prend comme argument d'entrée un objet `value` de type [`Litteral`](Litteral) ou [`Variable`](Variable)

### Actions sur le noeud

* Copie du nœud: `clone()`: Renvoie un nœud `ExpressionNode` avec les mêmes propriétés

### Propriétés du nœud

* `getValue()` renvoie la valeur associée au nœud (littéral ou variable)
* `isLitteral()` renvoie `True` si la valeur associée au nœud est de type littéral


### Compilation de l'expression

* `calcCompile(CEMObject)` avec `CEMObject` un objet de type [`CompileExpressionManager`](Compilation) permet de compiler l'expression et de compléter le code assembleur.

### Conversion

`__str__()` (appel récursif): renvoie une chaine de caractère.