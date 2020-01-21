# Classe `CompileExpressionManager`

Produit le code assembleur correspondant à l'évaluation d'une [expression arithmétique ou logique](Langage_Structure).

Assure la gestion des registres et mémoires nécessaire au calcul.

## Attributs

* `__engine`: objet de classe [`ProcessorEngine`](Processeur_virtuel). Définit le modèle de processeur retenu (nombre de registre, gestion de la mémoire, opération de l'UAL,...)

* `__asmManager`: Objet de classe [`AssembleurContainer`](AssembleurContainer) contenant le code assembleur et les méthodes associées.

* `__lineNumber`: Entier. Correspond au numéro de la ligne de code pour laquelle est évaluée l'expression

* `__registersNumber`: Entier. Nombre total de registres disponibles
* `__registerStack`: Liste d'entiers. Piles des registres utilisés.
* `__availableRegisters`: Liste d'entiers. Piles des registres disponibles.
* `__memoryStackLastIndex`: Pointeur vers le sommet de la pile mémoire
* `log`: Chaine de caractères. Enregistrement des messages d'erreurs éventuels

## Méthodes

### Constructeur

`__init__(engine, asmManager, lineNumber)` avec:

* `engine`: objet de classe [`ProcessorEngine`](Processeur_virtuel). Définit le modèle de processeur retenu (nombre de registre, gestion de la mémoire, opération de l'UAL,...)

* `asmManager`: Objet de classe [`AssembleurContainer`](AssembleurContainer) contenant le code assembleur et les méthodes associées.

* `lineNumber`: Entier. Correspond au numéro de la ligne de code pour laquelle est évaluée l'expression. Valeur par défaut -1.

### Ajout d'une opération simple

Les opérations suivantes permettent l'injection du code assembleur correspondant à un nœud de l'arbre d'[expression arithmétique](Expression) 

#### Opérateur binaire

`pushBinaryOperator(operator, directOrder)` avec:
* `operator` une chaine de caractères parmi `+, -, *, /, %, &, |, cmp` précisant l'opération à réaliser
* `directOrder` un booléen.

Pour une opération de la forme `e1 op e2` avec `op` l'opérateur:
* `directOrder = True` si `e1` a été évalué avant `e2`
* `directOrder = False` si `e2` a été évalué avant `e1`

Permet de minimiser le coût de calcul du nœud considéré en calculant le nœud de plus grand coût en premier. (voir [`node.getRegisterCost`](Node#compilation-de-l-expression)). Libère les 2 registres au sommet de la pile, ajoute l'opération, occupe le premier registre libre pour le résultat. 


`pushBinaryOperatorWithLitteral(operator, litteral)` avec:
* `operator` une chaine de caractères parmi `+, -, *, /, %, &, |` précisant l'opération à réaliser
* `litteral` un objet de la classe [`Litteral`](Litteral).

Ajoute une opération binaire dont le deuxième opérande est un littéral. Libère le registre au sommet de la pile, ajoute l'opération, occupe le premier registre libre pour le résultat. 

#### Opérateur unaire
`pushUnaryOperator(operator)` avec `operator` une chaine de caractères parmi `~, -` précisant l'opération à réaliser. Ajoute une opération unaire. Libère le registre au sommet de la pile, ajoute l'opération, occupe le premier registre libre pour le résultat. 

`pushUnaryOperatorWithLitteral(operator, litteral)` avec:
* `operator` une chaine de caractères parmi `~, -` précisant l'opération à réaliser
* `litteral` un objet de la classe [`Litteral`](Litteral).

Ajoute une opération unaire dont l'opérande est un littéral. Ajoute l'opération, occupe le premier registre libre pour le résultat. 

#### Littéral ou variable

`pushValue(value)` avec `value` un objet [`Litteral`](Litteral) ou  [`Variable`](Variable). Charge une valeur dans le premier registre disponible.

### Manipulation de registres et mémoire

`getNeededRegisterSpace(cost, needUAL)` avec

* `cost` un entier. Correspond au coût de calcul (en terme de nombre de registre occupé) du nœud en cours
* `needUAL` un booléen. `True` si le calcul en cours utilisera l'UAL

Déplace le registre 0 s'il est nécessaire pour l'UAL. Déplace au besoin les valeurs des registres vers la mémoire.

`__availableRegisterExists(self)`: renvoie un booléen. `True` s'il existe au moins un registre disponible

`__getAvailableRegister()`: renvoie le premier registre disponible. Modifie les piles de registres disponibles et occupés en conséquence.

`__swapStackRegister()`: intervertit les contenus des deux derniers étage de la pile des registres.

`__getTopStackRegister()`: retourne numéro registre au sommet de la pile, sans le libérer.Si le numéro est < 0, il s'agit d'une mémoire. Provoque le dépilage d'un item de mémoire et retour du numéro registre ayant accueilli le retour.

`__freeRegister()`: libère le dernier registre de la pile des registres. Renvoie le numéro du registre libéré

`__freeZeroRegister()`: libère spécifiquement le registre 0. Utilisé dans le cas où le modèle de processeur impose une sortie de l'UAL vers le seul registre 0.

`__copyRegisterToMemory(sourceRegister)`: copie la valeur du registre `sourceRegister` vers la pile mémoire. Incrémente le pointeur de mémoire. Ne libère pas le registre.

`__moveTopStackRegisterToMemory()`: déplace la valeur du registre au sommet de la pile vers la pile mémoire. Incrémente le pointeur de mémoire. Libère le registre.

`__moveMemoryToFreeRegister()`: déplace la valeur au sommet de la pile mémoire vers le premier registre disponible. Décrémente le pointeur de mémoire. Renvoie le numéro du registre. 

`__UALoutputIsAvailable()`: renvoie un booléen. Teste si le registre 0 est disponible dans le cas où celui-ci est la sortie unique de l'UAL. 

`resetMemory()` Vide les piles du registre, de la mémoire.

### Conversion

`stringMemoryUsage()` renvoie une chaine de caractères indiquant les registres utilisés et les registres disponibles.

`__str__()` Renvoie une chaine de caractère avec l'usage mémoire et la version assembleur du code correspondant à l'évaluation de l'expression.