# Mochila Fracionária

Roteiro de apresentação para Projeto e Análise de Algoritmos · IFMG Ouro Branco

## Índice

- [Módulo 0 · Controle inicial da capacidade](#modulo-0)
- [Módulo 1 · Listas, tuplas e dados de entrada](#modulo-1)
- [Módulo 2 · Prioridade e ordenação](#modulo-2)
- [Módulo 3 · Seleção integral ou fracionada](#modulo-3)
- [Módulo 4 · Repetição e capacidade restante](#modulo-4)
- [Módulo 5 · Valor proporcional e acumulação](#modulo-5)
- [Módulo 6 · Validação e exceções](#modulo-6)
- [Módulo 7 · Organização em funções](#modulo-7)
- [Módulo 8 · Execução integral](#modulo-8)
- [Módulo 9 · Roteiro final e complexidade](#modulo-9)

<a id="modulo-0"></a>

## Módulo 0 — Controle inicial da capacidade

Acompanhe as variáveis que controlam o espaço disponível.

[Abrir Módulo 0 no Python Tutor](<https://pythontutor.com/visualize.html#code=%0Acapacidade_mochila%20%3D%2015%0Apeso_objeto%20%3D%206%0A%0Apeso_selecionado%20%3D%20min%28peso_objeto,%20capacidade_mochila%29%0A%0Acapacidade_restante%20%3D%20capacidade_mochila%20-%20peso_selecionado&curInstr=0&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste primeiro módulo, demonstramos como o programa começa a controlar o espaço disponível na mochila. Definimos uma capacidade inicial de 15 kg e um objeto de 6 kg. A função `min()` determina quanto desse objeto pode ser selecionado sem ultrapassar o limite. Em seguida, calculamos a capacidade restante, obtendo 9 kg. Essa operação será reutilizada quando o algoritmo começar a processar múltiplos objetos.

### Operações e demonstração

`min(6, 15)` seleciona 6 kg. A subtração deixa 9 kg disponíveis.

### Transição

Com a capacidade sob controle, represente vários objetos em uma lista.

<details>
<summary>Código original do link</summary>

```python

capacidade_mochila = 15
peso_objeto = 6

peso_selecionado = min(peso_objeto, capacidade_mochila)

capacidade_restante = capacidade_mochila - peso_selecionado
```

</details>

<a id="modulo-1"></a>

## Módulo 1 — Listas, tuplas e dados de entrada

Identifique a estrutura da entrada.

[Abrir Módulo 1 no Python Tutor](<https://pythontutor.com/visualize.html#code=objetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%2010,%2060%29,%0A%20%20%20%20%28%22B%22,%2020,%20100%29,%0A%20%20%20%20%28%22C%22,%2030,%20120%29%0A%20%20%20%20%5D%0A%20%20%20%20%0Acapacidade_mochila%20%3D%2050%0A%20%20%20%20%0Aprint%28objetos%29&curInstr=0&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Inicialmente, representamos os objetos por uma lista de tuplas. Cada tupla contém três informações: identificação, peso e valor. A variável `capacidade_mochila` define o limite de peso disponível, inicialmente 50 kg. Nesse momento, o programa apenas organiza os dados de entrada, sem realizar qualquer seleção. A instrução `print()` permite verificar a estrutura armazenada.

### Operações e demonstração

Cada tupla guarda `(nome, peso, valor)`. A lista reúne as tuplas, a atribuição define 50 kg e `print()` exibe os objetos.

### Transição

Com peso e valor disponíveis, já podemos calcular a prioridade de cada objeto.

<details>
<summary>Código original do link</summary>

```python
objetos = [
    ("A", 10, 60),
    ("B", 20, 100),
    ("C", 30, 120)
    ]
    
capacidade_mochila = 50
    
print(objetos)
```

</details>

<a id="modulo-2"></a>

## Módulo 2 — Prioridade e ordenação

Ordene os objetos pelo valor por quilograma.

[Abrir Módulo 2 no Python Tutor](<https://pythontutor.com/visualize.html#code=objetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%2010,%2060%29,%0A%20%20%20%20%28%22B%22,%2020,%20100%29,%0A%20%20%20%20%28%22C%22,%2030,%20120%29%0A%5D%0A%0Aobjetos_ordenados%20%3D%20sorted%28%0A%20%20%20%20objetos,%0A%20%20%20%20key%3Dlambda%20objeto%3A%20objeto%5B2%5D%20/%20objeto%5B1%5D,%0A%20%20%20%20reverse%3DTrue%0A%29%0A%0Aprint%28objetos_ordenados%29%0A&curInstr=0&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste módulo, organizamos os objetos conforme sua relação entre valor e peso. Utilizamos `sorted()` para ordenar a lista e `key=lambda` para estabelecer o critério de comparação, dividindo o valor pelo peso de cada objeto. O parâmetro `reverse=True` determina a ordem decrescente, priorizando os objetos que oferecem maior valor por quilograma. Essa organização é fundamental para a estratégia gulosa da Mochila Fracionária, pois determina a ordem em que os objetos serão considerados.

### Operações e demonstração

`sorted()` cria outra lista. `key=lambda` calcula `objeto[2] / objeto[1]` e `reverse=True` coloca as maiores razões primeiro. A, B e C rendem R$ 6, R$ 5 e R$ 4 por kg. Aqui a ordem original já coincide com a ordem calculada.

### Transição

Com a ordem definida, determine quanto do primeiro objeto cabe.

<details>
<summary>Código original do link</summary>

```python
objetos = [
    ("A", 10, 60),
    ("B", 20, 100),
    ("C", 30, 120)
]

objetos_ordenados = sorted(
    objetos,
    key=lambda objeto: objeto[2] / objeto[1],
    reverse=True
)

print(objetos_ordenados)
```

</details>

<a id="modulo-3"></a>

## Módulo 3 — Seleção integral ou fracionada

Mostre a decisão para um único objeto.

[Abrir Módulo 3 no Python Tutor](<https://pythontutor.com/visualize.html#code=peso_objeto%20%3D%2012%0Acapacidade_restante%20%3D%208%0A%0Aif%20peso_objeto%20%3C%3D%20capacidade_restante%3A%0A%20%20%20%20peso_selecionado%20%3D%20peso_objeto%0Aelse%3A%0A%20%20%20%20peso_selecionado%20%3D%20capacidade_restante%0A%0Afracao_selecionada%20%3D%20peso_selecionado%20/%20peso_objeto%0A%0Aprint%28%22Peso%20selecionado%3A%22,%20peso_selecionado%29%0Aprint%28%22Fra%C3%A7%C3%A3o%20selecionada%3A%22,%20fracao_selecionada%29%0A%0A&curInstr=7&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Após estabelecer a prioridade dos objetos, o algoritmo precisa determinar quanto de cada um poderá ser colocado na mochila. Para isso, compara o peso do objeto com a capacidade restante. Se o objeto couber inteiro, selecionamos todo seu peso. Caso contrário, utilizamos apenas a quantidade que ainda cabe. Em seguida, calculamos a fração correspondente ao peso selecionado. Essa possibilidade de dividir os objetos é a principal característica da Mochila Fracionária.

### Operações e demonstração

`if/else` compara peso e espaço. Dos 12 kg disponíveis, cabem 8 kg. A divisão `8 / 12` dá aproximadamente 0,6667. Em Python, o resultado é um `float` com precisão finita.

### Transição

Repita essa decisão para vários objetos e atualize o espaço após cada escolha.

<details>
<summary>Código original do link</summary>

```python
peso_objeto = 12
capacidade_restante = 8

if peso_objeto <= capacidade_restante:
    peso_selecionado = peso_objeto
else:
    peso_selecionado = capacidade_restante

fracao_selecionada = peso_selecionado / peso_objeto

print("Peso selecionado:", peso_selecionado)
print("Fração selecionada:", fracao_selecionada)

```

</details>

<a id="modulo-4"></a>

## Módulo 4 — Repetição e capacidade restante

Acompanhe o espaço disponível de uma iteração para outra.

[Abrir Módulo 4 no Python Tutor](<https://pythontutor.com/visualize.html#code=%23%20Pesos%20previamente%20organizados%20por%20prioridade%0Apesos_ordenados%20%3D%20%5B6,%2012,%204%5D%0A%0Acapacidade_restante%20%3D%2015%0A%0Afor%20peso_objeto%20in%20pesos_ordenados%3A%0A%0A%20%20%20%20if%20capacidade_restante%20%3D%3D%200%3A%0A%20%20%20%20%20%20%20%20break%0A%0A%20%20%20%20peso_selecionado%20%3D%20min%28%0A%20%20%20%20%20%20%20%20peso_objeto,%0A%20%20%20%20%20%20%20%20capacidade_restante%0A%20%20%20%20%29%0A%0A%20%20%20%20capacidade_restante%20-%3D%20peso_selecionado%0A%0A%20%20%20%20print%28%22Objeto%3A%22,%20peso_objeto%29%0A%20%20%20%20print%28%22Selecionado%3A%22,%20peso_selecionado%29%0A%20%20%20%20print%28%22Restante%3A%22,%20capacidade_restante%29%0A&curInstr=25&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste módulo, introduzimos o laço `for` para percorrer automaticamente os objetos disponíveis. Antes de cada seleção, o programa verifica se ainda existe capacidade na mochila. Caso esteja cheia, o `break` interrompe o processamento. Enquanto houver espaço, a função `min()` determina quanto do objeto pode ser selecionado, e essa quantidade é subtraída da capacidade restante. Dessa forma, cada nova seleção considera o espaço atualizado pela operação anterior.

### Operações e demonstração

O `for` percorre pesos já organizados por prioridade. `min()` escolhe 6 kg e depois 9 kg. A capacidade passa de 15 para 9 e então para 0 kg. O `break` acontece no início da terceira iteração, antes de selecionar o objeto de 4 kg.

### Transição

Ao peso selecionado, some o valor correspondente de cada escolha.

<details>
<summary>Código original do link</summary>

```python
# Pesos previamente organizados por prioridade
pesos_ordenados = [6, 12, 4]

capacidade_restante = 15

for peso_objeto in pesos_ordenados:

    if capacidade_restante == 0:
        break

    peso_selecionado = min(
        peso_objeto,
        capacidade_restante
    )

    capacidade_restante -= peso_selecionado

    print("Objeto:", peso_objeto)
    print("Selecionado:", peso_selecionado)
    print("Restante:", capacidade_restante)
```

</details>

<a id="modulo-5"></a>

## Módulo 5 — Valor proporcional e acumulação

Acompanhe juntos o valor acumulado e a capacidade restante.

[Abrir Módulo 5 no Python Tutor](<https://pythontutor.com/visualize.html#code=objetos_ordenados%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%2010,%2060%29,%0A%20%20%20%20%28%22B%22,%2020,%20100%29,%0A%20%20%20%20%28%22C%22,%2030,%20120%29%0A%5D%0A%0Acapacidade_restante%20%3D%2050%0Avalor_total%20%3D%200%0A%0Afor%20nome,%20peso,%20valor%20in%20objetos_ordenados%3A%0A%0A%20%20%20%20if%20capacidade_restante%20%3D%3D%200%3A%0A%20%20%20%20%20%20%20%20break%0A%0A%20%20%20%20peso_selecionado%20%3D%20min%28peso,%20capacidade_restante%29%0A%0A%20%20%20%20valor_por_kg%20%3D%20valor%20/%20peso%0A%20%20%20%20valor_obtido%20%3D%20peso_selecionado%20*%20valor_por_kg%0A%20%20%20%20valor_total%20%2B%3D%20valor_obtido%0A%0A%20%20%20%20capacidade_restante%20-%3D%20peso_selecionado%0A%0A%20%20%20%20print%28nome,%20peso_selecionado,%20valor_obtido%29%0A%0Aprint%28%22Valor%20total%3A%22,%20valor_total%29%0A&curInstr=29&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste módulo, além de controlar o peso selecionado, calculamos o valor que cada objeto acrescenta à mochila. Primeiro, dividimos o valor original pelo peso para obter o valor por quilograma. Depois, multiplicamos esse resultado pelo peso efetivamente selecionado, permitindo calcular o valor proporcional de objetos fracionados. A variável `valor_total` acumula os valores obtidos a cada iteração, representando o resultado da mochila até aquele momento.

### Operações e demonstração

Calcule `valor / peso` e multiplique pelo peso selecionado. `+=` soma o valor obtido e `-=` desconta o peso. Entram 10 kg de A, 20 de B e 20 de C. O valor passa por R$ 60, R$ 160 e R$ 240.

### Transição

Antes de dividir pelo peso, verifique se os dados permitem o cálculo.

<details>
<summary>Código original do link</summary>

```python
objetos_ordenados = [
    ("A", 10, 60),
    ("B", 20, 100),
    ("C", 30, 120)
]

capacidade_restante = 50
valor_total = 0

for nome, peso, valor in objetos_ordenados:

    if capacidade_restante == 0:
        break

    peso_selecionado = min(peso, capacidade_restante)

    valor_por_kg = valor / peso
    valor_obtido = peso_selecionado * valor_por_kg
    valor_total += valor_obtido

    capacidade_restante -= peso_selecionado

    print(nome, peso_selecionado, valor_obtido)

print("Valor total:", valor_total)
```

</details>

<a id="modulo-6"></a>

## Módulo 6 — Validação e exceções

Mostre como o algoritmo reage a uma entrada inválida.

[Abrir Módulo 6 no Python Tutor](<https://pythontutor.com/visualize.html#code=objetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%2010,%2060%29,%0A%20%20%20%20%28%22B%22,%200,%20100%29,%0A%20%20%20%20%28%22C%22,%2030,%20120%29%0A%5D%0A%0Acapacidade_mochila%20%3D%2050%0A%0Aif%20capacidade_mochila%20%3C%200%3A%0A%20%20%20%20raise%20ValueError%28%22Capacidade%20inv%C3%A1lida%22%29%0A%0Afor%20nome,%20peso,%20valor%20in%20objetos%3A%0A%0A%20%20%20%20if%20peso%20%3C%3D%200%3A%0A%20%20%20%20%20%20%20%20raise%20ValueError%28%0A%20%20%20%20%20%20%20%20%20%20%20%20f%22Peso%20inv%C3%A1lido%20no%20objeto%20%7Bnome%7D%22%0A%20%20%20%20%20%20%20%20%29%0A%0A%20%20%20%20if%20valor%20%3C%200%3A%0A%20%20%20%20%20%20%20%20raise%20ValueError%28%0A%20%20%20%20%20%20%20%20%20%20%20%20f%22Valor%20inv%C3%A1lido%20no%20objeto%20%7Bnome%7D%22%0A%20%20%20%20%20%20%20%20%29%0A%0Aprint%28%22Todos%20os%20dados%20s%C3%A3o%20v%C3%A1lidos%22%29%0A&curInstr=11&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste módulo, verificamos se os dados fornecidos respeitam as condições necessárias para executar a Mochila Fracionária. Primeiro, conferimos se a capacidade da mochila não é negativa. Depois, percorremos os objetos para verificar se todos possuem peso positivo e valor não negativo. Caso alguma condição seja violada, `raise ValueError` sinaliza uma entrada inválida e interrompe a execução normal. Essa validação precisa acontecer antes da ordenação, pois o cálculo do valor por quilograma exige uma divisão pelo peso, que não pode ser zero.

### Operações e demonstração

A capacidade deve ser maior ou igual a zero, o peso deve ser positivo e o valor deve ser maior ou igual a zero. No exemplo, B pesa zero. `raise ValueError` interrompe a execução com `Peso inválido no objeto B`.

### Transição

Reúna a validação e o cálculo em funções com responsabilidades distintas.

<details>
<summary>Código original do link</summary>

```python
objetos = [
    ("A", 10, 60),
    ("B", 0, 100),
    ("C", 30, 120)
]

capacidade_mochila = 50

if capacidade_mochila < 0:
    raise ValueError("Capacidade inválida")

for nome, peso, valor in objetos:

    if peso <= 0:
        raise ValueError(
            f"Peso inválido no objeto {nome}"
        )

    if valor < 0:
        raise ValueError(
            f"Valor inválido no objeto {nome}"
        )

print("Todos os dados são válidos")
```

</details>

<a id="modulo-7"></a>

## Módulo 7 — Organização em funções

Acompanhe as chamadas e o retorno das funções.

[Abrir Módulo 7 no Python Tutor](<https://pythontutor.com/visualize.html#code=def%20validar_objetos%28objetos%29%3A%0A%20%20%20%20for%20nome,%20peso,%20valor%20in%20objetos%3A%0A%20%20%20%20%20%20%20%20if%20peso%20%3C%3D%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20raise%20ValueError%28%22Peso%20inv%C3%A1lido%22%29%0A%20%20%20%20%20%20%20%20if%20valor%20%3C%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20raise%20ValueError%28%22Valor%20inv%C3%A1lido%22%29%0A%0A%0Adef%20calcular_mochila%28objetos,%20capacidade%29%3A%0A%20%20%20%20if%20capacidade%20%3C%200%3A%0A%20%20%20%20%20%20%20%20raise%20ValueError%28%22Capacidade%20inv%C3%A1lida%22%29%0A%0A%20%20%20%20validar_objetos%28objetos%29%0A%0A%20%20%20%20ordenados%20%3D%20sorted%28%0A%20%20%20%20%20%20%20%20objetos,%0A%20%20%20%20%20%20%20%20key%3Dlambda%20objeto%3A%20objeto%5B2%5D%20/%20objeto%5B1%5D,%0A%20%20%20%20%20%20%20%20reverse%3DTrue%0A%20%20%20%20%29%0A%0A%20%20%20%20valor_total%20%3D%200%0A%0A%20%20%20%20for%20nome,%20peso,%20valor%20in%20ordenados%3A%0A%20%20%20%20%20%20%20%20if%20capacidade%20%3D%3D%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20break%0A%0A%20%20%20%20%20%20%20%20selecionado%20%3D%20min%28peso,%20capacidade%29%0A%0A%20%20%20%20%20%20%20%20valor_total%20%2B%3D%20selecionado%20*%20%28valor%20/%20peso%29%0A%20%20%20%20%20%20%20%20capacidade%20-%3D%20selecionado%0A%0A%20%20%20%20return%20valor_total%0A%0A%0Aobjetos%20%3D%20%5B%0A%20%20%20%20%28%22A%22,%2010,%2060%29,%0A%20%20%20%20%28%22B%22,%2020,%20100%29,%0A%20%20%20%20%28%22C%22,%2030,%20120%29%0A%5D%0A%0Aresultado%20%3D%20calcular_mochila%28objetos,%2050%29%0A%0Aprint%28%22Valor%20m%C3%A1ximo%3A%22,%20resultado%29%0A&curInstr=53&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste módulo, organizamos o algoritmo em funções para separar suas responsabilidades. A função `validar_objetos()` verifica se os pesos e valores são válidos. Já `calcular_mochila()` recebe os objetos e a capacidade, realiza a validação, ordena os objetos por valor por quilograma e executa a seleção gulosa. Ao final, utiliza `return` para devolver o valor máximo obtido. Essa organização facilita a leitura, manutenção e reutilização do algoritmo sem alterar sua lógica de funcionamento.

### Operações e demonstração

`validar_objetos()` verifica os itens. `calcular_mochila()` verifica a capacidade, chama a validação, ordena, seleciona e devolve 240.0 com `return`. A chamada guarda esse valor em `resultado`.

### Transição

Na execução integral, mostre uma entrada fora da ordem de prioridade e acompanhe cada escolha.

<details>
<summary>Código original do link</summary>

```python
def validar_objetos(objetos):
    for nome, peso, valor in objetos:
        if peso <= 0:
            raise ValueError("Peso inválido")
        if valor < 0:
            raise ValueError("Valor inválido")


def calcular_mochila(objetos, capacidade):
    if capacidade < 0:
        raise ValueError("Capacidade inválida")

    validar_objetos(objetos)

    ordenados = sorted(
        objetos,
        key=lambda objeto: objeto[2] / objeto[1],
        reverse=True
    )

    valor_total = 0

    for nome, peso, valor in ordenados:
        if capacidade == 0:
            break

        selecionado = min(peso, capacidade)

        valor_total += selecionado * (valor / peso)
        capacidade -= selecionado

    return valor_total


objetos = [
    ("A", 10, 60),
    ("B", 20, 100),
    ("C", 30, 120)
]

resultado = calcular_mochila(objetos, 50)

print("Valor máximo:", resultado)
```

</details>

<a id="modulo-8"></a>

## Módulo 8 — Execução integral

Demonstre o fluxo completo com a entrada C → A → B.

[Abrir Módulo 8 no Python Tutor](<https://pythontutor.com/visualize.html#code=def%20validar_objetos%28objetos%29%3A%0A%20%20%20%20for%20nome,%20peso,%20valor%20in%20objetos%3A%0A%20%20%20%20%20%20%20%20if%20peso%20%3C%3D%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20raise%20ValueError%28%22Peso%20inv%C3%A1lido%22%29%0A%20%20%20%20%20%20%20%20if%20valor%20%3C%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20raise%20ValueError%28%22Valor%20inv%C3%A1lido%22%29%0A%0A%0Adef%20calcular_mochila%28objetos,%20capacidade%29%3A%0A%20%20%20%20if%20capacidade%20%3C%200%3A%0A%20%20%20%20%20%20%20%20raise%20ValueError%28%22Capacidade%20inv%C3%A1lida%22%29%0A%0A%20%20%20%20validar_objetos%28objetos%29%0A%0A%20%20%20%20objetos_ordenados%20%3D%20sorted%28%0A%20%20%20%20%20%20%20%20objetos,%0A%20%20%20%20%20%20%20%20key%3Dlambda%20objeto%3A%20objeto%5B2%5D%20/%20objeto%5B1%5D,%0A%20%20%20%20%20%20%20%20reverse%3DTrue%0A%20%20%20%20%29%0A%0A%20%20%20%20capacidade_restante%20%3D%20capacidade%0A%20%20%20%20valor_total%20%3D%200%0A%0A%20%20%20%20for%20nome,%20peso,%20valor%20in%20objetos_ordenados%3A%0A%20%20%20%20%20%20%20%20if%20capacidade_restante%20%3D%3D%200%3A%0A%20%20%20%20%20%20%20%20%20%20%20%20break%0A%0A%20%20%20%20%20%20%20%20peso_selecionado%20%3D%20min%28%0A%20%20%20%20%20%20%20%20%20%20%20%20peso,%20capacidade_restante%0A%20%20%20%20%20%20%20%20%29%0A%0A%20%20%20%20%20%20%20%20fracao_selecionada%20%3D%20peso_selecionado%20/%20peso%0A%20%20%20%20%20%20%20%20valor_obtido%20%3D%20valor%20*%20fracao_selecionada%0A%0A%20%20%20%20%20%20%20%20valor_total%20%2B%3D%20valor_obtido%0A%20%20%20%20%20%20%20%20capacidade_restante%20-%3D%20peso_selecionado%0A%0A%20%20%20%20%20%20%20%20print%28nome,%20peso_selecionado,%20valor_obtido%29%0A%0A%20%20%20%20return%20valor_total%0A%0A%0Aobjetos%20%3D%20%5B%0A%20%20%20%20%28%22C%22,%2030,%20120%29,%0A%20%20%20%20%28%22A%22,%2010,%2060%29,%0A%20%20%20%20%28%22B%22,%2020,%20100%29%0A%5D%0A%0Aresultado%20%3D%20calcular_mochila%28objetos,%2050%29%0A%0Aprint%28%22Valor%20m%C3%A1ximo%3A%22,%20resultado%29%0A&curInstr=69&mode=display&origin=opt-frontend.js&py=311>)

### Texto-base oral

> Neste módulo, reunimos todas as operações da Mochila Fracionária em uma única execução. O programa recebe os objetos e a capacidade da mochila, valida os dados e organiza os objetos pela maior relação valor/peso. Em seguida, percorre a lista ordenada e determina quanto de cada objeto pode ser selecionado. Para objetos parcialmente selecionados, calcula a fração correspondente e seu valor proporcional. A cada iteração, o valor acumulado aumenta e a capacidade restante diminui. Por fim, a função retorna o valor máximo obtido respeitando a capacidade disponível.

### Operações e demonstração

Valide, ordene para A → B → C e percorra com `for`. `min()` limita o peso selecionado, a fração multiplica o valor original e os acumuladores registram o total e o espaço livre. `print()` mostra cada escolha e `return` devolve 240.0.

### Transição

Retome o resultado e explique como o trabalho e a memória crescem quando aumenta o número de objetos.

<details>
<summary>Código original do link</summary>

```python
def validar_objetos(objetos):
    for nome, peso, valor in objetos:
        if peso <= 0:
            raise ValueError("Peso inválido")
        if valor < 0:
            raise ValueError("Valor inválido")


def calcular_mochila(objetos, capacidade):
    if capacidade < 0:
        raise ValueError("Capacidade inválida")

    validar_objetos(objetos)

    objetos_ordenados = sorted(
        objetos,
        key=lambda objeto: objeto[2] / objeto[1],
        reverse=True
    )

    capacidade_restante = capacidade
    valor_total = 0

    for nome, peso, valor in objetos_ordenados:
        if capacidade_restante == 0:
            break

        peso_selecionado = min(
            peso, capacidade_restante
        )

        fracao_selecionada = peso_selecionado / peso
        valor_obtido = valor * fracao_selecionada

        valor_total += valor_obtido
        capacidade_restante -= peso_selecionado

        print(nome, peso_selecionado, valor_obtido)

    return valor_total


objetos = [
    ("C", 30, 120),
    ("A", 10, 60),
    ("B", 20, 100)
]

resultado = calcular_mochila(objetos, 50)

print("Valor máximo:", resultado)
```

</details>

<a id="modulo-9"></a>

## Módulo 9 — Roteiro final e complexidade

### Ordem de apresentação

1. **Abertura.** “Temos uma mochila com limite de peso e objetos que podem ser divididos. Qual combinação dá o maior valor dentro desse limite?”
2. **Construção · Módulos 0–4.** Mostre a capacidade, a estrutura dos dados, a prioridade por valor/kg e como a mesma escolha se repete com a capacidade atualizada.
3. **Integração · Módulos 5–7.** Some o valor proporcional, mostre a parada intencional diante do peso zero e apresente as duas funções.
4. **Demonstração · Módulo 8.** Mostre a lista C → A → B e avance até a ordenação A → B → C. Pause na seleção de C para mostrar por que entram apenas 20 kg.
5. **Análise e fecho.** Use os diagramas para explicar o custo de ordenar e a memória da lista ordenada. Encerre com a síntese oral.

```text
              A inteiro        B inteiro          2/3 de C
Espaço (kg)   50 ── −10 ──► 40 ── −20 ──► 20 ── −20 ──► 0
Valor (R$)     0 ── +60 ──► 60 ── +100 ─►160 ── +80 ──► 240
```

Se uma seleção usa peso de um item com menor valor por kg enquanto ainda há quantidade disponível de um item com maior valor por kg, trocar pesos iguais aumenta o valor sem aumentar o peso total. Como os objetos são divisíveis, podemos fazer essa troca em porções. Isso justifica a prioridade gulosa.

### Como ler a notação

**n** é a quantidade de objetos na entrada. **O**, lido como “Big O”, indica um limite para a taxa de crescimento quando a entrada aumenta. No tempo, contamos o trabalho computacional. No espaço auxiliar, contamos a memória extra usada durante a execução. Segundos e bytes exatos dependem da execução e da máquina.

### Tempo no pior caso · O(n log n)

> A complexidade temporal descreve como o trabalho necessário para executar um algoritmo cresce conforme aumentamos a quantidade de objetos. Na Mochila Fracionária, validar e selecionar os objetos exige percorrer a lista, mas a ordenação é a operação mais custosa no pior caso. Como utilizamos `sorted()`, a complexidade temporal total é $O(n\log n)$.

A validação visita até **n** objetos. Calcular as chaves de ordenação também exige uma passagem. Depois da ordenação, a seleção visita até **n** objetos. No pior caso, o trabalho de ordenar domina essas passagens lineares, considerando custo constante por operação elementar.

Imagine ordenar oito cartas em ordem decrescente dividindo o baralho ao meio até chegar a cartas isoladas. Ao recombinar os grupos, cada rodada movimenta as oito cartas. Dobrar o baralho acrescenta uma rodada. Esse é um modelo visual de divisão e combinação que explica a escala de crescimento.

```text
Cartas isoladas     [8] [3] [6] [1] [7] [2] [5] [4]
1ª combinação       [8 3]   [6 1]   [7 2]   [5 4]
2ª combinação       [8 6 3 1]       [7 5 4 2]
3ª combinação       [8 7 6 5 4 3 2 1]

 8 cartas × 3 rodadas → 24 posições processadas no modelo
16 cartas × 4 rodadas → 64 posições processadas no modelo
```

**n** representa o trabalho por rodada e **log₂ n** representa quantas vezes é possível dividir o grupo ao meio. A contagem do diagrama é ilustrativa. O `sorted()` do Python aproveita trechos já ordenados, e a análise da apresentação considera o pior caso.

### Espaço auxiliar no pior caso · O(n)

> A complexidade espacial auxiliar descreve quanto de memória adicional o algoritmo precisa conforme aumenta a entrada. Na nossa implementação, `sorted()` cria uma nova lista contendo referências aos objetos ordenados. Assim, se recebemos 100 objetos, a lista ordenada também possui 100 referências; se recebemos 200, possui 200. Por isso, o consumo auxiliar cresce linearmente, representado por $O(n)$.

Imagine uma mesa com fichas e uma segunda fila de apontadores para as mesmas fichas. Ao dobrar o número de fichas, dobra o número de posições dessa segunda fila.

```text
Fichas na ordem original     [ C ] [ A ] [ B ]
Posições na lista ordenada    [ ↳A ] [ ↳B ] [ ↳C ]

100 objetos → 100 referências na lista ordenada
200 objetos → 200 referências na lista ordenada
```

A lista de entrada já existe. A lista criada por `sorted()` guarda uma referência por item. As chaves e as estruturas temporárias da ordenação podem ocupar espaço linear. O laço reutiliza as mesmas variáveis de controle a cada passagem. Juntos, esses custos dão **O(n)** de memória auxiliar.

### Texto-base para o encerramento

> Ao longo da implementação, construímos progressivamente o algoritmo da Mochila Fracionária. Começamos representando os dados e controlando a capacidade disponível. Depois, organizamos os objetos pela maior relação valor/peso, implementamos a seleção integral ou parcial e calculamos os valores acumulados. Por fim, acrescentamos validações e organizamos o programa em funções. O resultado é uma implementação gulosa que maximiza o valor selecionado sem ultrapassar a capacidade da mochila.
