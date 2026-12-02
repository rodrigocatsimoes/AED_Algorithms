# AED_Algorithms

Projeto final da unidade curricular **Algoritmos e Estruturas de Dados (AED)**, em C. O trabalho foi entregue em duas fases e simula uma escavação arqueológica, com equipas de arqueólogos a procurar tesouros num terreno dividido em talhões.

## Ferramentas utilizadas

- Linguagem **C**, com gestão dinâmica de memória (`malloc` e `free`).
- Tipos abstratos de dados (TAD) com interface em ficheiros `.h` e implementação em `.c`.
- Testes automáticos por ficheiros de entrada e saída (`testXXin.txt` e `testXXout.txt`) em `testesFase1` e `testesFase2`.

## O que foi feito

O programa lê a dimensão do terreno, o valor do tesouro de cada talhão e as equipas registadas (`teams.txt`), e depois interpreta comandos: `riqueza`, `terreno`, `estrela`, `escavacao`, `reforco`, `equipa` e `sair`.

Os TAD implementados foram:

- **Terreno** e **talhão**, que guardam a matriz de tesouros e o estado de cada talhão.
- **Equipa** e **arqueólogo**, com a sequência de arqueólogos de cada equipa.
- **Sequência**, em lista ligada, e **iterador** para percorrer coleções.
- **Dicionário** para consultar as equipas por número e por nome, com dois tipos de chave (inteira e string).
- **Tuplo** (par chave e elemento) e **nó simples**, usados como base dos dicionários.

### Fase 1 (`fase1`)

O dicionário é ordenado e implementado sobre um vetor (`dicOrdVector.c`).

### Fase 2 (`fase2`)

O dicionário passa a ser uma tabela de dispersão com listas ligadas (`dicTabDis.c`), com tamanho primo, o que melhora o tempo de acesso às equipas.

## Como compilar e executar

```
gcc *.c -o finalAED
./finalAED < testesFase2/test01in.txt
```

A saída pode ser comparada com o ficheiro `test01out.txt` correspondente.

## Notas

As pastas incluem executáveis (`finalAED.exe`) e arquivos `.zip` com cópias do código, que normalmente não se versionam.
