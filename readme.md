# Pílula ENADE 2023 — Questão 16

## Engenharia de Computação | Componente Específico

---

## Enunciado

Na programação de sistemas embarcados, algumas posições de memória servem para diferentes propósitos, não apenas para armazenar valores. Em algumas dessas memórias, cada um dos *bits* possui um significado diferente, sendo necessário manipulá-los individualmente ou em pequenos grupos. Por isso, o conhecimento da álgebra booliana, bem como dos operadores utilizados para realizar operações binárias nas linguagens de programação, é essencial para o desenvolvimento desse tipo de sistema.

> ALMEIDA, R. M.; MORAES, C. H. V.; SERAPHIM, T. F. P. **Programação de Sistemas Embarcados:** desenvolvendo software para microcontroladores em linguagem C. Rio de Janeiro: Elsevier, 2016 (adaptado).

A partir dessas informações, observe o código apresentado a seguir, escrito na linguagem C, que faz uso de operações binárias sobre variáveis inteiras.

---

## Código

```c
#include <stdio.h>
int main()
{
    int a, b;
    int x, y, z;
    scanf("%d %d", &a, &b);
    x = a; y = b; z = a + b;
    while (a) {
        x = x | b;
        y = y ^ a;
        z = z & (a+b);
        a = a >> 1;
        b = b << 1;
    }
    printf ("%d %d %d\n", x, y, z);
    return 0;
}
```

**Pergunta:** Após a chamada desse programa, caso o usuário entre com os valores **10 e 1**, nessa ordem, qual será, exatamente, o valor da saída do programa?

- A) 10 &nbsp; 1 &nbsp; 0
- B) 10 &nbsp; 1 &nbsp; 11
- C) 11 &nbsp; 11 &nbsp; 11
- D) 15 &nbsp; 12 &nbsp; 2
- **E) 15 &nbsp; 13 &nbsp; 0** ✅

---

## Fundamentos — Operadores Bit a Bit

Antes de resolver, é importante entender os operadores utilizados no código:

| Operador | Nome           | Regra                                                       | Exemplo               |
|----------|----------------|-------------------------------------------------------------|-----------------------|
| `\|`     | OR bit a bit   | Resultado é 1 se **pelo menos um** bit for 1                | `1010 \| 0001 = 1011` |
| `^`      | XOR bit a bit  | Resultado é 1 **somente se** os bits forem diferentes       | `1010 ^ 0001 = 1011`  |
| `&`      | AND bit a bit  | Resultado é 1 **somente se ambos** os bits forem 1          | `1010 & 0011 = 0010`  |
| `>>`     | Shift direita  | Desloca bits para a direita (equivale a dividir por 2)      | `1010 >> 1 = 0101`    |
| `<<`     | Shift esquerda | Desloca bits para a esquerda (equivale a multiplicar por 2) | `0001 << 1 = 0010`    |

---

## Entendendo a Condição do while

O trecho crítico do código é o laço de repetição:

```c
while (a) {
    ...
    a = a >> 1;
    ...
}
```

### Por que while(a) e não while(a != 0)?

Em C, **qualquer valor diferente de zero é considerado VERDADEIRO**, e **zero é considerado FALSO**.

Portanto as duas formas abaixo são completamente equivalentes:

```c
while (a)        // forma curta — usada no código
while (a != 0)   // forma explícita — mesmo comportamento
```

### Como o loop termina?

A cada iteração, `a` sofre um **shift direita de 1 bit** com a instrução `a = a >> 1`.

O shift direita descarta o bit menos significativo (o da direita), deslocando todos os outros para a direita. Isso equivale a **dividir `a` por 2** a cada volta do loop:

```
Antes do loop:   a = 1010  (10)
Após iteração 1: a = 0101  ( 5)
Após iteração 2: a = 0010  ( 2)
Após iteração 3: a = 0001  ( 1)
Após iteração 4: a = 0000  ( 0)  <- while(a) é FALSO, loop encerra
```

### Quantas iterações ocorrem?

O número de iterações é igual ao **número de bits** de `a`. Como `a = 10 = 1010` em binário ocupa **4 bits**, o loop executa exatamente **4 iterações**.

| Iteração | Valor de `a` | Binário | while(a)   | O que acontece    |
|----------|--------------|---------|------------|-------------------|
| —        | 10           | 1010    | VERDADEIRO | entra no loop     |
| 1        | 5            | 0101    | VERDADEIRO | entra no loop     |
| 2        | 2            | 0010    | VERDADEIRO | entra no loop     |
| 3        | 1            | 0001    | VERDADEIRO | entra no loop     |
| 4        | 0            | 0000    | FALSO      | sai do loop       |

---

