# Configuration prédéfinies

La constante `ENGINE_COLLECTION` contient les configurations prédéfinies.
Une configuration prédéfinie est un dictionnaire contenant les clés / valeurs suivantes :
* `register_bits` : entier, nombre de bits pour numéroter un registre.
* `free_ual_output` : `False / True`, par défaut à `False`. Quand `True`, les opérations de l'unité arithmétique et logique écrivent leur résultat dans le registre choisi. Quand `False`, les opérations de l'unité arithmétique et logique sont écrite dans le registre 0 sans qu'il soit nécessaire de l'indiquer.
* `bigLitteralIsNextLine`: `False / True`, par défaut à `False`. S'il existe des opérations permettant d'indiquer une valeur de littéral, et si le littéral est trop grand pour être coder dans l'espace laissé disponible par le codage de la commande... Dans le cas `True`, le littéral est placé à la ligne suivante si bien que l'opération sera exécutée en deux cycles. Dans le cas `False`, le littéral est placé en mémoire comme une donnée et est chargé via une commande de type LOAD.
* `data_bits` : entier, nombre de bits d'un mot dans la mémoire programme / données.
* Les commandes suivantes correspondent à des instructions pouvant être exécutées par le processeur. Pour chacune de ces clés, on fournit un dictionnaire contenant les clés `opcode` pour le code binaire identifiant cette instruction, `asm` pour le nom de la commande assembleur, `opnumber` pour le nombre d'opérande de cette commande.
  * `"halt"` : obligatoire. Instruction arrêtant l'exécution du programme.
  * `"goto"` : obligatoire. Saut inconditionnel. L'opérande est la cible du saut.
  * `"!="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"=="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"<="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"<"` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `">="` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `">"` : optionnel. Saut conditionnel. L'opérande est la cible du saut.
  * `"cmp"` : obligatoire. Comparaison entre deux registres. Met à jour les bits utiles pour les sauts conditionnels.
  * `"print"`: obligatoire. L'opérande est un numéro de registre.
  * `"input"`: obligatoire. L'opérande est une cible mémoire
  * `"load"` : obligatoire. Chargement d'une variable mémoire dans un registre.
  * `"store"`: obligatoire. Sauvegarde d'un registre dans un variable mémoire.
  * `"move"` : obligatoire. Copie d'un registre dans un autre.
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
* Les commandes UAL et move peuvent exister en version littéral. Dans ce cas la clé est suffixé par `"_l"`. Par exemple `"+_l"` est l'addition dont le dernier opérande est donné sous forme d'un littéral écrit explicitement dans le code.

# Classe Register

_Simple exploration inutilisée pour l'instant._ Le but de cette classe est de de contrôler les opérandes de types registres dans les opérations et de faciliter leur manipulation (affichage par exemple)

## Méthodes
### Constructeur
`__init__(self, index, isUalOnlyOutput)` :
- `index` : entier, adresse du registre
- `isUalOnlyOutput` : `True` s'il s'agit de l'unique sortie possible de l'UAL.

### Conversion en string
`__str__` : Produit la chaine `"r"+str(index)`

# Classe ProcessorEngine

Sert d'interface entre la compilation et la configuration du processeur.

## Méthodes
### Constructeur `__init__`




