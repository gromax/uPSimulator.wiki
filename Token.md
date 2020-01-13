# Identificateurs - Token

Chaque noeud d'une [expression](Expression_Logique_Arithmetique) correspond à l'un des 5 identificateurs disponibles:

* Variable [`class TokenVariable`](TokenVariable)
* Nombre [`class TokenNumber`](TokenNumber)
* Opérateur binaire [`class TokenBinaryOperator`](TokenBinaryOperator)
* Opérateur unaire [`class TokenUnaryOperator`](TokenUnaryOperator)
* Parenthèse [`class TokenParenthesis`](TokenParenthesis)

La classe `class Token` dispose des méthodes `isOperand` et `isOperator` afin de pouvoir discriminer entre opérande et opérateur.
