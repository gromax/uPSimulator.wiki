# Le code structuré
## Lignes de code possibles
* nomVariable = expression logique
* nomVariable = expression arithmétique
* if expression logique:
* else: à conditon qu'il y ait un if auquel le rattacher
* while expression logique
* nom_variable = input()
* print(nom_variable)

## Expression logique



## Expression artihmétique / logique
* Une variable non nulle est considérée comme True
* Identifer si une opération est logique ou arithmétique ou logique
* parser l'expression
* identifier les variables utilisées par le calcul
* Le résultat du calcul est, à la fin du calcul, en sortie de l'accumulateur

## Affectation
x = 3
x = 2*y + 7
* Nom de variable à gauche. Ajoute donc cette variable à liste des variables.
* À droite du =, expression mathématique -> Nécessite un parse
* La détection d'une variable à droite doit l'ajouter à la liste également
* S'il s'agit d'une affectation simple, on peut écrire directement la valeur dans la variable
* S'il s'agit d'un calcul, l'expression produit un résultat dans l'accumulateur avant d'être transférée dans la variable

## while condition:
* Détection du bloc concerné par while
* identification de la chaine faisant la condition
* parse de la condition
* Le while produit un branchement conditionnel

## if condition: else:
* Détection de la présence on non du else
* Détection du bloc instruction concerné par if et par else
* détection de la condition
* parse de la condition
* le if produit un branchement conditionnel

