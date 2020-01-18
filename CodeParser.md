# Classe CodeParser

La lecture de code source est assurée par une instance de `CodeParser`.

## Attributs

La classe `CodeParser` a pour attribut:

* `__listingCode`: un arbre d'objets de type [`LineParser`](LineParser)
* `__structuredListeNode` un arbre d'objets de type [`StructureNode`](StructureNode) contenant le code interprété

## Méthodes

### Constructeur

Le constructeur de l'instance `__init__( **options)` prend comme argument:

* soit un nom de fichier `filename = file`
* soit une chaine de caractère contenant un fragment de code `code = fragment`

### `__parseFile(filename)`

Lorsque le code est donné sous forme de fichier, on récupère la chaine de caractère correspondant au code puis on la transmet à [`parseCode`](#parseCode)

### `parseCode(lignesCode)`

Pour chaque ligne de code on construit une instance de [`LineParser`](LineParser).

Si la ligne n'est pas vide, ses informations sont ajoutées à [`__listingCode`](#attributs) 
Afin de permettre de construire la liste ordonnées de nœuds on appelle les méthodes:

* [`__manageElif()`](#__manageElif())
* [`__blocControl()`](#__blocControl())
* [`__buildFinalNodeList()`](#__buildFinalNodeList())
* [`__structureList()`](#__structureList())


### `__manageElif()`

Permet d'analyser `elif` de telle sorte que le code:

```python
if e1 :
    c1
elif e2 :
    c2
else c3
```
est traité comme:

```python
if e1 :
    c1
else :
    if e2 :
        c2
    else :
        c3
```

### `__blocControl()`

Test la présence d'une commande après l'instruction correspondant à une boucle ou un branchement conditionnel et teste l'indentation associée.

Test la présence d'un `if` en amont d'un `else`.

### `__buildFinalNodeList()`

Permet de construire les nœuds et l'arborescence correspondante [`__structuredListeNode`](#attributs) à partir des caractéristiques des objets `LineParser` de [`__listingCode`](#attributs)

### `__structureList()`

Parcours du listing pour ranger les enfants.

### `__recursiveStringifyLine(line, tab)`

Permet le parcours de l'arbre `__listingCode` et renvoie une chaine de caractère avec les différentes caractéristiques de la ligne

### `__str__()`

Permet la conversion d'un objet de type `CodeParser` en chaine de caractère

### Accesseurs `getFinalParse()` et `getFinalStructuredList()`

Permettant l'accès respectivement à [`__listingCode`](#attributs) et [`__structuredListeNode`](#attributs)