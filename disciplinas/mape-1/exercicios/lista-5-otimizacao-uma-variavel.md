# MAPE I — Lista 5: Resolução completa

11 nov. 2026 · Ana Beatriz Laurentino

Otimização em funções de uma variável — resoluções passo a passo, com a justificativa de cada etapa.

## Como resolver: o roteiro geral

Todo problema da lista segue o mesmo roteiro: derivar, igualar a zero, achar os pontos críticos e depois classificá-los.

**Passo 1 — Condição de primeira ordem (CPO).** Um ponto crítico (ou estacionário) x* é onde a reta tangente é horizontal:

$$f'(x^*) = 0$$

**Passo 2a — Teste da derivada primeira** (usado na Questão 1). Olhamos o sinal de f'(x) um pouco à esquerda e um pouco à direita de x*:

| Sinal de f' à esquerda | Sinal de f' à direita | Conclusão |
|---|---|---|
| + (função subindo) | − (função descendo) | Máximo relativo |
| − (função descendo) | + (função subindo) | Mínimo relativo |
| mesmo sinal dos dois lados | mesmo sinal dos dois lados | Ponto de inflexão (nem máximo nem mínimo) |

**Passo 2b — Teste da derivada segunda** (usado na Questão 2). Calculamos f'' no ponto crítico:

$$f''(x^*) < 0 \;\Rightarrow\; \text{máximo relativo} \qquad f''(x^*) > 0 \;\Rightarrow\; \text{mínimo relativo} \qquad f''(x^*) = 0 \;\Rightarrow\; \text{teste inconclusivo}$$

Intuição: f'' < 0 significa concavidade para baixo (formato de "∩"), então o ponto plano é um topo; f'' > 0 é concavidade para cima ("∪"), então o ponto plano é um fundo.

**Passo 3 — Valor da função.** Substituímos x* em f para obter o valor de máximo ou mínimo, y* = f(x*).

## Questão 1 — Pontos críticos pelo teste da derivada primeira

### 1a) y = x³ − 3x + 5

**CPO.** Derivamos e igualamos a zero:

$$y' = 3x^2 - 3 = 0 \;\Rightarrow\; x^2 = 1 \;\Rightarrow\; x = -1 \;\text{ ou }\; x = 1$$

**Valores da função:**

$$y(-1) = (-1)^3 - 3(-1) + 5 = -1 + 3 + 5 = 7 \qquad y(1) = 1 - 3 + 5 = 3$$

**Sinal de y' ao redor de cada ponto** (escolhemos valores de teste em cada intervalo):

| Intervalo | Valor de teste | y' = 3x² − 3 | Comportamento |
|---|---|---|---|
| x < −1 | x = −2 | 3(4) − 3 = 9 > 0 | crescente |
| −1 < x < 1 | x = 0 | −3 < 0 | decrescente |
| x > 1 | x = 2 | 9 > 0 | crescente |

**Conclusão:** em x = −1 a derivada passa de + para −, logo **(−1, 7) é máximo relativo**. Em x = 1 passa de − para +, logo **(1, 3) é mínimo relativo**.

### 1b) y = x³/3 − x² + x + 10

**CPO.** A derivada é um quadrado perfeito:

$$y' = x^2 - 2x + 1 = (x - 1)^2 = 0 \;\Rightarrow\; x = 1$$

**Valor:** y(1) = 1/3 − 1 + 1 + 10 = 31/3 ≈ 10,33.

**Sinal ao redor:** como y' = (x − 1)² é um quadrado, ele nunca é negativo. Teste: y'(0) = 1 > 0 e y'(2) = 1 > 0.

**Conclusão:** a derivada é positiva dos dois lados (não troca de sinal). A função só "para" um instante em x = 1 e continua subindo. Logo **(1, 31/3) é ponto de inflexão**, não é máximo nem mínimo.

### 1c) y = −x³ + 4,5x² − 6x + 6

**CPO.** Derivamos e colocamos −3 em evidência para fatorar:

$$y' = -3x^2 + 9x - 6 = -3(x^2 - 3x + 2) = -3(x - 1)(x - 2) = 0 \;\Rightarrow\; x = 1 \;\text{ ou }\; x = 2$$

**Valores:**

$$y(1) = -1 + 4{,}5 - 6 + 6 = 3{,}5 \qquad y(2) = -8 + 18 - 12 + 6 = 4$$

**Sinal ao redor:**

| Intervalo | Valor de teste | y' = −3(x − 1)(x − 2) | Comportamento |
|---|---|---|---|
| x < 1 | x = 0 | −3(−1)(−2) = −6 < 0 | decrescente |
| 1 < x < 2 | x = 1,5 | −3(0,5)(−0,5) = 0,75 > 0 | crescente |
| x > 2 | x = 3 | −3(2)(1) = −6 < 0 | decrescente |

**Conclusão:** em x = 1 o sinal vai de − para +, então **(1; 3,5) é mínimo relativo**. Em x = 2 vai de + para −, então **(2, 4) é máximo relativo**.

