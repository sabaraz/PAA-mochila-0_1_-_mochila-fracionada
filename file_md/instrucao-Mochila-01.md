# Mochila 0/1 — códigos para o Python Tutor

Cole cada código em https://pythontutor.com/python-compiler.html (Python 3), clique em **Visualize Execution**, avance até o passo que quiser mostrar (por exemplo, o último) e copie o link gerado em **Generate permanent link**. Depois, envie os 6 links na ordem 0 → 5.

Dados usados em todos os blocos: capacidade de 10 kg e

| Objeto | Peso | Valor | Valor/kg |
|---|---|---|---|
| A | 2 | 12 | 6,0 |
| B | 5 | 25 | 5,0 |
| C | 6 | 27 | 4,5 |
| D | 4 | 16 | 4,0 |

---

## 0 · Regra 0/1 e o limite da escolha por valor/kg

```python
# Objetos em ordem decrescente de valor por kg
objetos = [
    ("A", 2, 12),
    ("B", 5, 25),
    ("C", 6, 27),
    ("D", 4, 16)
]

capacidade_restante = 10
valor_total = 0

for nome, peso, valor in objetos:
    if peso <= capacidade_restante:
        capacidade_restante -= peso
        valor_total += valor
        print(nome, "entra inteiro")
    else:
        print(nome, "fica de fora")

print("Valor total:", valor_total)
```

Saída esperada:

```
A entra inteiro
B entra inteiro
C fica de fora
D fica de fora
Valor total: 37
```

---

## 1 · Estrutura da tabela

```python
objetos = [
    ("A", 2, 12),
    ("B", 5, 25),
    ("C", 6, 27),
    ("D", 4, 16)
]

capacidade = 10
n = len(objetos)

tabela = []
for linha in range(n + 1):
    tabela.append([0] * (capacidade + 1))

print(len(tabela), "linhas")
print(len(tabela[0]), "colunas")
```

Saída esperada:

```
5 linhas
11 colunas
```

---

## 2 · Decisão de uma célula

```python
# Melhores valores usando apenas A, B e C,
# para cada capacidade de 0 a 10 kg
linha_anterior = [0, 0, 12, 12, 12, 25, 27, 37, 39, 39, 39]

nome, peso, valor = ("D", 4, 16)
c = 10

nao_levar = linha_anterior[c]
print("Não levar:", nao_levar)

if peso <= c:
    levar = valor + linha_anterior[c - peso]
    print("Levar:", valor, "+", linha_anterior[c - peso], "=", levar)
    melhor = max(nao_levar, levar)
else:
    melhor = nao_levar

print("Melhor:", melhor)
```

Saída esperada:

```
Não levar: 39
Levar: 16 + 27 = 43
Melhor: 43
```

---

## 3 · Preenchimento da tabela

```python
objetos = [
    ("A", 2, 12),
    ("B", 5, 25),
    ("C", 6, 27),
    ("D", 4, 16)
]

capacidade = 10
n = len(objetos)

tabela = []
for linha in range(n + 1):
    tabela.append([0] * (capacidade + 1))

for i in range(1, n + 1):
    nome, peso, valor = objetos[i - 1]

    for c in range(capacidade + 1):
        nao_levar = tabela[i - 1][c]

        if peso <= c:
            levar = valor + tabela[i - 1][c - peso]
            tabela[i][c] = max(nao_levar, levar)
        else:
            tabela[i][c] = nao_levar

print("Valor máximo:", tabela[n][capacidade])
```

Saída esperada:

```
Valor máximo: 43
```

---

## 4 · Recuperação dos objetos escolhidos

```python
objetos = [
    ("A", 2, 12),
    ("B", 5, 25),
    ("C", 6, 27),
    ("D", 4, 16)
]

capacidade = 10
n = len(objetos)

tabela = []
for linha in range(n + 1):
    tabela.append([0] * (capacidade + 1))

for i in range(1, n + 1):
    nome, peso, valor = objetos[i - 1]

    for c in range(capacidade + 1):
        nao_levar = tabela[i - 1][c]

        if peso <= c:
            levar = valor + tabela[i - 1][c - peso]
            tabela[i][c] = max(nao_levar, levar)
        else:
            tabela[i][c] = nao_levar

selecionados = []
c = capacidade

for i in range(n, 0, -1):
    if tabela[i][c] != tabela[i - 1][c]:
        nome, peso, valor = objetos[i - 1]
        selecionados.append(nome)
        c -= peso

selecionados.reverse()

print("Objetos escolhidos:", selecionados)
print("Valor máximo:", tabela[n][capacidade])
```

