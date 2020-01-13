<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=default"></script>

# Langage Structuré

## Indentations

Le code est indenté comme en python afin de détecter les blocs.

- Il ne devrait y avoir une augmentation de l'indentation qu'après un `:` lié à une structure [[if]] ou [[while]]
- Il ne devrait y avoir une diminution de l'indentation que pour revenir à un niveau antérieur en dessous duquel on n'était pas descendu entre temps.

```python
aaaaaaaaaa:
   aaaaaaaaaa
   aaaaaaaaaa
      aaaaaaaaaa # pas valable car pas : avant
      aaaaaaaaaa
   aaaaaaaaaa
aaaaaaaaaa
aaaaaaaaaa:
        aaaaaaaaaa
   aaaaaaaaaa # pas valable. Ce niveau a été atteint avant mais pas dans le même bloc
aaaaaaaaaa
```
## Commentaires

Les commentaires sont repérés par le caractère `#`

## Expressions admissibles

Une expression $e$ peut être:
* une variable \(x\): `e = x`
* un entier \(n\): `e = n`
* une opération arithmétique

   * Somme: \(e_1+e_2\): `e = e1 + e2`
   * Différence: \(e_1-e_2\): `e = e1 - e2`
   * Produit: \(e_1*e_2\): `e = e1 * e2`
   * Division entière: \(e_1/e_2\): `e = e1 / e2`
   * Reste de la division entière: \(e_1%e_2\): `e = e1 % e2`
   * Opposé: \(-e_1\): `e = -e1`
* une opération logique

   * Comparaison de deux expressions `==,`
Expressions arithmétiques admissibles:
* 

## Liste de commandes disponibles

### Affectation:

De la forme `x=e` avec `e` une [expression logique ou arithmetique](#expressions-admissibles)

* [[Affectation]] : [[Variable|nomVariable]] = [[Expression_Logique_Arithmetique|Expression logique]] ou [[Expression_Logique_Arithmetique|Expression arithmétique]]
* [[if]] expression logique:
* [[if|else]]: à conditon qu'il y ait un if auquel le rattacher
* [[while]] expression logique:
* nom_variable = [[Entrée-Sortie|input]]\()
* [[Entrée-Sortie|print]]\(nom_variable)

[[Link-name1|#Header1]]
[Link-name2](#Lignesdecodepossibles)
