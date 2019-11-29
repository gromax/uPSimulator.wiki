# TokenBinaryOperator

Les expressions régulières reconnues sont `"<=|==|>=|!=|[<>+\-*\/%&|]|and|or"`

La classe `TokenBinaryOperator` dispose

* d'un attribut `operator`
* d'une méthode `getOperator` renvoyant la valeur de l'entier associé
* d'une méthode `getPriority` permettant de définir les [priorités entre opérateurs](Expression_Logique_Arithmetique.md)
