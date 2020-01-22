# Classe `AssembleurContainer`

La classe `AssembleurContainer` permet, à partir d'une liste représentant le code sous une forme linéaire (voir [`CompilationManager`](CompilationManager)), de produire le [code assembleur et binaire associé](Assembleur).

## Attributs

* `__engine`: objet de classe [`ProcessorEngine`](Processeur_virtuel). Définit le modèle de processeur retenu (nombre de registre, gestion de la mémoire, opération de l'UAL,...)
* `__lines`: liste d'objets de classe [`AsmLine`](AssembleurLine). Correspond aux lignes de code assembleur générées.
* `__memoryData`: liste d'objets de classe [`Litteral`](Litteral) ou [`Variable`](Variable). Correspond à la pile valeurs en mémoire initialement.

## Méthodes

### Constructeur

`__init__(engine)`: avec `engine` un objet de classe [`ProcessorEngine`](Processeur_virtuel).

### Accesseurs

`getBinary()`: Renvoie une chaîne de caractère correspondant au code binaire suivi du contenu de la mémoire.

`getDecimal()`: Renvoie une version décimale des mots binaires du code machine

`getLineLabel(label)`: avec `label` une chaine de caractères. Renvoie le numéro de la ligne du code assembleur correspondant au `label`

`getAsmSize()`: Renvoie la taille du code assembleur, c'est à dire le nombre de ligne de code assembleur.

`getMemAbsPos(item)`: Renvoie la position dans la pile mémoire correspondant au [`Litteral`](Litteral) ou [`Variable`](Variable) `item` du code assembleur.


### Génération du code assembleur

`pushStore(lineNumber, source, destination)` Ajout d'un objet `AsmStoreLine` à `__lines` permettant d'écrire la valeur d'un registre en mémoire. Ajoute la variable dans la pile mémoire.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `source` entier correspondant au numéro du registre
* `destination` objet [`Variable`](Variable)

`pushLoad(lineNumber, source, destination)` Ajout d'un objet `AsmLoadLine` à `__lines` permettant d'écrire la valeur d'une mémoire dans un registre. Ajoute la variable dans la pile mémoire.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `source` objet [`Variable`](Variable)
* `destination` entier correspondant au numéro du registre

`pushMove(lineNumber, source, destination)` Ajout d'un objet `AsmMoveLine` à `__lines` permettant d'écrire la valeur d'une d'un registre ou d'un littéral dans un registre. Ajoute le littéral dans la pile mémoire le cas échéant.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `source` entier correspondant au numéro du registre ou objet [`Litteral`](Litteral)
* `destination` entier correspondant au numéro du registre

`pushUal(lineNumber, operator, destination, operands)` Ajout d'un objet `AsmUalLine` à `__lines` permettant de réaliser une opération arithmétique ou logique.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `operator` chaine de caractères décrivant l'opération
* `destination` entier correspondant au numéro du registre
* `operands` tuple avec un entier pour le premier terme et un entier ou un [`Litteral`](Litteral) pour le second terme

`pushCmp(lineNumber, destination, operand1, operand2)` Ajout d'un objet `AsmCmpLine` à `__lines` permettant de réaliser une comparaison de deux entiers.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `destination` entier correspondant au numéro du registre destination
* `operand1` un entier correspondant au numéro du premier registre à comparer
* `operand2` un entier correspondant au numéro du second registre à comparer

`pushInput(lineNumber, destination)`: Ajout d'un objet `AsmInputLine` à `__lines` permettant de rentrer une valeur au clavier et de la stocker dans une variable.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `destination` [`Variable`](Variable) de destination

`pushPrint(lineNumber, source)`: Ajout d'un objet `AsmPrintLine` à `__lines` permettant d'afficher le contenu d'un registre.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `source` entier correspondant au numéro du registre stockant la valeur à afficher

`pushLabel(lineNumber, label)`: Ajout d'un objet `AsmLabelLine` à `__lines` permettant de gérer un label.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `label` chaine de caractères

`pushJump(lineNumber, cible, operator = None)`: Ajout d'un objet `AsmJumpLine` à `__lines` permettant de gérer un saut.
* `lineNumber` entier correspondant au numéro de la ligne d'origine
* `cible` chaine de caractères correspondant au label à atteindre
* `operator` `None` si saut inconditionnel, chaine de caractères parmi `"<", "<=", ">", ">=", "==", "!="` sinon

`pushHalt()`: Ajout d'un objet `AsmHaltLine` à `__lines` signifiant la fin du code.

### Manipulation de la pile mémoire

`__pushMemory(item)`: Ajout du [`Litteral`](Litteral) ou [`Variable`](Variable) `item` dans la pile mémoire. Les variables sont placées en tête de la pile, les littéraux en queue de la pile.

`__memoryToBinary()` Convertit les éléments de la pile mémoire dans leur version binaire. Les variables donnent une chaîne de 0, les littéraux donnent un entier encodé en complément à 2.

### Conversion

`__str__()`: Renvoie une chaine de caractères comportant le code assembleur et la structure de la pile mémoire
