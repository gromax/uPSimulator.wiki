# Classe `Token`

Les objets de classe `Token` correspondent à l'ensemble des éléments constituant une expression arithmétique ou logique. Les classes héritées des `Token` sont:

* [`TokenBinaryOperator`](#classe-`TokenBinaryOperator`)
* [`TokenUnaryOperator`](#classe-`TokenUnaryOperator`)
* [`TokenVariable`](#classe-`TokenVariable`)
* [`TokenNumber`](#classe-`TokenNumber`)
* [`TokenParenthesis`](#classe-`TokenParenthesis`)

## Attribut

Chaque `Token` est associé à une expression de type [`Expression`](Expression)
 
## Méthode

### Test syntaxe

`test(expr)` Cette méthode de classe teste si une chaine de caractère correspond à une expression régulière liée au type d'élément:

* [`TokenBinaryOperator`](#classe-`TokenBinaryOperator`): =|==|>=|!=|[\^<>+\-*\/%&|]|and|or
* [`TokenUnaryOperator`](#classe-`TokenUnaryOperator`): ~|not
* [`TokenVariable`](#classe-`TokenVariable`) [a-zA-Z][a-zA-Z_0-9]*
* [`TokenNumber`](#classe-`TokenNumber`) [0-9]+
* [`TokenParenthesis`](#classe-`TokenParenthesis`) (|)

### Test opérateur ou opérande:

`isOperand()` renvoie `True` si l'objet est de type `TokenVariable` ou `TokenNumber`, `False` sinon

`isOperator()` renvoie `True` si l'objet est de type `TokenBinaryOperator` ou `TokenUnaryOperator`, `False` sinon

# Classe `TokenBinaryOperator`

Les objets de classe `TokenBinaryOperator` correspondent à l'ensemble des opérateurs binaires dans des [expressions logiques ou arithmétiques](Langage_Structure#expressions-admissibles).

## Attribut

`__operator` correspond à la chaine de caractère représantant l'opérateur: `=|==|>=|!=|[\^<>+\-*\/%&|]|and|or±|`


## Méthode

### Accesseur
`getOperator()` renvoie la la chaine de caractère représantant l'opérateur

### Priorité
`getPriority` associe une priorité à l'opérateur suivant les règles usuelles

| Opérateur                    | Priorité |
| ---------------------------- | -------- |
| `or`                         | 1        |
| `and`                        | 3        |
| `<=`,`==`,`>=`,`!=`, `>`,`<` | 4        |
| `+`,`-`                      | 5        |
| `|`                          | 6        |
| `*`,`/`,`&`,`^`              | 7        |
| `%`                          | 8        |

### Conversion en nœud

`toNode(operandsList)` Renvoie le nœud (instance de [`BinaryNode`](Node#binarynode)) de l'arbre représentant l'expression

Message d'erreur si le nombre d'opérande est insuffisant.

# Classe `TokenUnaryOperator`

Les objets de classe `TokenUnaryOperator` correspondent à l'ensemble des opérateurs unaires dans des [expressions logiques ou arithmétiques](Langage_Structure#expressions-admissibles).

## Attribut

`__operator` correspond à la chaine de caractère représantant l'opérateur: `~|not`


## Méthode

### Accesseur
`getOperator()` renvoie la la chaine de caractère représantant l'opérateur

### Priorité
`getPriority` associe une priorité à l'opérateur suivant les règles usuelles

| Opérateur                    | Priorité |
| ---------------------------- | -------- |
| `not`                        | 2        |
| `~`                          | 6        |

### Conversion en nœud

`toNode(operandsList)` Renvoie le nœud (instance de [`UnaryNode`](Node#UnaryNode)) de l'arbre représentant l'expression

Message d'erreur si le nombre d'opérande est insuffisant.

# Classe `TokenVariable`

Les objets de classe `TokenVariable` correspondent aux variables dans les [expressions logiques ou arithmétiques](Langage_Structure#expressions-admissibles).

## Méthode

### Test

`test(expression)` Pour rejeter les noms de variable and, or not.

### Accesseur
`getValue()` renvoie l'expression associée à la variable

### Conversion en nœud

`toNode()` Renvoie le nœud (instance de [`ValueNode`](Node#valuenode)) de l'arbre représentant l'expression

# Classe `TokenNumber`

Les objets de classe `TokenVariable` correspondent aux entiers dans les [expressions logiques ou arithmétiques](Langage_Structure#expressions-admissibles).

## Méthode

### Accesseur
`getValue()` renvoie la valeur associée à la variable

### Conversion en nœud

`toNode()` Renvoie le nœud (instance de [`ValueNode`](Node#valuenode)) de l'arbre représentant la valeur.

# Classe `TokenParenthesis`

Les objets de la classe `TokenParenthesis` correspondent aux parenthèses de l'expression dans les [expressions logiques ou arithmétiques](Langage_Structure#expressions-admissibles).

## Méthode

### Test parenthèse ouvrante

`isOpening()` renvoie `True` si la parenthèse est ouvrante.