Saída esperada:

```
Objetos escolhidos: ['C', 'D']
Valor máximo: 43
```

---

## 5 · Execução integral

```python
def validar_objetos(objetos):
    for nome, peso, valor in objetos:
        if not isinstance(peso, int) or peso <= 0:
            raise ValueError("Peso inválido")
        if valor < 0:
            raise ValueError("Valor inválido")


def calcular_mochila(objetos, capacidade):
    if not isinstance(capacidade, int) or capacidade < 0:
        raise ValueError("Capacidade inválida")

    validar_objetos(objetos)

    n = len(objetos)

    tabela = []
    for linha in range(n + 1):
        tabela.append([0] * (capacidade + 1))

    for i in range(1, n + 1):
        nome, peso, valor = objetos[i - 1]

        for c in range(capacidade + 1):
            nao_levar = tabela[i - 1][c]

            if peso <= c:
                levar = valor + tabela[i - 1][c - peso]
                tabela[i][c] = max(nao_levar, levar)
            else:
                tabela[i][c] = nao_levar

    selecionados = []
    c = capacidade

    for i in range(n, 0, -1):
        if tabela[i][c] != tabela[i - 1][c]:
            nome, peso, valor = objetos[i - 1]
            selecionados.append(nome)
            c -= peso

    selecionados.reverse()

    return tabela[n][capacidade], selecionados


objetos = [
    ("D", 4, 16),
    ("B", 5, 25),
    ("A", 2, 12),
    ("C", 6, 27)
]

valor_maximo, escolhidos = calcular_mochila(objetos, 10)

print("Valor máximo:", valor_maximo)
print("Objetos escolhidos:", escolhidos)
```

Saída esperada:

```
Valor máximo: 43
Objetos escolhidos: ['D', 'C']
```


