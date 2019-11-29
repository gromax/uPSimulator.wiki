# Identificateurs - Token

Chaque noeud d'une expression correspond à l'un des 5 identificateurs disponibles:

* Variable `class TokenVariable`
* Nombre `class TokenNumber`
* Opérateur binaire `class TokenBinaryOperator`
* Opérateur unaire `class TokenUnaryOperator`
* Parenthèse `class TokenParenthesis`

La classe `class Token` dispose des méthodes `isOperand` et `isOperator` afin de pouvoir discriminer entre opérande et opérateur.
