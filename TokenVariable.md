# TokenVariable

Les expressions régulières reconnues sont `"[a-zA-Z_][a-zA-Z_0-9]*"`

La classe `TokenVariable` dispose

* d'une méthode `test` permettant d'exclure les mots `and`, `or` et `not`
* d'une méthode `getValue` renvoyant la valeur de l'entier associé
