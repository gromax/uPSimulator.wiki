# Compilation

A l'issue de l'opération d'[interprétation](Parse) du code, l'objet [`CodeParser`](CodeParser) renvoie une liste structurée de noeuds [`__structuredListeNode`](CodeParser#attributs).

Cette liste structurée est transmise à un objet de type [`CompilationManager`](CompilationManager) qui assure la production du [code assembleur et binaire](Assembleur) compatible avec le modèle de [processeur](Processeur_virtuel) retenu.