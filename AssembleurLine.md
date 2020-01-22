# Classes pour les lignes assembleur

* Chaque item correspond à une ligne de code assembleur.
* Les items sont créés exclusivement par la classe gestionnaire [`AssembleurContainer`](AssembleurContainer) qui génère le code assembleur.
* Chaque item est muni des fonctions permettant de s'afficher en texte (ce qui constitue le texte du programme assembleur) et en binaire (sous forme de chaîne de texte composées de 0 et 1)
* Des cas spécifiques demeurent : par exemple dans une opération LOAD, un [`Litteral`](Litteral) sera considéré comme un item placé dans la zone mémoire des variables. Le Litteral dans une opération standard sera considéré comme un nombre à coder explicitement dans la ligne assembleur

## Classe `AsmLine`
Classe parente
### Attribut `_label`
chaîne de caractère, initialisée à `""`
### `Attribut _lineNumber`
numéro de la ligne d'origine dans le programme. Initialisée à `-1`

### `stringifyOperand(self, operand)`
* `operand`: entier (pour un registre) ou Litteral
Fluidifie l'affichage (notamment ajoute le 'r' devant le numéro de registre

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

## Classe `AsmStdLine(AsmLine)`
Conteneur pour toutes les opérations ordinaires n'impliquant pas une autre ligne (comme le chargement d'une adresse de variable ou l'adresse d'un label)
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, operands)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `operands` : tuple avec les opérandes, la dernière pouvant être un Litteral. Si None, transformé en tuple vide.

## Classe `AsmMemLine(AsmLine)`
Conteneur pour une ligne de type Store ou Load: sauvegarde d'un registre en mémoire ou chargement
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, register, memory)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `register` : entier désignant le registre impliqué
* `memory` : Variable ou Litteral désignant une mémoire

## Classe `AsmInputLine(AsmLine)`
Conteneur pour une ligne de type Input
### `__init__(self, parent, lineNumber, label, opcode, asmCommand, destination)`
* `parent` : objet `AssembleurContainer` parent
* `label` : chaîne de caractère
* `opcode` : chaine de caractère représentant l'opcode
* `asmCommand` : chaine de caractère représentant la commande assembleur
* `destination` : objet Variable désignant une variable en mémoire

## Classe `AsmLitteralLine(AsmLine)`
Conteneur pour un littéral quand il est placé à la suite d'une commande, dans le code.
### `__init__(self, parent, lineNumber, litteral)`
* `parent` : objet `AssembleurContainer` parent
* `lineNumber` : entier, numéro de la ligne d'origine
* `litteral` : Litteral object
