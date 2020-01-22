# Code Assembleur

## Mise en œuvre

La production du code assembleur et du code binaire afférent est assuré par un objet de classe [`AssembleurContainer`](AssembleurContainer) à partir d'une liste représentant le code souhaité sous une forme linéaire (voir [`CompilationManager`](CompilationManager)).

## Instructions par défaut

Le jeu d'instruction Assembleur est défini dans le modèle de processeur retenu (voir [`ProcessorEngine`](ProcessorEngine)). On présente ici succinctement le jeu d'instruction par défaut et le code binaire associé.

[![Assembleur_Tree](media/assembleur_tree.svg)](media/assembleur_tree.svg?sanitize=true)

La case mémoire (et donc la taille du mot binaire correspondant) par défaut est de 16 bits. Le choix des codes binaires associé (OPCODE) a été dicté par la nécessité, pour les instructions manipulant des littéraux, d'avoir un OPCODE le plus petit possible. Le cas le plus défavorable correspond aux opérateurs binaires. Pour les instructions par défaut, le plus grand littéral pouvant être manipuler dans une opération binaire de type `OPCODE REGOUT REGIN LITT` est donc `1023` (`mot - opcode - regOUT - regIN = 10 bits`)



| ASM   | OPCODE  | description                                      |
| ----- | ------- | ------------------------------------------------ |
| HALT  | 00000   | fin de programme                                 |
| JMP   | 00001   | saut                                             |
| BNE   | 0001000 | saut conditionnel: !=                            |
| BEQ   | 0001001 | saut conditionnel: ==                            |
| BLT   | 0001010 | saut conditionnel: <                             |
| BGT   | 0001011 | saut conditionnel: >                             |
| CMP   | 00011   | saut conditionnel                                |
| PRINT | 00100   | affichage écran                                  |
| INPUT | 00101   | lecture clavier                                  |
| LOAD  | 0011    | chargement d'une valeur dans un registre         |
| MOVE  | 01000   | déplacement d'un registre vers autre registre    |
| MOVE  | 01001   | déplacement d'un littéral vers registre          |
| NEG   | 010100  | opération UAL: opposé arithmétique               |
| NOT   | 010101  | opération UAL: négation logique                  |
| NEG   | 010110  | opération UAL avec littéral: opposé logique      |
| NOT   | 010111  | opération UAL avec littéral: négation logique    |
| ADD   | 0110000 | opération UAL: addition                          |
| SUB   | 0110001 | opération UAL: soustraction                      |
| MULT  | 0110010 | opération UAL: multiplication                    |
| DIV   | 0110011 | opération UAL: division                          |
| MOD   | 0110100 | opération UAL: reste                             |
| AND   | 0110101 | opération UAL: et logique                        |
| OR    | 0110110 | opération UAL: ou logique                        |
| XOR   | 0110111 | opération UAL: ou exclusif logique               |
| STORE | 0111    | déplacement d'un registre vers mémoire           |
| ADD   | 1000    | opération UAL avec littéral: addition            |
| SUB   | 1001    | opération UAL avec littéral: soustraction        |
| MULT  | 1010    | opération UAL avec littéral: multiplication      |
| DIV   | 1011    | opération UAL avec littéral: division            |
| MOD   | 1100    | opération UAL avec littéral: reste               |
| AND   | 1101    | opération UAL avec littéral: et logique          |
| OR    | 1110    | opération UAL avec littéral: ou logique          |
| XOR   | 1111    | opération UAL avec littéral: ou exclusif logique |
