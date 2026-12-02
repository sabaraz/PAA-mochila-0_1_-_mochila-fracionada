# Problema da Mochila: 0/1 e Fracionária

Material didático de **Projeto e Análise de Algoritmos** (IFMG Ouro Branco) sobre duas versões do problema da mochila: dada uma capacidade máxima e objetos com peso e valor, qual combinação dá o maior valor sem ultrapassar o limite?

**Acesse:** https://sabaraz.github.io/PAA-mochila-0_1_-_mochila-fracionada/

| Versão | Regra | Técnica | Complexidade | Página |
|---|---|---|---|---|
| **Mochila 0/1** | Cada objeto entra inteiro ou fica de fora | Programação dinâmica | Tempo e espaço O(nC) | [Abrir a Mochila 0/1](https://sabaraz.github.io/PAA-mochila-0_1_-_mochila-fracionada/Mochila-01.html) |
| **Mochila Fracionária** | Os objetos podem ser divididos | Estratégia gulosa | Tempo O(n log n), espaço O(n) | [Abrir a Mochila Fracionária](https://sabaraz.github.io/PAA-mochila-0_1_-_mochila-fracionada/Mochila-Fracionaria.html) |

## O que cada página contém

- **O problema**, explicado do zero, com uma demonstração interativa da mochila.
- **Blocos progressivos** com o código Python de cada etapa. Cada bloco tem um link que abre a execução passo a passo no [Python Tutor](https://pythontutor.com/).
- **Complexidade**: introdução à notação Big O, uma demonstração interativa do crescimento de tempo e memória e os trechos do código que justificam cada complexidade.

Na Mochila 0/1, há também a tabela de programação dinâmica preenchida célula por célula, com a comparação entre levar e não levar cada objeto.

## Estrutura do repositório

```
index.html                  página inicial, com os links para as duas versões
Mochila-01.html             Mochila 0/1 (programação dinâmica)
Mochila-Fracionaria.html    Mochila Fracionária (estratégia gulosa)
docs/                       códigos e instruções usados na construção das páginas
.github/workflows/          publicação automática no GitHub Pages
```

## Como usar

- **Online:** abra o [endereço do GitHub Pages](https://sabaraz.github.io/PAA-mochila-0_1_-_mochila-fracionada/).
- **No computador:** baixe o repositório e abra o `index.html` no navegador. Não há dependências nem instalação.

Cada `push` na branch `main` publica o site automaticamente pelo GitHub Actions.
