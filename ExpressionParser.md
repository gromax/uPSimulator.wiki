# Classe `ExpressionParser`

Les objets de la classe `ExpressionParser` permettent l'interprétation d'une chaine de caractère afin de renvoyer un objet de type [`Expression`].(expression), c'est à dire un arbre dont chaque [nœud](Node) représente un opérateur binaire, un opérateur unaire, une variable ou un littéral.

## Méthodes

### Construction de l'objet `Expression`

`buildExpression(originalExpression)` avec `originalExpression`
une chaine de caractère.

* Teste si la chaine de caractère correspond bien à une [expression logique ou arithmétique](Langage_Structure#expressions-admissibles): [`strIsExpression(expression)`](#test-expression)
* Test l'équilibre des parenthèse: [`testBrackets(expression)`](#test-equilibre-des-parentheses)
* Construit et teste la validité de la liste de [Tokens](Token) associés à l'expression: [`__buildTokensList(expression)`](#construction-et-validite-de-la-liste-de-tokens) et [`__tokensListIsLegal(tokensList)`](#construction-et-validite-de-la-liste-de-tokens)
* Réordonne la liste de [Tokens](Token) en suivant une notation polonaise inverse: [`__buildReversePolishNotation(tokensList)`](#notation-polonaise-inverse)
* Construit l'arbre à partir de la liste de Token en notation polonaise inverse: [`__buildTree(reversePolishTokensList)`](#construction-de-l-arbre)
Renvoie la racine de l'arbre construit.

### Test expression

`strIsExpression(expression)`: prend comme argument une chaine de caractère `expression`.

Renvoie `True` si la la chaine de caractère contient une [expression logique ou arithmétique](Langage_Structure#expressions-admissibles), `False` sinon.

### Test équilibre des parenthèses

`testBrackets(expression)`: prend comme argument une chaine de caractère `expression`.

Renvoir `True` si les nombres de parenthèses ouvrantes et fermantes sont les mêmes, `False` sinon.

### Construction et validité de la liste de Token

#### Construction

`__buildTokensList(expression)`: prend comme argument une chaine de caractère `expression`.

Recherche l'ensemble des expressions régulières admissibles et pour chacune d'entre elles construit le [`Token`](Token) correspondant.

[Consolide](#consolidation-+--) l'interprétation de certains signes `+` ou `-`.

Renvoie une liste de [Tokens](Token).

#### Consolidation +-

Certains + et - peuvent recevoir différentes interprétations: opérateur binaire entre deux expressions (`e1-e2`) ou bien opérateur unaire traduisant l'opposé  (`-e`).

Ne peuvent être modifiés que les premiers tokens d'une expression ou les tokens suivant une parenthèse ouvrante.

`__consolidAddSub(tokensList)`: Prend comme argument une liste de token modifie les tokens associés à `+` et `-` si besoin et renvoie une liste de tokens.

#### Validité
`__tokensListIsLegal(tokensList)`: Prend comme argument une liste de token. Pour chaque token teste si l'enchainement avec le précédent est valide: `isLegal(precedent, courant)`. Renvoie `True` si l'ensemble des successions sont valable, `False` sinon.

`isLegal(precedent, courant)`: Prend comme argument deux tokens. Teste si l'enchainement est admissible pour au sein d'une [expression logique ou arithmétique](Langage_Structure#expressions-admissibles). Renvoie `True` si l'enchainement est admissible, `False` sinon.

### Notation polonaise inverse

`__buildReversePolishNotation(tokensList)`: Prend comme argument une liste de token et renvoie une liste de token réordonnée en respectant la notation polonaise inverse.

Cette notation permet d'éliminer les parenthèses et de construire aisément l'arbre associé à l'expression. 

### Construction de l'arbre

`__buildTree(polishTokensList)` Prend comme argument une liste de `Token` et pour chaque élément de la liste, construit le nœud correspondant. 

Renvoie le nœud racine de l'expression.