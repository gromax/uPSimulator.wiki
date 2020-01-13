# Langage Structuré

## Indentations

Le code est indenté comme en python afin de détecter les blocs.

- Il ne devrait y avoir une augmentation de l'indentation qu'après un `:` lié à une structure [if](#branchement-conditionnel) ou [while](#boucle)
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

Une expression `e` peut être:
* une variable: `x`
* un entier: `n`
* une opération arithmétique

   * Somme: `e1 + e2`
   * Différence: `e1 - e2`
   * Produit: `e1 * e2`
   * Division entière: `e1 / e2`
   * Reste de la division entière: `e1 % e2`
   * Opposé: `-e1`
* une opération logique

   * opération de comparaison de deux expressions:
      
      * égalité, inégalité et comparaisons `e1 == e2`, `e1 != e2`, `e1 < e2`, `e1 > e2`, `e1 <= e2`, `e1 >= e2`
      * Et logique `e1 and e2` ou `e1 & e2`
      * Ou logique `e1 or e2`, `e1 | e2`
   * opération portant sur une seule expressions:
      * inverse bit à bit `~ e1`
      * négation logique `not e1` 

## Liste de commandes disponibles

### Affectation:

De la forme 

```python
x=e
```
avec `e` une [expression logique ou arithmetique](#expressions-admissibles)

### Branchement conditionnel

De la forme:

```python
if e :
   c1
elif e2: 
   c2
else:
   c3
```
avec `e1` et `e2` des expressions et `c1`, `c2` `c3` des commandes.

Les branchement `else` et `elif` sont optionnels.

### Boucle

De la forme:

```python
while e :
   c1
```
avec `e` une expression et `c1` une commande.

### Lecture clavier

De la forme 
```python
input()
```
Lit une entrée clavier

### Sortie écran

De la forme 
```python
print(v)
```
avec `v` une chaine de caractère