## Resolução Passo a Passo

### Entrada

```
a = 10  ->  1010
b =  1  ->  0001
```

### Inicialização das variáveis

```
x = a      ->  x = 1010  =  10
y = b      ->  y = 0001  =   1
z = a + b  ->  1010 + 0001 = 1011  ->  z = 1011  =  11
```

---

### Iteração 1 — a = 1010 (diferente de 0) — entra no while

**x = x | b** — OR: resultado é 1 se pelo menos um bit for 1

```
  x = 1010
  b = 0001
  --------
  x = 1011  =  11
```

**y = y ^ a** — XOR: resultado é 1 somente se os bits forem diferentes

```
  y = 0001
  a = 1010
  --------
  y = 1011  =  11
```

**z = z & (a+b)** — AND: resultado é 1 somente se ambos os bits forem 1

```
  a + b = 1010 + 0001 = 1011

  z = 1011
      1011
  --------
  z = 1011  =  11
```

**a = a >> 1** — shift direita: descarta o bit menos significativo

```
  a = 1010  >>1  ->  0101  =  5
```

**b = b << 1** — shift esquerda: insere 0 à direita

```
  b = 0001  <<1  ->  0010  =  2
```

**Estado ao fim da Iteração 1:**

```
  x = 1011  |  y = 1011  |  z = 1011  |  a = 0101  |  b = 0010
```

---

### Iteração 2 — a = 0101 (diferente de 0) — entra no while

**x = x | b**

```
  x = 1011
  b = 0010
  --------
  x = 1011  =  11
```

**y = y ^ a**

```
  y = 1011
  a = 0101
  --------
  y = 1110  =  14
```

**z = z & (a+b)**

```
  a + b = 0101 + 0010 = 0111

  z = 1011
      0111
  --------
  z = 0011  =  3
```

**a = a >> 1**

```
  a = 0101  >>1  ->  0010  =  2
```

**b = b << 1**

```
  b = 0010  <<1  ->  0100  =  4
```

**Estado ao fim da Iteração 2:**

```
  x = 1011  |  y = 1110  |  z = 0011  |  a = 0010  |  b = 0100
```

---

### Iteração 3 — a = 0010 (diferente de 0) — entra no while

**x = x | b**

```
  x = 1011
  b = 0100
  --------
  x = 1111  =  15
```

**y = y ^ a**

```
  y = 1110
  a = 0010
  --------
  y = 1100  =  12
```

**z = z & (a+b)**

```
  a + b = 0010 + 0100 = 0110

  z = 0011
      0110
  --------
  z = 0010  =  2
```

**a = a >> 1**

```
  a = 0010  >>1  ->  0001  =  1
```

**b = b << 1**

```
  b = 0100  <<1  ->  1000  =  8
```

**Estado ao fim da Iteração 3:**

```
  x = 1111  |  y = 1100  |  z = 0010  |  a = 0001  |  b = 1000
```

---

### Iteração 4 — a = 0001 (diferente de 0) — entra no while

**x = x | b**

```
  x = 1111
  b = 1000
  --------
  x = 1111  =  15
```

**y = y ^ a**

```
  y = 1100
  a = 0001
  --------
  y = 1101  =  13
```

**z = z & (a+b)**

```
  a + b = 0001 + 1000 = 1001

  z = 0010
      1001
  --------
  z = 0000  =  0
```

**a = a >> 1**

```
  a = 0001  >>1  ->  0000  =  0
```

**b = b << 1**

```
  b = 1000  <<1  ->  10000  =  16
```

**Estado ao fim da Iteração 4:**

```
  x = 1111  |  y = 1101  |  z = 0000  |  a = 0000  |  b = 10000
```

---

### a = 0000 = 0 — while(a) é FALSO — sai do loop

---

## Tabela Resumo Completa em Binário

| Iteração | a    | b     | x    | y    | z    |
|----------|------|-------|------|------|------|
| Inicial  | 1010 | 0001  | 1010 | 0001 | 1011 |
| 1        | 0101 | 0010  | 1011 | 1011 | 1011 |
| 2        | 0010 | 0100  | 1011 | 1110 | 0011 |
| 3        | 0001 | 1000  | 1111 | 1100 | 0010 |
| **4**    | **0000** | 10000 | **1111** | **1101** | **0000** |

---

## Resultado Final

```c
printf("%d %d %d\n", x, y, z);
```

| Variável | Binário | Decimal |
|----------|---------|---------|
| x        | 1111    | **15**  |
| y        | 1101    | **13**  |
| z        | 0000    | **0**   |

---

## Resposta: E) 15 — 13 — 0 ✅

> **Gabarito oficial ENADE 2023 — Questão 16: E**
