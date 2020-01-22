# Configuration prédéfinies

La constante `ENGINE_COLLECTION` contient les configurations prédéfinies.
Une configuration prédéfinie est un dictionnaire contenant les clés / valeurs suivantes :
* `"register_bits"` : entier, nombre de bits pour numéroter un registre.
* `"free_ual_output"` : `False / True`, par défaut à `False`. Quand `True`, les opérations de l'unité arithmétique et logique écrivent leur résultat dans le registre choisi. Quand `False`, les opérations de l'unité arithmétique et logique sont écrite dans le registre 0 sans qu'il soit nécessaire de l'indiquer.
* `"bigLitteralIsNextLine"`: `False / True`, par défaut à `False`. S'il existe des opérations permettant d'indiquer une valeur de littéral, et si le littéral est trop grand pour être coder dans l'espace laissé disponible par le codage de la commande... Dans le cas `True`, le littéral est placé à la ligne suivante si bien que l'opération sera exécutée en deux cycles. Dans le cas `False`, le littéral est placé en mémoire comme une donnée et est chargé via une commande de type LOAD.
* `"data_bits"` : entier, nombre de bits d'un mot dans la mémoire programme / données.
* `"commands"` Les commandes suivantes correspondent à des instructions pouvant être exécutées par le processeur. Pour chacune de ces clés, on fournit un dictionnaire contenant les clés `opcode` pour le code binaire identifiant cette instruction, `asm` pour le nom de la commande assembleur
  * `"halt"` : optionnel. Instruction arrêtant l'exécution du programme.
  * `"goto"` : optionnel. Saut inconditionnel. L'opérande est la cible du saut.
  * `"!="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"=="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"<="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"<"` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `">="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `">"` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"cmp"` : optionnel. Comparaison entre deux registres. Met à jour les bits utiles pour les sauts conditionnels.
  * `"print"`: optionnel. L'opérande est un numéro de registre.
  * `"input"`: optionnel. L'opérande est une cible mémoire
  * `"load"` : optionnel. Chargement d'une variable mémoire dans un registre.
  * `"store"`: optionnel. Sauvegarde d'un registre dans un variable mémoire.
  * `"move"` : optionnel. Copie d'un registre dans un autre.
  * `"neg"` : optionnel. Moins unaire.
  * `"~"` : optionnel. Non bitwise.
  * `"+"` : optionnel. Addition.
  * `"-"` : optionnel. Soustraction binaire.
  * `"*"` : optionnel. Multiplication.
  * `"/"` : optionnel. Division entière.
  * `"%"` : optionnel. Modulo.
  * `"&"` : optionnel. Et bitwise.
  * `"|"` : optionnel. Ou bitwise.
  * `"^"` : optionnel. Ou exclusif bitwise.
* `"commands"` : variantes de ces commandes en version acceptant un littéral. Dans ce cas, chaque commande doit de plus contenir un attribut `"opnumber"` qui permet de calculer la place disponible pour le codage du littéral.

# Classe Register

_Simple exploration inutilisée pour l'instant._ Le but de cette classe est de de contrôler les opérandes de types registres dans les opérations et de faciliter leur manipulation (affichage par exemple)

## Méthodes
* Constructeur `__init__(self, index, isUalOnlyOutput)` :
  * `index` : entier, adresse du registre
  * `isUalOnlyOutput` : `True` s'il s'agit de l'unique sortie possible de l'UAL.

* Conversion en string `__str__` :

Produit la chaine `"r"+str(index)`

# Classe ProcessorEngine

Sert d'interface entre la compilation et la configuration du processeur.

## Méthodes
* Constructeur `__init__(self, name = "default")`
  * `name` : string donnant le nom de la configuration prédéfinie. `"default"` par défaut ou si `name` n'a pas une valeur acceptable.
  * En l'absence d'un attribut `"commands"` celui-ci est créé vide.
  * En l'absence d'un attribut `"litteralCommands"` celui-ci est créé vide.

* `__checkAttributes(self)`

Vérifie que la configuration choisie contient bien les attributs nécessaires :
  * `"register_bits"`
  * `"data_bits"`
  * vérifie que toutes les commandes de `"commands"` on bien un attribut `"asm"` et `"opcode"`
  * vérifie que toutes les commandes de `"litteralCommands"` on bien un attribut `"asm"` et `"opcode"` et `"opnumber"`

* `registersNumber(self)`

