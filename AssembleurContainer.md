# Classe `AssembleurContainer`

La classe `AssembleurContainer` permet, à partir d'une liste représentant le code sous une forme linéaire (voir [`CompilationManager`](CompilationManager)), de produire le [code assembleur et binaire associé](Assembleur).

## Attributs

* `__engine`: objet de classe [`ProcessorEngine`](Processeur_virtuel). Définit le modèle de processeur retenu (nombre de registre, gestion de la mémoire, opération de l'UAL,...)
* `__lines`: liste d'objet de classe [`AsmLine`](AssembleurLine)
* `__memoryData`