https://pythontutor.com/visualize.html#code=%23%20Objetos%20em%20ordem%20decrescente%20de%20valor%20por%20kg%0Aobjetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%202,%2012%29,%0A%20%20%20%20%28%22B%22,%205,%2025%29,%0A%20%20%20%20%28%22C%22,%206,%2027%29,%0A%20%20%20%20%28%22D%22,%204,%2016%29%0A%5D%0A%0Acapacidade_restante%20%3D%2010%0Avalor_total%20%3D%200%0A%0Afor%20nome,%20peso,%20valor%20in%20objetos%3A%0A%20%20%20%20if%20peso%20%3C%3D%20capacidade_restante%3A%0A%20%20%20%20%20%20%20%20capacidade_restante%20-%3D%20peso%0A%20%20%20%20%20%20%20%20valor_total%20%2B%3D%20valor%0A%20%20%20%20%20%20%20%20print%28nome,%20%22entra%20inteiro%22%29%0A%20%20%20%20else%3A%0A%20%20%20%20%20%20%20%20print%28nome,%20%22fica%20de%20fora%22%29%0A%0Aprint%28%22Valor%20total%3A%22,%20valor_total%29&curInstr=21&mode=display&origin=opt-frontend.js&py=311
https://pythontutor.com/visualize.html#code=objetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%202,%2012%29,%0A%20%20%20%20%28%22B%22,%205,%2025%29,%0A%20%20%20%20%28%22C%22,%206,%2027%29,%0A%20%20%20%20%28%22D%22,%204,%2016%29%0A%5D%0A%0Acapacidade%20%3D%2010%0An%20%3D%20len%28objetos%29%0A%0Atabela%20%3D%20%5B%5D%0Afor%20linha%20in%20range%28n%20%2B%201%29%3A%0A%20%20%20%20tabela.append%28%5B0%5D%20*%20%28capacidade%20%2B%201%29%29%0A%0Aprint%28len%28tabela%29,%20%22linhas%22%29%0Aprint%28len%28tabela%5B0%5D%29,%20%22colunas%22%29&curInstr=17&mode=display&origin=opt-frontend.js&py=311
https://pythontutor.com/visualize.html#code=%23%20Melhores%20valores%20usando%20apenas%20A,%20B%20e%20C,%0A%23%20para%20cada%20capacidade%20de%200%20a%2010%20kg%0Alinha_anterior%20%3D%20%5B0,%200,%2012,%2012,%2012,%2025,%2027,%2037,%2039,%2039,%2039%5D%0A%0Anome,%20peso,%20valor%20%3D%20%28%22D%22,%204,%2016%29%0Ac%20%3D%2010%0A%0Anao_levar%20%3D%20linha_anterior%5Bc%5D%0Aprint%28%22N%C3%A3o%20levar%3A%22,%20nao_levar%29%0A%0Aif%20peso%20%3C%3D%20c%3A%0A%20%20%20%20levar%20%3D%20valor%20%2B%20linha_anterior%5Bc%20-%20peso%5D%0A%20%20%20%20print%28%22Levar%3A%22,%20valor,%20%22%2B%22,%20linha_anterior%5Bc%20-%20peso%5D,%20%22%3D%22,%20levar%29%0A%20%20%20%20melhor%20%3D%20max%28nao_levar,%20levar%29%0Aelse%3A%0A%20%20%20%20melhor%20%3D%20nao_levar%0A%0Aprint%28%22Melhor%3A%22,%20melhor%29&curInstr=10&mode=display&origin=opt-frontend.js&py=311
https://pythontutor.com/visualize.html#code=objetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%202,%2012%29,%0A%20%20%20%20%28%22B%22,%205,%2025%29,%0A%20%20%20%20%28%22C%22,%206,%2027%29,%0A%20%20%20%20%28%22D%22,%204,%2016%29%0A%5D%0A%0Acapacidade%20%3D%2010%0An%20%3D%20len%28objetos%29%0A%0Atabela%20%3D%20%5B%5D%0Afor%20linha%20in%20range%28n%20%2B%201%29%3A%0A%20%20%20%20tabela.append%28%5B0%5D%20*%20%28capacidade%20%2B%201%29%29%0A%0Afor%20i%20in%20range%281,%20n%20%2B%201%29%3A%0A%20%20%20%20nome,%20peso,%20valor%20%3D%20objetos%5Bi%20-%201%5D%0A%0A%20%20%20%20for%20c%20in%20range%28capacidade%20%2B%201%29%3A%0A%20%20%20%20%20%20%20%20nao_levar%20%3D%20tabela%5Bi%20-%201%5D%5Bc%5D%0A%0A%20%20%20%20%20%20%20%20if%20peso%20%3C%3D%20c%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20levar%20%3D%20valor%20%2B%20tabela%5Bi%20-%201%5D%5Bc%20-%20peso%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20tabela%5Bi%5D%5Bc%5D%20%3D%20max%28nao_levar,%20levar%29%0A%20%20%20%20%20%20%20%20else%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20tabela%5Bi%5D%5Bc%5D%20%3D%20nao_levar%0A%0Aprint%28%22Valor%20m%C3%A1ximo%3A%22,%20tabela%5Bn%5D%5Bcapacidade%5D%29&curInstr=232&mode=display&origin=opt-frontend.js&py=311
https://pythontutor.com/visualize.html#code=objetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%202,%2012%29,%0A%20%20%20%20%28%22B%22,%205,%2025%29,%0A%20%20%20%20%28%22C%22,%206,%2027%29,%0A%20%20%20%20%28%22D%22,%204,%2016%29%0A%5D%0A%0Acapacidade%20%3D%2010%0An%20%3D%20len%28objetos%29%0A%0Atabela%20%3D%20%5B%5D%0Afor%20linha%20in%20range%28n%20%2B%201%29%3A%0A%20%20%20%20tabela.append%28%5B0%5D%20*%20%28capacidade%20%2B%201%29%29%0A%0Afor%20i%20in%20range%281,%20n%20%2B%201%29%3A%0A%20%20%20%20nome,%20peso,%20valor%20%3D%20objetos%5Bi%20-%201%5D%0A%0A%20%20%20%20for%20c%20in%20range%28capacidade%20%2B%201%29%3A%0A%20%20%20%20%20%20%20%20nao_levar%20%3D%20tabela%5Bi%20-%201%5D%5Bc%5D%0A%0A%20%20%20%20%20%20%20%20if%20peso%20%3C%3D%20c%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20levar%20%3D%20valor%20%2B%20tabela%5Bi%20-%201%5D%5Bc%20-%20peso%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20tabela%5Bi%5D%5Bc%5D%20%3D%20max%28nao_levar,%20levar%29%0A%20%20%20%20%20%20%20%20else%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20tabela%5Bi%5D%5Bc%5D%20%3D%20nao_levar%0A%0Aselecionados%20%3D%20%5B%5D%0Ac%20%3D%20capacidade%0A%0Afor%20i%20in%20range%28n,%200,%20-1%29%3A%0A%20%20%20%20if%20tabela%5Bi%5D%5Bc%5D%20!%3D%20tabela%5Bi%20-%201%5D%5Bc%5D%3A%0A%20%20%20%20%20%20%20%20nome,%20peso,%20valor%20%3D%20objetos%5Bi%20-%201%5D%0A%20%20%20%20%20%20%20%20selecionados.append%28nome%29%0A%20%20%20%20%20%20%20%20c%20-%3D%20peso%0A%0Aselecionados.reverse%28%29%0A%0Aprint%28%22Objetos%20escolhidos%3A%22,%20selecionados%29%0Aprint%28%22Valor%20m%C3%A1ximo%3A%22,%20tabela%5Bn%5D%5Bcapacidade%5D%29&curInstr=251&mode=display&origin=opt-frontend.js&py=311
https://pythontutor.com/visualize.html#code=def%20validar_objetos%28objetos%29%3A%0A%20%20%20%20for%20nome,%20peso,%20valor%20in%20objetos%3A%0A%20%20%20%20%20%20%20%20if%20not%20isinstance%28peso,%20int%29%20or%20peso%20%3C%3D%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20raise%20ValueError%28%22Peso%20inv%C3%A1lido%22%29%0A%20%20%20%20%20%20%20%20if%20valor%20%3C%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20raise%20ValueError%28%22Valor%20inv%C3%A1lido%22%29%0A%0A%0Adef%20calcular_mochila%28objetos,%20capacidade%29%3A%0A%20%20%20%20if%20not%20isinstance%28capacidade,%20int%29%20or%20capacidade%20%3C%200%3A%0A%20%20%20%20%20%20%20%20raise%20ValueError%28%22Capacidade%20inv%C3%A1lida%22%29%0A%0A%20%20%20%20validar_objetos%28objetos%29%0A%0A%20%20%20%20n%20%3D%20len%28objetos%29%0A%0A%20%20%20%20tabela%20%3D%20%5B%5D%0A%20%20%20%20for%20linha%20in%20range%28n%20%2B%201%29%3A%0A%20%20%20%20%20%20%20%20tabela.append%28%5B0%5D%20*%20%28capacidade%20%2B%201%29%29%0A%0A%20%20%20%20for%20i%20in%20range%281,%20n%20%2B%201%29%3A%0A%20%20%20%20%20%20%20%20nome,%20peso,%20valor%20%3D%20objetos%5Bi%20-%201%5D%0A%0A%20%20%20%20%20%20%20%20for%20c%20in%20range%28capacidade%20%2B%201%29%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20nao_levar%20%3D%20tabela%5Bi%20-%201%5D%5Bc%5D%0A%0A%20%20%20%20%20%20%20%20%20%20%20%20if%20peso%20%3C%3D%20c%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20levar%20%3D%20valor%20%2B%20tabela%5Bi%20-%201%5D%5Bc%20-%20peso%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20tabela%5Bi%5D%5Bc%5D%20%3D%20max%28nao_levar,%20levar%29%0A%20%20%20%20%20%20%20%20%20%20%20%20else%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20tabela%5Bi%5D%5Bc%5D%20%3D%20nao_levar%0A%0A%20%20%20%20selecionados%20%3D%20%5B%5D%0A%20%20%20%20c%20%3D%20capacidade%0A%0A%20%20%20%20for%20i%20in%20range%28n,%200,%20-1%29%3A%0A%20%20%20%20%20%20%20%20if%20tabela%5Bi%5D%5Bc%5D%20!%3D%20tabela%5Bi%20-%201%5D%5Bc%5D%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20nome,%20peso,%20valor%20%3D%20objetos%5Bi%20-%201%5D%0A%20%20%20%20%20%20%20%20%20%20%20%20selecionados.append%28nome%29%0A%20%20%20%20%20%20%20%20%20%20%20%20c%20-%3D%20peso%0A%0A%20%20%20%20selecionados.reverse%28%29%0A%0A%20%20%20%20return%20tabela%5Bn%5D%5Bcapacidade%5D,%20selecionados%0A%0A%0Aobjetos%20%3D%20%5B%0A%20%20%20%20%28%22D%22,%204,%2016%29,%0A%20%20%20%20%28%22B%22,%205,%2025%29,%0A%20%20%20%20%28%22A%22,%202,%2012%29,%0A%20%20%20%20%28%22C%22,%206,%2027%29%0A%5D%0A%0Avalor_maximo,%20escolhidos%20%3D%20calcular_mochila%28objetos,%2010%29%0A%0Aprint%28%22Valor%20m%C3%A1ximo%3A%22,%20valor_maximo%29%0Aprint%28%22Objetos%20escolhidos%3A%22,%20escolhidos%29&curInstr=273&mode=display&origin=opt-frontend.js&py=311