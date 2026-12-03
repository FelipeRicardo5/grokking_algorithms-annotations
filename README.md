# grokking_algorithms-annotations

## 1. Introdução a algoritmos.

O que é um **algoritmo**? 
> "Um algoritmo é um conjunto de instruções que realizam uma tarefa."

O que é um **logaritmo**?
> "Quantas vezes precisamos multiplicar um número por ele mesmo até chegar a determinado resultado"

**Pesquisa binária:**
Tendo uma lista de elementos ordenados (precisam estar ordenados!) para encontrar o número alvo dividimos a lista na metade em cada tentativa.

**e.g:** 100? Alto, 50? Baixo, 75? ...  

* *log₂n = O(log₂n)* 
* Sendo **n** a quantidade de "etapas" no momento.

**EXERCÍCIOS:**
**1.1** *Suponha que você tenha uma lista com 128 nomes e esteja fazendo uma pesquisa binária. Qual seria o número máximo de etapas que você levaria para encontrar o nome desejado?*
Seguindo a lógica das potências, log₂128 == 7 

**1.2** *Suponha que você duplique o tamanho da lista. Qual seria o número máximo de etapas agora?*
De "potência em potência" dobramos o número anterior, ou seja, p7 = 128 logo p8 = 256.

**Tempo linear** 
>"Número máximo de tentativas é igual ao tamanho da lista"


