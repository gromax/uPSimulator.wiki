# Classes pour les lignes assembleur

## Classe `AsmLine`
Classe parente
### Attribut `_label`
chaîne de caractère, initialisée à `""`
### `Attribut _lineNumber`
numéro de la ligne d'origine dans le programme. Initialisée à `-1`
### `getBinary(self, wordSize, regSize)`
* `regSize` : entier, nombre de bits pour les registres
* `wordSize` : entier, nombre de bits pour l'ensemble du mot de codage
Cette fonction est définie pour toutes les classes enfants. Retourne une chaîne de caractère représentant le code en binaire. Pour cette classe parente, le mot est `00...0`.

### `__str__(self)`
Fonction de conversion en chaîne de caractères.
Pour les classes enfants, renvoie la ligne assembleur.

### `formatBinary(self, wordSize, items)`
* `wordSize` : entier, nombre de bits que doit contenir le mot
* `items` : liste de tuples de forme  `(valeur, taille)`, ou :
  * `valeur` entier ou Litteral
  * `taille == 0` signifie que l'item peut occuper toute la place laissée disponible
  * sinon l'item doit occuper le nombre de bits donné par `taille`
Erreur si le code final dépasse le `wordSize` donné
Sinon on complète avec des `0`
Retourne le code correspondant à la ligne

### `getLabel(self)`
Retourne le label de l'objet courant

## Classe `AsmLabelLine(AsmLine)`
Conteneur pour une ligne contenant seulement un label
### `__init__(self, parent, lineNumber, label)`
* `parent` : objet `AssembleurContainer` parent
* `lineNumber` : entier, numéro de la ligne d'origine
* `label` : chaîne de caractère

## Classe `AsmJumpLine(AsmLine)`
Conteneur pour une ligne contenant un saut
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, cible)`
* `parent` : objet `AssembleurContainer` parent
* `lineNumber` : entier, numéro de la ligne d'origine
* `label` : chaîne de caractère
* `opcode`: chaîne de caractère représentant le code binaire
* `asmCommand` : chaîne de caractère représentant la commande assembleur
* `cible` : chaîne de caractères pour un label

## Classe `AsmCmpLine(AsmLine)`
Conteneur pour une ligne de type comparaison
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, operands)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `operands` : tuple de 2 opérandes

## Classe `AsmUalLine(AsmLine)`
Conteneur pour un calcul UAL
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, destination, operands)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `destination` : entier désignant un registre ou None si pas nécessaire
* `operands` : tuple non vide avec les opérandes, la dernière pouvant être un Litteral

## Classe `AsmMoveLine(AsmLine)`
Conteneur pour une ligne de type move.
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, source, destination)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `source` : entier désignant un registre ou Litteral
* `destination` : entier désignant un registre

## Classe `AsmStoreLine(AsmLine)`
Conteneur pour une ligne de type Store : sauvegarde d'un registre en mémoire.
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, source, destination)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `source` : entier désignant un registre
* `destination` : Variable désignant une mémoire

## Classe `AsmLoadLine(AsmLine)`
Conteneur pour une ligne de type Load : chargement d'une mémoire dans un registre.
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, source, destination)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `source` : objet Variable ou Litteral (alors stocké comme variable)
* `destination` : entier désignant un registre

## Classe `AsmInputLine(AsmLine)`
Conteneur pour une ligne de type Input
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, destination)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `destination` : objet Variable désignant une variable en mémoire

## Classe `AsmPrintLine(AsmLine)`
Conteneur pour une ligne de type Print
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, source)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `source` : entier désignant un registre

## Classe `AsmHaltLine(AsmLine)`
Conteneur pour une ligne de type Halt
### `__init__(self, parent, label, opcode, asmCommand)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur

## Classe `AsmLitteralLine(AsmLine)`
Conteneur pour un littéral quand il est placé à la suite d'une commande, dans le code.
### `__init__(self, parent, lineNumber, litteral)`
* `parent` : objet `AssembleurContainer` parent
* `lineNumber` : entier, numéro de la ligne d'origine
* `litteral` : Litteral object
