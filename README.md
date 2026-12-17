# Autocompletar com Árvore Binária de Busca

A proposta da atiuvidade é desenvolver uma aplicação interativa de 
autocompletar palavras utilizando uma Árvore Binária de Busca,
permitindo armazenar, consultar e remover palavras de diferentes formas.

## Funcionalidades

- Inserir uma palavra;
- Remover uma palavra;
- Remover palavras que contenham determinado prefixo;
- Remover palavras que contenham determinado sufixo;
- Remover palavras que contenham determinado infixo;
- Remover todas as palavras da árvore;
- Consultar uma palavra;
- Listar todas as palavras em ordem alfabética;
- Buscar palavras por prefixo, sufixo ou infixo.

## Como funciona?

As palavras são armazenadas em uma Árvore Binária de Busca,
organizadas de acordo com a ordem lexicográfica. Essa estrutura
permite realizar operações de inserção, remoção e busca, além
de listar as palavras em ordem alfabética.

Por exemplo, considerando as palavras armazenadas:

- casa
- casamento
- cachorro
- carro
- computador
- computação

Ao pesquisar pelo prefixo `comp`, o resultado esperado é:

- computador
- computação

Já uma busca pelo sufixo `ro` retorna:

- cachorro
- carro

## Desafio

O principal desafio da atividade é adaptar a operação tradicional
de busca da ABB para realizar consultas por prefixo.

A ideia é aproveitar a organização da árvore para evitar percorrer
ramos que não possuem palavras compatíveis com o prefixo informado,
tornando a busca mais eficiente.

## Conceitos trabalhados

- Árvore Binária de Busca (ABB);
- Recursividade;
- Inserção, remoção e busca de nós;
- Percurso em ordem;
- Manipulação e comparação de strings;
- Otimização de algoritmos de busca.

## Como clonar o projeto

```bash
git clone https://github.com/gabifpp0/arvore-autocompletar.git
```
