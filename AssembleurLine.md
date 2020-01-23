# Classe `AsmLine`

Objet destiné à créer les lignes du code assembleur. Une ligne assembleur -> un objet `AsmLine`.

* Chaque item correspond à une ligne de code assembleur.
* Les items sont créés exclusivement par la classe gestionnaire [`AssembleurContainer`](AssembleurContainer) qui génère le code assembleur.
* Chaque item est muni des fonctions permettant de s'afficher en texte (ce qui constitue le texte du programme assembleur) et en binaire (sous forme de chaîne de texte composées de 0 et 1)

## Attributs
* `_label` : label de la ligne. Dans l'affichage, est donné à la première tabulation.
* `_lineNumber` : numéro de la ligne dans le programme d'origine
* `_asmCommand` : nom de la commande dans le code assembleur
* `_opcode` : chaîne de caractère représentant le code binaire identifiant la commande
* `_operands` : tuple, éventuellement vide. Les items sont des entiers représentant des registres. Le dernier peut contenir : 
  * un entier : pour un registre
  * un objet Litteral
  * un objet Variable
  * un string : représente le label d'une ligne
## méthodes
* `__init__(self, parent, lineNumber, label, opcode, asmCommand, operands)`

Si `operands` est `None`, est transformé en tuple vide.
* `isEmpty(self)` : renvoie `True` si `opcode` ou `asmCommand` est vide
* `stringifyOperand(self, operand)`
  * `operand`: entier (pour un registre) ou Litteral

Fluidifie l'affichage, notamment ajoute le 'r' devant le numéro de registre

Destiné à l'affichage en code assembleur

* `__getLastOperandSize(self, wordSize, regSize)`
  * `regSize` : entier, nombre de bits pour les registres
  * `wordSize` : entier, nombre de bits pour l'ensemble du mot de codage

Calcul la taille restant pour le dernier opérande d'une instruction. Retourne 0 s'il n'y a pas d'opérande. Erreur si la taille est négative.

* `__zeroPadding(self, binaryCode, wordSize)` : complète un code binaire par des 0 s'il reste de la place. Erreur si déborde.

* `getBinary(self, wordSize, regSize)`
  * `regSize` : entier, nombre de bits pour les registres
  * `wordSize` : entier, nombre de bits pour l'ensemble du mot de codage

Produit le code binaire correspondant à cette ligne assembleur.
  * code sous forme d'une chaîne de caractères composées de 0 et de 1
  * Si la commande est vide, retourne `""`
  * Si la commande recquiert de placer un grand littéral sur la ligne suivante, produit une ligne pour la commande et une ligne pour le littéral, concaténé avec `"\n"`

* `__str__(self)`

Fonction de conversion en chaîne de caractères.

Permet d'afficher la ligne en code assembleur.

* `formatBinary(self, wordSize, items)`
  * `wordSize` : entier, nombre de bits que doit contenir le mot
  * `items` : liste de tuples de forme  `(valeur, taille)`, ou :
    * `valeur` entier (pour registre) ou Litteral ou Variable ou string (pour label)
    * L'item doit occuper le nombre de bits donné par `taille`

Erreur si le code final dépasse le `wordSize` donné

Sinon on complète avec des `0`

Retourne le code correspondant à la ligne

* `getLabel(self)`

Retourne le label de l'objet courant

* `getSizeInMemory(self, wordSize, regSize, bigLitteralNext)`

Suivant les cas, une ligne assembleur n'occupera pas le même espace en mémoire :
  * 0 lignes si l'item assembleur est vide
  * 1 ligne dans le cas normal
  * 2 lignes dans le cas où on a dû placer un littéral à la ligne suivante

Arguments de la fonction :
  * `wordSize` : entier, taille d'un mot en mémoire
  * `regSize` : taille d'un registre en mémoire
  * `bigLitteralNext` : indique si un littéral grand devrait être placé en ligne suivante

Toutes ces informations servent surtout à réagir pour le cas d'une instruction avec littéral.

Cette fonction permet le calcul de l'occupation mémoire des différents items assembleur ce qui permet de déterminer l'adresse mémoire d'une variable ou d'un label, tous deux utiles pour produire le code binaire.
