# Affectation

*Exemples*
```python
x = 3
x = 2*y + 7
x = y & 128 | 45
```

## Opérateurs

- Arithmétiques : +*-/%

*À noter que la division est la division entière*

- Logiques : &|~
- Parenthèses

## Expression

Possibilité d'expression régulière

^[a-zA-Z_][a-zA-Z_0-9]*\s*=\s*(([a-zA-Z_][a-zA-Z_0-9]*|[\+\-*\/%&|~()]|and|or|not|<=|>=|<|>|==|[0-9]+|\s*)\s*)+$

- Détecte la présence d'une variable à gauche
- Détecte le = avec éventuellement des espaces autour
- Détecte l'expression avec tous les items possibles

L'expression doit-être analysée pour vérifier son intégrité et pour être ensuite transformée en assembleur
