# Classes pour les lignes assembleur

* Chaque item correspond à une ligne de code assembleur.
* Les items sont créés exclusivement par la classe gestionnaire `AssembleurContainer` qui génère le code assembleur.
* Chaque item est muni des fonctions permettant de s'afficher en texte (ce qui constitue le texte du programme assembleur) et en binaire (sous forme de chaîne de texte composées de 0 et 1)

## Classe `AsmLine`
Classe pour les cas les plus courants
_Seule l'exception AsmLitteralLine demeurre, or cette option devrait disparaître._

### Attributs
* `_label` : chaîne de caractère, initialisée à `""`
* `_lineNumber` : numéro de la ligne d'origine dans le programme. Initialisée à `-1`

### Méthodes
* `__init__(self, parent, lineNumber, label, opcode, asmCommand, operands)`
  * `parent` : objet `AssembleurContainer` parent
  * `label` : chaîne de caractère
  * `opcode` : chaine de caractère représentant l'opcode
  * `asmCommand` : chaine de caractère représentant la commande assembleur
  * `operands` : None (alors transformé en tuple vide) ou tuple avec les opérandes, la dernière pouvant être un Litteral, une Variable ou un string (label)

* `stringifyOperand(self, operand)`
  * `operand`: entier (pour un registre) ou Litteral ou Variable ou string

_Fluidifie l'affichage, notamment ajoute le 'r' devant le numéro de registre_

* `getBinary(self, wordSize, regSize)`
  * `regSize` : entier, nombre de bits pour les registres
  * `wordSize` : entier, nombre de bits pour l'ensemble du mot de codage

_Cette fonction est définie pour toutes les classes enfants. Retourne une chaîne de caractère représentant le code en binaire. Pour cette classe parente, le mot est `00...0`._

* `__str__(self)`

_Fonction de conversion en chaîne de caractères. Renvoie la ligne assembleur._

* `formatBinary(self, wordSize, items)`
  * `wordSize` : entier, nombre de bits que doit contenir le mot
  * `items` : liste de tuples de forme  `(valeur, taille)`, ou :
    * `valeur` entier ou Litteral ou Variable ou string (label)
    * `taille == 0` signifie que l'item peut occuper toute la place laissée disponible
    * sinon l'item doit occuper le nombre de bits donné par `taille`

_Erreur si le code final dépasse le `wordSize` donné_

_Sinon on complète avec des `0`_

_Retourne le code correspondant à la ligne_

* `isEmpty(self)`

_Retourne `True` si l'item à une commande assembleur ou un opcode vide. Cas typique d'une ligne ne servant que pour indiquer un label._

* `getLabel(self)`

_Retourne le label de l'objet courant._

## Classe `AsmLitteralLine(AsmLine)`

_Conteneur pour un littéral quand il est placé à la suite d'une commande, dans le code._

* `__init__(self, parent, lineNumber, litteral)`
  * `parent` : objet `AssembleurContainer` parent
  * `lineNumber` : entier, numéro de la ligne d'origine
  * `litteral` : Litteral object
