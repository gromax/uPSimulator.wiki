# Classe `AssembleurContainer`

## Attributs
* `__engine` : modèle de processeur utilisé
* `__lines` : Liste contenant les items assembleurs, sous forme d'objets `AsmLine`
* `__memoryData` : Liste des objets `Variable` utilisés

## Méthodes
* `__init__(self, engine)`
* `__pushMemory(self, item)`
  * Ajoute un item en mémoire. Si l'item est un Litteral, alors il est transformé en variable initialisée à la valeur du Littéral. La fonction retourne l'objet inserré (ou l'objet déjà existant en mémoire le cas échéant)
  * Les littéraux sont placés avant les variables ordinaires afin de rendre le codage plus lisible.
* `__memoryToBinary(self)`
  * Produit le code binaire correspondant à la partie mémoire.
* `pushStore(self, lineNumber, source, destination)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * Ajoute une instruction de type _STORE_. Si nécessaire, la destination est ajoutée dans les mémoires.
* `pushLoad(self, lineNumber, source, destination)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * Ajoute une instruction de type _LOAD_. Si nécessaire, la source est ajoutée dans les mémoires.
* `pushMove(self, lineNumber, source, destination)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * Ajoute une instruction de type _MOVE_.
  * `source` et `destination` : entiers (registres)
* `pushMoveLitteral(self, lineNumber, source, destination)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * Ajoute une instruction de type _MOVE_.
  * `source` : Litteral. Si la version littéral de _MOVE_ n'est pas disponible ou pas utilisable, se convertit en une istruction _LOAD_.
* `pushUal(self, lineNumber, operator, destination, regOperands, littOperand=None)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * Ajoute une instruction de calcul avec l'unité arithmétique et logique.
  * `regOperands` : tuple éventuellement vide contenant les opérandes registres
  * `littOperand` : éventuelle opérande supplémentaire contenant un littéral
  * Vérifie si destination est nécessaire avec ce modèle le processeur utilisé et si la destination demandée est bien compatible.
* `pushCmp(self, lineNumber, operand1, operand2)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * Ajoute une instruction de type `CMP`. Les opérandes sont des numéros de registre.
* `pushInput(self, lineNumber, destination)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * `destination` : objet Variable
  * Ajoute une instruction de type `INPUT`.
* `pushPrint(self, lineNumber, source)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * `source` : entier représentant un registre
  * Ajoute une instruction de type `PRINT`.
* `pushJump(self, lineNumber, cible, operator = None)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * `cible` : string (label)
  * `operator` choisi dans `"=<"`, `"<="`, `">="`, `">"`, `"=="`, `"!="` ou `None` pour Jump inconditionnel
  * Ajoute une instruction de type `SAUT` de type conditionnel ou inconditionnel. Dans le cas conditionnel, fait normalement suite à une commande _CMP_.
* `pushHalt(self)`
  * Ajoute une instruction de type `HALT`
* `pushLabel(self, lineNumber, label)`
  * `lineNumber`, entier, est le numéro d'origine de la commande dans le programme de départ.
  * `label` : chaîne de caractère
  * Ajoute une ligne AsmLine vide avec seulement un label.
* `getBinary(self)`
  * Produit le code binaire correspondant au programme assembleur complet.
  * On concatène le code correspondant aux instructions avec le code correspondant à la partie mémoire
* `getDecimal(self)`
  * Reprend le code binaire précédent mais en utilsant une représentation décimale.
* `getAsmSize(self)`
  * Calcule le nombre de lignes mémoire occupées par les instructions. Permet de calculer à partir de quelle lignes seront placées les mémoires.
* `getMemAbsPos(self,item)`
  * Renvoie l'adresse d'une mémoire en tenant compte de l'espace occupé par les instructions.
  * Retourne `None` si la variable n'est pas trouvée.
* `__str__(self)`
  * Conversion de l'objet en string.
  * Renvoie le code assembleur.
* `getLineLabel(self, label)`
  * Cherche l'adresse d'un label dans les lignes d'instruction.
  * Tient compte du fait que chaque ligne assembleur ne correspondent pas forcément à une ligne en mémoire.
  * Retourne l'adresse si le label est trouvé, `None` sinon.     