### 1d) y = (x − 5)⁶

**CPO.** Pela regra da cadeia:

$$y' = 6(x - 5)^5 = 0 \;\Rightarrow\; x = 5$$

**Valor:** y(5) = 0⁶ = 0.

**Sinal ao redor:** o expoente 5 é ímpar, então (x − 5)⁵ tem o mesmo sinal de (x − 5). Teste: y'(4) = 6(−1)⁵ = −6 < 0 e y'(6) = 6(1)⁵ = 6 > 0.

**Conclusão:** o sinal vai de − para +, logo **(5, 0) é mínimo relativo** (e também absoluto, já que uma potência par nunca é negativa).

**Por que usar a derivada primeira aqui?** A derivada segunda é y'' = 30(x − 5)⁴, que vale 0 em x = 5. O teste da derivada segunda seria inconclusivo; o teste da derivada primeira resolve.

## Questão 2 — Máximos e mínimos pelo teste da derivada segunda

### 2a) y = −2x² + 8x + 25

**CPO:**

$$y' = -4x + 8 = 0 \;\Rightarrow\; x = 2$$

**Derivada segunda:** y'' = −4. Como y''(2) = −4 < 0, a função é côncava para baixo: **máximo relativo**.

**Valor máximo:**

$$y(2) = -2(4) + 8(2) + 25 = -8 + 16 + 25 = 33$$

**Resposta:** máximo relativo em (2, 33). Faz sentido: é uma parábola com coeficiente de x² negativo, então tem um único ponto mais alto (o vértice).

### 2b) y = x³ + 6x² + 9

**CPO.** Colocamos 3x em evidência:

$$y' = 3x^2 + 12x = 3x(x + 4) = 0 \;\Rightarrow\; x = 0 \;\text{ ou }\; x = -4$$

**Derivada segunda:** y'' = 6x + 12.

| Ponto crítico | y'' no ponto | Classificação | Valor de y |
|---|---|---|---|
| x = 0 | 6(0) + 12 = 12 > 0 | mínimo relativo | y(0) = 9 |
| x = −4 | 6(−4) + 12 = −12 < 0 | máximo relativo | y(−4) = −64 + 96 + 9 = 41 |

**Resposta:** máximo relativo em (−4, 41) e mínimo relativo em (0, 9).

### 2c) y = x³/3 − 3x² + 5x + 3

**CPO.** Fatoramos o trinômio (dois números com soma 6 e produto 5: 1 e 5):

$$y' = x^2 - 6x + 5 = (x - 1)(x - 5) = 0 \;\Rightarrow\; x = 1 \;\text{ ou }\; x = 5$$

**Derivada segunda:** y'' = 2x − 6.

| Ponto crítico | y'' no ponto | Classificação | Valor de y |
|---|---|---|---|
| x = 1 | 2 − 6 = −4 < 0 | máximo relativo | 16/3 ≈ 5,33 |
| x = 5 | 10 − 6 = 4 > 0 | mínimo relativo | −16/3 ≈ −5,33 |

**Cálculo dos valores:**

$$y(1) = \frac{1}{3} - 3 + 5 + 3 = \frac{1}{3} + 5 = \frac{16}{3}$$

$$y(5) = \frac{125}{3} - 75 + 25 + 3 = \frac{125}{3} - 47 = \frac{125 - 141}{3} = -\frac{16}{3}$$

**Resposta:** máximo relativo em (1, 16/3) e mínimo relativo em (5, −16/3).

### 2d) y = 2x / (1 − 2x), com x ≠ 1/2

**CPO.** Pela regra do quociente, (u/v)' = (u'v − uv')/v², com u = 2x e v = 1 − 2x:

$$y' = \frac{2(1 - 2x) - 2x(-2)}{(1 - 2x)^2} = \frac{2 - 4x + 4x}{(1 - 2x)^2} = \frac{2}{(1 - 2x)^2}$$

O numerador é 2 e nunca zera; o denominador é um quadrado, sempre positivo no domínio. Portanto **y' > 0 para todo x ≠ 1/2** e a equação y' = 0 não tem solução.

**Conclusão:** não existe ponto crítico, então **não há máximos nem mínimos relativos**. A função é estritamente crescente em cada parte do domínio (x < 1/2 e x > 1/2).

**Complemento (derivada segunda):**

$$y'' = \frac{8}{(1 - 2x)^3}$$

Para x < 1/2 temos y'' > 0 (côncava para cima); para x > 1/2, y'' < 0 (côncava para baixo). A concavidade muda em x = 1/2, mas esse ponto está fora do domínio (é uma assíntota vertical), então também não há ponto de inflexão.

## Questão 3 — Preço que maximiza o lucro do fabricante

O fabricante deve cobrar **x = 10** por artefato, vendendo 5 unidades e lucrando 25.

**Montando a função lucro.** Lucro = (receita) − (custo). Cada artefato é vendido por x e custa 5, então o lucro por unidade (margem) é x − 5. A quantidade vendida é 15 − x. Logo:

