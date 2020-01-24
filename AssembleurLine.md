# Classe `AsmLine`

Objet destiné à créer les lignes du code assembleur. Une ligne assembleur -> un objet `AsmLine`.

* Chaque item correspond à une ligne de code assembleur.
* Les items sont créés exclusivement par la classe gestionnaire [`AssembleurContainer`](AssembleurContainer) qui génère le code assembleur.
* Chaque item est muni des fonctions permettant de s'afficher en texte (ce qui constitue le texte du programme assembleur) et en binaire (sous forme de chaîne de texte composées de 0 et 1)

## Attributs
* `__label` : label de la ligne. Dans l'affichage, est donné à la première tabulation.
* `__lineNumber` : numéro de la ligne dans le programme d'origine
* `__asmCommand` : nom de la commande dans le code assembleur
* `__opcode` : chaîne de caractère représentant le code binaire identifiant la commande
* `__regOperands` : tuple, éventuellement vide. Les items sont des entiers représentant des registres.
* `__specialOperand`: Variable, Litteral, str (pour label) ou None. Certaines instructions recquierent une opérande autre que registre, toujours placée en dernier et dont le codage occupe tout l'espace disponible.

## méthodes
* `__init__(self, parent, lineNumber, label, opcode, asmCommand, regOperands, specialOperand)`

Si `operands` est `None`, est transformé en tuple vide.
* `isEmpty(self)` : renvoie `True` si `opcode` ou `asmCommand` est vide
* `__stringifyRegOperand(self, operand)`
  * `operand`: entier (pour un registre)

Pour la conversion en `str`. Ajoute le 'r' devant le numéro de registre

Destiné à l'affichage en code assembleur

* `__getLastOperandSize(self, wordSize, regSize)`
  * `regSize` : entier, nombre de bits pour les registres
  * `wordSize` : entier, nombre de bits pour l'ensemble du mot de codage

Calcul la taille restant pour le dernier opérande d'une instruction. S'il s'avère que la taille laissée disponible ne convient pas, cela sera détecté au moment de la tentative de codage de l'opérande.

* `__zeroPadding(self, binaryCode, wordSize)` : complète un code binaire par des 0 s'il reste de la place. Erreur si déborde.

* `getBinary(self, wordSize, regSize)`
  * `regSize` : entier, nombre de bits pour les registres
  * `wordSize` : entier, nombre de bits pour l'ensemble du mot de codage

Produit le code binaire correspondant à cette ligne assembleur.
  * code sous forme d'une chaîne de caractères composées de 0 et de 1
  * Si la commande est vide, retourne `""`
  * Si le codage obtenu laisse de la place, on complète avec des 0
  * Erreur s'il n'y a pas assez d'espace pour coder un item contenu dans la commande ou si un item requis est introuvable : variable, label, ou encore si une quantité à coder est négative

* `__str__(self)`

Fonction de conversion en chaîne de caractères.

Permet d'afficher la ligne en code assembleur.

* `__formatBinary(self, item)`
  * `item` : tuple de forme  `(valeur, taille)`, ou :
    * `valeur` : entier positif, valeur à coder
    * `taille` : entier représentant le nombre de bits disponibles

Erreur si `valeur < 0` ou si `taille <= 0` ou si le codage obtenu est trop long. Retourne le codage sous forme binaire et dans un string.

* `getLabel(self)`

Retourne le label de l'objet courant

* `getSizeInMemory(self)`

Suivant les cas, une ligne assembleur n'occupera pas le même espace en mémoire :
  * 0 lignes si l'item assembleur est vide
  * 1 ligne dans le cas normal

Cette fonction permet le calcul de l'occupation mémoire des différents items assembleur ce qui permet de déterminer l'adresse mémoire d'une variable ou d'un label, tous deux utiles pour produire le code binaire.
