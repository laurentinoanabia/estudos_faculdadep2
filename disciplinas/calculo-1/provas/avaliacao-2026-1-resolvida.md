# Cálculo I: atividade avaliativa de 12/08/2026 (2026.1)

Transcrição da resolução manuscrita feita em dupla. Onde o manuscrito tinha um deslize, a conta aparece corrigida e o ponto está marcado com **⚠ Correção**.

## Questão 1

$P(t) = t^3 - 12t^2 + 36t + 10$ é o preço aproximado de um produto, com $0 \le t \le 7$.

**a) Pontos críticos**

$P'(t) = 3t^2 - 24t + 36 = 3(t^2 - 8t + 12)$. Igualando a zero, por soma e produto (6 + 2 = 8 e 6 · 2 = 12), os pontos críticos são **t = 2 e t = 6**.

**b) Crescimento e decrescimento**

| t | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| sinal de P'(t) | + | + | 0 | − | − | − | 0 | + |

P é **crescente em [0, 2[ e em ]6, 7]** e **decrescente em ]2, 6[**.

> **⚠ Correção:** o manuscrito analisou os sinais corretamente, mas escreveu na resposta "crescente em [0, 2[ ∪ ]2, 6[ e decrescente em ]6, 7]". Os intervalos certos são os de cima, que seguem a própria tabela de sinais.

**c) Concavidade**

$P''(t) = 6t - 24 = 6(t - 4)$. Em [0, 4[ é negativa (**côncava para baixo**) e em ]4, 7] é positiva (**côncava para cima**).

**d) Ponto de inflexão**

$P''(t) = 0$ em t = 4, onde a concavidade muda. P(4) = 26, então o ponto de inflexão é **(4, 26)**.

**e) Classificação dos pontos críticos**

- P''(2) = −12 < 0: **máximo local**, com P(2) = 42.
- P''(6) = 12 > 0: **mínimo local**, com P(6) = 10.

**f) Extremos globais em [0, 7]**

| t | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| P(t) | 10 | 35 | 42 | 37 | 26 | 15 | 10 | 17 |

**Máximo global:** t = 2, P = 42. **Mínimo global:** t = 0 e t = 6, P = 10.

**g) Esboço:** a curva sobe de (0, 10) até (2, 42), desce passando pela inflexão em (4, 26) até (6, 10) e volta a subir até (7, 17).

## Questão 2

$f(x) = (2x + 1)^5$

**a)** Regra da cadeia, com u = 2x + 1: $f'(x) = 5u^4 \cdot 2 = 10(2x + 1)^4$. Então **f'(0) = 10** e **f(0) = 1**.

**b)** Reta tangente em x = 0: $y - 1 = 10(x - 0)$, ou seja, **y = 10x + 1**.

> **⚠ Correção:** o quadro de respostas do manuscrito trazia f(0) = 0 (o cálculo ao lado dá 1) e y = 10x − 1. Passando o −1 para o outro lado, o sinal vira: y = 10x **+** 1.

## Questão 3

$g(x) = \left(\dfrac{x - 1}{x + 1}\right)^2$, com x ≠ −1

**a)** Com $u = \dfrac{x-1}{x+1}$, a regra do quociente dá $u' = \dfrac{2}{(x+1)^2}$. Logo

$$g'(x) = 2u \cdot u' = \frac{4(x - 1)}{(x + 1)^3}$$

**g'(0) = −4** e **g(0) = 1**.

**b)** Reta tangente em x = 0: $y - 1 = -4(x - 0)$, ou seja, **y = −4x + 1**.
