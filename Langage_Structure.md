# Langage Structuré
## indentations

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

## Lignes de code possibles

* [[Affectation]] : [[Variable|nomVariable]] = [[Expression_Logique_Arithmetique|Expression logique]] ou [[Expression_Logique_Arithmetique|Expression arithmétique]]
* [[if]] expression logique:
* [[if|else]]: à conditon qu'il y ait un if auquel le rattacher
* [[while]] expression logique:
* nom_variable = [[Entrée-Sortie|input]]\()
* [[Entrée-Sortie|print]]\(nom_variable)