$$\pi(x) = \underbrace{(x - 5)}_{\text{margem por unidade}} \cdot \underbrace{(15 - x)}_{\text{quantidade vendida}}$$

Expandindo:

$$\pi(x) = 15x - x^2 - 75 + 5x = -x^2 + 20x - 75$$

(Equivalentemente: receita x(15 − x) menos custo 5(15 − x).) O domínio economicamente relevante é 5 ≤ x ≤ 15: abaixo de 5 há prejuízo por unidade e acima de 15 a quantidade seria negativa.

**CPO:**

$$\pi'(x) = -2x + 20 = 0 \;\Rightarrow\; x^* = 10$$

**Condição de segunda ordem:** π''(x) = −2 < 0, então x = 10 é ponto de **máximo**.

**Lucro máximo:**

$$\pi(10) = (10 - 5)(15 - 10) = 5 \cdot 5 = 25$$

**Resposta:** a função lucro é π(x) = −x² + 20x − 75 e o preço ótimo é **10 unidades monetárias**. A esse preço vendem-se 15 − 10 = 5 artefatos e o lucro máximo é **25**.

**Intuição econômica:** subir o preço aumenta a margem, mas reduz as vendas. O ótimo fica no meio do caminho entre o custo (5) e o preço em que ninguém compra (15).

## Questão 4 — Lucro total, produção ótima e lucro máximo

A empresa maximiza o lucro produzindo **Q\* = 11**, com lucro máximo de **334/3 ≈ 111,33**.

### a) Função lucro em termos de Q

**Passo 1 — Preço em função de Q.** Isolamos P na demanda Q = 100 − P:

$$P = 100 - Q$$

**Passo 2 — Receita total:**

$$R(Q) = P \cdot Q = (100 - Q)Q = 100Q - Q^2$$

**Passo 3 — Lucro = receita − custo.** Cuidado com o sinal: o menos se distribui por todos os termos do custo.

$$\pi(Q) = 100Q - Q^2 - \left(\tfrac{1}{3}Q^3 - 7Q^2 + 111Q + 50\right)$$

$$\pi(Q) = -\tfrac{1}{3}Q^3 + 6Q^2 - 11Q - 50$$

(Agrupando: −Q² + 7Q² = 6Q² e 100Q − 111Q = −11Q.)

### b) Nível de produção que maximiza o lucro

**CPO.** Derivamos e igualamos a zero:

$$\pi'(Q) = -Q^2 + 12Q - 11 = 0 \;\Rightarrow\; Q^2 - 12Q + 11 = 0 \;\Rightarrow\; (Q - 1)(Q - 11) = 0$$

Pontos críticos: Q = 1 e Q = 11. (Essa CPO é o mesmo que receita marginal = custo marginal: RMg = 100 − 2Q e CMg = Q² − 14Q + 111.)

**Condição de segunda ordem:** π''(Q) = −2Q + 12.

| Ponto crítico | π'' no ponto | Classificação |
|---|---|---|
| Q = 1 | −2 + 12 = 10 > 0 | mínimo relativo do lucro (descartado) |
| Q = 11 | −22 + 12 = −10 < 0 | **máximo relativo do lucro** |

**Resposta:** Q* = 11. O preço correspondente é P* = 100 − 11 = 89.

Atenção: Q = 1 também zera a derivada, mas é um ponto de lucro **mínimo** (π(1) = −166/3 ≈ −55,33). Por isso a condição de segunda ordem é indispensável.

### c) Lucro máximo

Substituímos Q = 11 na função lucro:

$$\pi(11) = -\tfrac{1}{3}(1331) + 6(121) - 11(11) - 50 = -\tfrac{1331}{3} + 726 - 121 - 50$$

$$\pi(11) = -\tfrac{1331}{3} + 555 = \frac{-1331 + 1665}{3} = \frac{334}{3} \approx 111{,}33$$

**Resposta:** o lucro máximo é **π\* = 334/3 ≈ 111,33**.

## Quadro-resumo das respostas

| Item | Ponto(s) crítico(s) | Classificação |
|---|---|---|
| 1a | (−1, 7) e (1, 3) | máximo relativo; mínimo relativo |
| 1b | (1, 31/3) | ponto de inflexão |
| 1c | (1; 3,5) e (2, 4) | mínimo relativo; máximo relativo |
| 1d | (5, 0) | mínimo relativo |
| 2a | (2, 33) | máximo relativo |
| 2b | (−4, 41) e (0, 9) | máximo relativo; mínimo relativo |
| 2c | (1, 16/3) e (5, −16/3) | máximo relativo; mínimo relativo |
| 2d | nenhum (y' = 2/(1 − 2x)² > 0) | sem máximos ou mínimos |
| 3 | preço x = 10 | lucro máximo = 25 (5 unidades vendidas) |
| 4 | Q = 11 (P = 89) | lucro máximo = 334/3 ≈ 111,33 |
