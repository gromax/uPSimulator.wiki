# Classe `CompilationManager`

Les objets de la classe `CompilationManager` ont pour fonction d'assurer la compilation d'un code décomposé par [`CodeParser`](CodeParser) en un arbre de [`StructureNode`](StructureNode)

## Attributs

* `__linearList`: Liste correspondant à une version linéaire de la structure : `if` et `while` remplacés par des branchements (voir [`StructureNode`](StructureNode#conversion-en-structure-lineaire)), nettoyée des labels et goto inutiles

* `__engine`: objet de classe [`ProcessorEngine`](Processeur_virtuel). Définit le modèle de processeur retenu (nombre de registre, gestion de la mémoire, opération de l'UAL,...)

* `__asm`: Objet de classe [`AssembleurContainer`](AssembleurContainer) contenant le code assembleur et les méthodes associées.

## Méthodes

### Constructeur

`__init__(engine, structureNodeList)` avec:
* `structureNodeList`: Liste d'éléments de type [`StructureNode`](StructureNode)

* `engine`: objet de classe [`ProcessorEngine`](Processeur_virtuel).

### Accesseurs

* `getLinearNodeList()`: Renvoie la liste linéaire de nœuds assembleur.
* `getAsm`: Renvoie `__asm`

### Suppression des labels et goto inutiles

Pour l'ensemble des méthodes ci-après, `linearList` correspond à une liste linéaire de nœuds assembleurs.

* `__compile(structureNodeList)`: prend comme argument une liste d'éléments de type [`StructureNode`](StructureNode). Renvoie la liste linéaire de nœuds nettoyée des labels et goto inutiles

* `__cleanList(linearList)`: Elimine les labels et goto inutiles. Renvoie une liste linéaire de nœuds assembleurs.

* `__delJumpToNextLine(linearList)`: Suppression d'un saut. Pour chaque élément de la liste, si l'élément est un saut ([`JumpNode`](StructureNode#classe-jumpnode)), test si la cible correspond à l'élément suivant. le cas échéant, le saut est inutile et est donc supprimé.

* `__delNotUseLabel(linearList)`: Suppression d'une étiquette non utilisée. Pour chaque élément de la liste, si l'élément est une étiquette ([`LabelNode`](StructureNode#classe-labelnode)), test s'il existe un saut [`JumpNode`](StructureNode#classe-jumpnode) pointant vers l'étiquette. Si ce n'est pas le cas, l'étiquette est inutile et est donc supprimée.

* `__fusionNodeLabel(linearList,Label, labelToDel)`: Suppression d'une étiquette utilisée. Pour chaque élément de la liste, si l'élément correspond à l'étiquette ([`LabelNode`](StructureNode#classe-labelnode)) `labelToDel`, modifie l'ensemble des sauts ([`JumpNode`](StructureNode#classe-jumpnode)) pointant vers l'étiquette `labelToDel` pour les faire pointer vers `Label`. Supprime `labelToDel`.

* `__getLabels(linearList)`: Renvoie un dictionnaire associant à chaque `LabelNode` la liste des `JumpNode` l'ayant pour cible.

* `__getConsecutivesLabel(linearList)`: Renvoie tuple listant des `LabelNode` directement consécutifs associant à chaque `LabelNode` la liste des `JumpNode` l'ayant pour cible.

### Compilation

`__compileASM()`: Pour chaque ligne de code (item de la liste `__linearList`), complète le code assembleur. Ajoute la commande `HALT` à la fin du code compilé.

#### Nœud de structure 

`__pushNodeAsm(node)`: Pour chaque type de nœud [`StructureNode`](StructureNode) possible, complète le code assembleur (voir méthodes push associée à l'objet [`AssembleurContainer`](AssembleurContainer))

#### Expression

`__pushExpressionAsm(lineNumber, expression)`: Lorsque le nœud de structure demande l'évaluation d'une expression, renvoie le registre cible du calcul de l'expression. (voir méthodes associées à [`CompileExpressionManager`](CompileExpressionManager))