En fonction de `register_bits`, calcule et retourne le nombre de registres disponibles : `2**register_bits`.

* `ualOutputIsFree(self)`

Retourne `True` si dans la configuration, l'attribut  `"free_ual_output"` est défini et vrai.

* `hasNEG(self)`

Retourne `True` si la configuration contient la commande `"neg"`

* `hasOperator(self, operator)`

Retourne `True` si `operator` est défini dans les commandes de la configuration retenue (version sans littéral)

* `getRegisterList(self)`

Retourne une liste d'objets `Register` avec les index et l'effectif idoines pour la configuration de processeur retenu.

_Pas utilisé pour l'instant_

* `getAsmCommand(self, commandDesc)`

`commandDesc` nom d'une commande _standardisée_ selon la nomenclature retenue pour la configuration définie ci-dessus : `goto` pour un saut, `+` pour une addition...

Retourne la chaîne de caractère correspondant à la commande assembleur de cette commande : clé `"asm"` pour l'item de configuration correspondant à `commandDesc`. Si la commande n'est pas définie, retourne `None`.

* `getOpcode(self, commandDesc)`

`commandDesc` nom d'une commande _standardisée_ selon la nomenclature retenue pour la configuration définie ci-dessus : `goto` pour un saut, `+` pour une addition...

Retourne la chaîne de caractère correspondant à l'opcode binaire de cette commande : clé `"opcode"` pour l'item de configuration correspondant à `commandDesc`. Si la commande n'est pas définie, retourne `None`.

* `getLitteralAsmCommand(self, commandDesc)`

`commandDesc` nom d'une commande _standardisée_ selon la nomenclature retenue pour la configuration définie ci-dessus : `goto` pour un saut, `+` pour une addition...

Retourne la chaîne de caractère correspondant à la commande assembleur, dans sa version acceptant un littéral, de cette commande : clé `"asm"` pour l'item de configuration correspondant à `commandDesc`. Si la commande n'est pas définie, retourne `None`.

* `getLitteralOpcode(self, commandDesc)`

`commandDesc` nom d'une commande _standardisée_ selon la nomenclature retenue pour la configuration définie ci-dessus : `goto` pour un saut, `+` pour une addition...

Retourne la chaîne de caractère correspondant à l'opcode binaire de cette commande, dans sa version littérale : clé `"opcode"` pour l'item de configuration correspondant à `commandDesc`. Si la commande n'est pas définie, retourne `None`.

* `litteralOperatorAvailable(self, operator, litteral)`
  * `operator` : nom d'une opération arithmétique ou logique
  * `litteral` : objet Litteral

Retourne `True` si l'opérateur existe en version littéral dans la configuration choisie et s'il est possible de l'utiliser avec ce littéral en particulier (si le littéral est grand, pourra-t-on le gérer ?)

Dans l'hypothèse ou la commande avec littéral est disponible, on vérifie le nombre de bits disponibles pour coder le littéral directement dans la commande. Si le littéral est trop grand ou négatif, on vérifie s'il est possible, pour cette configuration, de place le littéral à la ligne suivante.

* `bigLitteralIsNextLine(self)`

Retourne `True`si pour la configuration choisie, les grands littéraux sont placés à la suite de la commande.
Si l'attribut correspondant n'existe pas dans la configuration, renvoie `False` par défaut.

* `getLitteralMaxSizeIn(self, commandDesc)`
  * `commandDesc` : chaîne de caractère décrivant un type de commande
  * Pour une commande pouvant accueillir un littéral, calcule le nombre de bits disponibles pour le littéral et détermine la taille de l'entier positif maximum pouvant y prendre place.
  * Dans le cas où on choisit de déplacer un grand littéral à la ligne suivante, le code avec tous les bits à 1 est réservée pour indiquer que le littéral est placé à la ligne suivante. La valeur maximum est donc `2**nbits - 2`.
  * Si on ne déplace pas les grands littéraux en ligne suivante, on peut exploiter le code maximum : `2**nbits - 1`.

* `getComparaisonSymbolsAvailables(self)`

Retourne la liste des opérations de comparaisons disponibles avec cette configuration.
Utile pour arranger l'organisation des conditions et donc des sauts conditionnels.

* `getRegBits(self)`

Fonction getter pour obtenir la valeur de l'attribut `"register_bits"`.

* `getDataBits(self)`

Fonction getter pour obtenit la valeur de l'attribut `"data_bits"`

