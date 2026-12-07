# MAPE I — Lista 6, Questão 2: passo a passo

11 nov. 2026 · Ana Beatriz Laurentino

Classificação dos pontos críticos da Questão 1 como máximo, mínimo ou sela, usando os determinantes da matriz Hessiana. Os pontos críticos vêm da Questão 1 (ver [`lista-6-otimizacao-varias-variaveis.md`](lista-6-otimizacao-varias-variaveis.md)).

## Antes de começar: o método em 5 passos

A Questão 1 achou os pontos onde a função "fica plana" (derivadas primeiras iguais a zero). A Questão 2 responde: nesse ponto plano, a função está num topo, num fundo ou numa sela? Quem responde isso são as **derivadas segundas**.

### Passo 1 — Calcular as três derivadas segundas

Você parte das derivadas primeiras f_x e f_y (já feitas na Questão 1) e deriva de novo:

| Símbolo | Como calcular |
|---|---|
| f_xx | derivar **f_x** em relação a **x** (y fica parado, como constante) |
| f_yy | derivar **f_y** em relação a **y** (x fica parado, como constante) |
| f_xy | derivar **f_x** em relação a **y** (x fica parado, como constante) |

Pelo Teorema de Young, derivar f_y em relação a x dá o mesmo resultado que f_xy. Serve como conferência.

### Passo 2 — Montar a matriz Hessiana

$$H = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{xy} & f_{yy} \end{bmatrix}$$

A diagonal principal tem as derivadas "puras" (f_xx e f_yy). Fora da diagonal fica a derivada cruzada f_xy, repetida.

### Passo 3 — Substituir o ponto crítico

As derivadas segundas podem depender de x e y. Antes de calcular determinantes, troque x e y pelos números do ponto crítico. Agora H vira uma matriz de números.

### Passo 4 — Calcular os dois determinantes (menores principais líderes)

**|H₁|** é só o elemento do canto superior esquerdo:

$$|H_1| = f_{xx}$$

**|H₂|** (ou simplesmente |H|) é o determinante da matriz 2×2 inteira: diagonal principal menos diagonal secundária.

$$|H| = f_{xx} \cdot f_{yy} - f_{xy} \cdot f_{xy} = f_{xx} f_{yy} - (f_{xy})^2$$

### Passo 5 — Aplicar a regra

Olhe **primeiro o sinal de |H|**. Só olhe |H₁| se |H| for positivo.

| Sinal de \|H\| | Sinal de \|H₁\| = f_xx | Classificação | Intuição |
|---|---|---|---|
| positivo | negativo | **máximo** | curva para baixo em todas as direções (topo de morro) |
| positivo | positivo | **mínimo** | curva para cima em todas as direções (fundo de tigela) |
| negativo | não importa | **ponto de sela** | sobe numa direção e desce em outra (sela de cavalo) |
| zero | não importa | **inconclusivo** | o teste não decide |

Dica para decorar: |H| > 0 significa "a curvatura é a mesma em todas as direções", então é máximo ou mínimo, e f_xx diz qual. |H| < 0 significa "curvaturas opostas", então é sela.

## Item a) f(x, y) = 9 − 2x + 4y − x² − 4y²

**Resposta: (−1, 1/2) é ponto de máximo, com f = 11.**

**Ponto crítico da Questão 1:** (−1, 1/2).

**Derivadas primeiras (da Questão 1):**

$$f_x = -2 - 2x \qquad f_y = 4 - 8y$$

**Passo 1 — Derivadas segundas.**

- f_xx: derivar f_x = −2 − 2x em relação a x. O −2 é constante (vira 0) e −2x vira −2. Então **f_xx = −2**.
- f_yy: derivar f_y = 4 − 8y em relação a y. O 4 vira 0 e −8y vira −8. Então **f_yy = −8**.
- f_xy: derivar f_x = −2 − 2x em relação a y. Não tem y nenhum ali, então tudo vira 0. **f_xy = 0**.

**Passo 2 — Hessiana:**

$$H = \begin{bmatrix} -2 & 0 \\ 0 & -8 \end{bmatrix}$$

**Passo 3 — Substituir o ponto.** Aqui as derivadas segundas são só números (não têm x nem y), então H é a mesma em qualquer ponto. Não há nada para substituir.

**Passo 4 — Determinantes:**

$$|H_1| = f_{xx} = -2$$

$$|H| = (-2)(-8) - (0)(0) = 16 - 0 = 16$$

**Passo 5 — Regra.** |H| = 16 é positivo, então é máximo ou mínimo. Como |H₁| = −2 é negativo, é **máximo**.

**Valor no ponto:** f(−1, 1/2) = 9 − 2(−1) + 4(1/2) − (−1)² − 4(1/2)² = 9 + 2 + 2 − 1 − 1 = 11.

## Item b) f(x, y) = x³y − 12x² − 8y

**Resposta: (2, 4) é ponto de sela, com f = −48.**

**Ponto crítico da Questão 1:** (2, 4).

**Derivadas primeiras:**

$$f_x = 3x^2 y - 24x \qquad f_y = x^3 - 8$$

**Passo 1 — Derivadas segundas.**

- f_xx: derivar f_x = 3x²y − 24x em relação a x, com y parado. 3x²y vira 3·2x·y = 6xy; −24x vira −24. Então **f_xx = 6xy − 24**.
- f_yy: derivar f_y = x³ − 8 em relação a y. Não tem y, então tudo vira 0. **f_yy = 0**.
- f_xy: derivar f_x = 3x²y − 24x em relação a y, com x parado. 3x²y vira 3x² (o y some, como a derivada de 5y é 5); −24x não tem y e vira 0. **f_xy = 3x²**.
- Conferência: derivar f_y = x³ − 8 em relação a x também dá 3x². Bateu.

**Passo 2 — Hessiana (geral):**

$$H = \begin{bmatrix} 6xy - 24 & 3x^2 \\ 3x^2 & 0 \end{bmatrix}$$

**Passo 3 — Substituir x = 2 e y = 4:**

- f_xx = 6(2)(4) − 24 = 48 − 24 = 24
- f_yy = 0
- f_xy = 3(2)² = 3 · 4 = 12

$$H(2, 4) = \begin{bmatrix} 24 & 12 \\ 12 & 0 \end{bmatrix}$$

**Passo 4 — Determinantes:**

$$|H_1| = 24$$

$$|H| = (24)(0) - (12)(12) = 0 - 144 = -144$$

**Passo 5 — Regra.** |H| = −144 é negativo, então é **ponto de sela**. Repare que não importa |H₁| ser positivo: com |H| negativo, a resposta já é sela.

**Valor no ponto:** f(2, 4) = 2³·4 − 12·2² − 8·4 = 32 − 48 − 32 = −48.

## Item c) f(x, y) = y³ + 3x²y − 6x² − 6y² + 2

**Resposta: (0, 0) é máximo (f = 2); (0, 4) é mínimo (f = −30); (2, 2) e (−2, 2) são pontos de sela (f = −14).**

**Pontos críticos da Questão 1:** (0, 0), (0, 4), (2, 2) e (−2, 2).

**Derivadas primeiras:**

$$f_x = 6xy - 12x \qquad f_y = 3y^2 + 3x^2 - 12y$$

**Passo 1 — Derivadas segundas** (calculadas uma vez só, servem para os 4 pontos).

- f_xx: derivar f_x = 6xy − 12x em relação a x, com y parado. 6xy vira 6y; −12x vira −12. **f_xx = 6y − 12**.
- f_yy: derivar f_y = 3y² + 3x² − 12y em relação a y, com x parado. 3y² vira 6y; 3x² é constante e vira 0; −12y vira −12. **f_yy = 6y − 12**.
- f_xy: derivar f_x = 6xy − 12x em relação a y, com x parado. 6xy vira 6x; −12x vira 0. **f_xy = 6x**.
- Conferência: derivar f_y em relação a x: só o 3x² tem x, e vira 6x. Bateu.

**Passo 2 — Hessiana (geral):**

$$H = \begin{bmatrix} 6y - 12 & 6x \\ 6x & 6y - 12 \end{bmatrix}$$

Agora repetimos os passos 3, 4 e 5 para cada ponto.

### Ponto (0, 0)

**Substituir x = 0, y = 0:** f_xx = 6(0) − 12 = −12; f_yy = −12; f_xy = 6(0) = 0.

$$H(0, 0) = \begin{bmatrix} -12 & 0 \\ 0 & -12 \end{bmatrix} \qquad |H_1| = -12 \qquad |H| = (-12)(-12) - 0^2 = 144$$

**Regra:** |H| = 144 > 0 e |H₁| = −12 < 0 → **máximo**. Valor: f(0, 0) = 0 + 0 − 0 − 0 + 2 = **2**.

### Ponto (0, 4)

**Substituir x = 0, y = 4:** f_xx = 6(4) − 12 = 12; f_yy = 12; f_xy = 6(0) = 0.

$$H(0, 4) = \begin{bmatrix} 12 & 0 \\ 0 & 12 \end{bmatrix} \qquad |H_1| = 12 \qquad |H| = (12)(12) - 0^2 = 144$$

**Regra:** |H| = 144 > 0 e |H₁| = 12 > 0 → **mínimo**. Valor: f(0, 4) = 4³ + 0 − 0 − 6(16) + 2 = 64 − 96 + 2 = **−30**.

### Ponto (2, 2)

**Substituir x = 2, y = 2:** f_xx = 6(2) − 12 = 0; f_yy = 0; f_xy = 6(2) = 12.

$$H(2, 2) = \begin{bmatrix} 0 & 12 \\ 12 & 0 \end{bmatrix} \qquad |H_1| = 0 \qquad |H| = (0)(0) - (12)(12) = -144$$

**Regra:** |H| = −144 < 0 → **ponto de sela**. (|H₁| = 0 não atrapalha: quando |H| é negativo, a resposta já é sela.) Valor: f(2, 2) = 8 + 3(4)(2) − 6(4) − 6(4) + 2 = 8 + 24 − 24 − 24 + 2 = **−14**.

### Ponto (−2, 2)

**Substituir x = −2, y = 2:** f_xx = 0; f_yy = 0; f_xy = 6(−2) = −12.

$$H(-2, 2) = \begin{bmatrix} 0 & -12 \\ -12 & 0 \end{bmatrix} \qquad |H| = (0)(0) - (-12)(-12) = 0 - 144 = -144$$

**Regra:** |H| = −144 < 0 → **ponto de sela**. Atenção ao sinal: (−12)·(−12) = +144, e depois subtraímos, ficando −144. Valor: como x aparece só ao quadrado em f, f(−2, 2) = f(2, 2) = **−14**.

## Item d) f(x, y) = xy(1 − x − y)

**Resposta: (0, 0), (1, 0) e (0, 1) são pontos de sela (f = 0); (1/3, 1/3) é máximo (f = 1/27).**

**Pontos críticos da Questão 1:** (0, 0), (1, 0), (0, 1) e (1/3, 1/3).

**Antes de derivar, expanda:** f = xy − x²y − xy². Fica bem mais fácil.

**Derivadas primeiras:**

$$f_x = y - 2xy - y^2 \qquad f_y = x - x^2 - 2xy$$

**Passo 1 — Derivadas segundas.**

- f_xx: derivar f_x = y − 2xy − y² em relação a x, com y parado. O y vira 0; −2xy vira −2y; −y² vira 0. **f_xx = −2y**.
- f_yy: derivar f_y = x − x² − 2xy em relação a y, com x parado. O x vira 0; −x² vira 0; −2xy vira −2x. **f_yy = −2x**.
- f_xy: derivar f_x = y − 2xy − y² em relação a y, com x parado. O y vira 1; −2xy vira −2x; −y² vira −2y. **f_xy = 1 − 2x − 2y**.
- Conferência: derivar f_y = x − x² − 2xy em relação a x dá 1 − 2x − 2y. Bateu.

**Passo 2 — Hessiana (geral):**

$$H = \begin{bmatrix} -2y & 1 - 2x - 2y \\ 1 - 2x - 2y & -2x \end{bmatrix}$$

### Ponto (0, 0)

**Substituir:** f_xx = −2(0) = 0; f_yy = −2(0) = 0; f_xy = 1 − 0 − 0 = 1.

$$H(0, 0) = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} \qquad |H| = (0)(0) - (1)(1) = -1$$

**Regra:** |H| = −1 < 0 → **ponto de sela**. f(0, 0) = 0.

### Ponto (1, 0)

**Substituir x = 1, y = 0:** f_xx = −2(0) = 0; f_yy = −2(1) = −2; f_xy = 1 − 2(1) − 2(0) = −1.

$$H(1, 0) = \begin{bmatrix} 0 & -1 \\ -1 & -2 \end{bmatrix} \qquad |H| = (0)(-2) - (-1)(-1) = 0 - 1 = -1$$

**Regra:** |H| = −1 < 0 → **ponto de sela**. f(1, 0) = 1·0·(1 − 1 − 0) = 0.

### Ponto (0, 1)

**Substituir x = 0, y = 1:** f_xx = −2(1) = −2; f_yy = −2(0) = 0; f_xy = 1 − 0 − 2(1) = −1.

$$H(0, 1) = \begin{bmatrix} -2 & -1 \\ -1 & 0 \end{bmatrix} \qquad |H| = (-2)(0) - (-1)(-1) = 0 - 1 = -1$$

**Regra:** |H| = −1 < 0 → **ponto de sela**. f(0, 1) = 0.

### Ponto (1/3, 1/3)

**Substituir x = 1/3, y = 1/3:**

- f_xx = −2(1/3) = −2/3
- f_yy = −2(1/3) = −2/3
- f_xy = 1 − 2/3 − 2/3 = 3/3 − 4/3 = −1/3

$$H\left(\tfrac{1}{3}, \tfrac{1}{3}\right) = \begin{bmatrix} -\tfrac{2}{3} & -\tfrac{1}{3} \\ -\tfrac{1}{3} & -\tfrac{2}{3} \end{bmatrix}$$

$$|H_1| = -\tfrac{2}{3} \qquad |H| = \left(-\tfrac{2}{3}\right)\left(-\tfrac{2}{3}\right) - \left(-\tfrac{1}{3}\right)\left(-\tfrac{1}{3}\right) = \tfrac{4}{9} - \tfrac{1}{9} = \tfrac{3}{9} = \tfrac{1}{3}$$

**Regra:** |H| = 1/3 > 0 e |H₁| = −2/3 < 0 → **máximo**.

**Valor:** f(1/3, 1/3) = (1/3)(1/3)(1 − 1/3 − 1/3) = (1/9)(1/3) = **1/27**.

## Item e) f(x, y) = x³ − 12xy + 8y³

**Resposta: (0, 0) é ponto de sela (f = 0); (2, 1) é mínimo (f = −8).**

**Pontos críticos da Questão 1:** (0, 0) e (2, 1).

**Derivadas primeiras:**

$$f_x = 3x^2 - 12y \qquad f_y = -12x + 24y^2$$

**Passo 1 — Derivadas segundas.**

- f_xx: derivar f_x = 3x² − 12y em relação a x. 3x² vira 6x; −12y vira 0. **f_xx = 6x**.
- f_yy: derivar f_y = −12x + 24y² em relação a y. −12x vira 0; 24y² vira 48y. **f_yy = 48y**.
- f_xy: derivar f_x = 3x² − 12y em relação a y. 3x² vira 0; −12y vira −12. **f_xy = −12**.
- Conferência: derivar f_y = −12x + 24y² em relação a x também dá −12. Bateu.

**Passo 2 — Hessiana (geral):**

$$H = \begin{bmatrix} 6x & -12 \\ -12 & 48y \end{bmatrix}$$

### Ponto (0, 0)

**Substituir:** f_xx = 6(0) = 0; f_yy = 48(0) = 0; f_xy = −12.

$$H(0, 0) = \begin{bmatrix} 0 & -12 \\ -12 & 0 \end{bmatrix} \qquad |H| = (0)(0) - (-12)(-12) = 0 - 144 = -144$$

**Regra:** |H| = −144 < 0 → **ponto de sela**. f(0, 0) = 0.

### Ponto (2, 1)

**Substituir x = 2, y = 1:** f_xx = 6(2) = 12; f_yy = 48(1) = 48; f_xy = −12.

$$H(2, 1) = \begin{bmatrix} 12 & -12 \\ -12 & 48 \end{bmatrix}$$

$$|H_1| = 12 \qquad |H| = (12)(48) - (-12)(-12) = 576 - 144 = 432$$

**Regra:** |H| = 432 > 0 e |H₁| = 12 > 0 → **mínimo**.

**Valor:** f(2, 1) = 2³ − 12(2)(1) + 8(1)³ = 8 − 24 + 8 = **−8**.

## Resumo final e erros comuns

| Item | Ponto | f_xx | f_yy | f_xy | \|H\| | Classificação | f no ponto |
|---|---|---|---|---|---|---|---|
| a | (−1, 1/2) | −2 | −8 | 0 | 16 | máximo | 11 |
| b | (2, 4) | 24 | 0 | 12 | −144 | sela | −48 |
| c | (0, 0) | −12 | −12 | 0 | 144 | máximo | 2 |
| c | (0, 4) | 12 | 12 | 0 | 144 | mínimo | −30 |
| c | (2, 2) | 0 | 0 | 12 | −144 | sela | −14 |
| c | (−2, 2) | 0 | 0 | −12 | −144 | sela | −14 |
| d | (0, 0) | 0 | 0 | 1 | −1 | sela | 0 |
| d | (1, 0) | 0 | −2 | −1 | −1 | sela | 0 |
| d | (0, 1) | −2 | 0 | −1 | −1 | sela | 0 |
| d | (1/3, 1/3) | −2/3 | −2/3 | −1/3 | 1/3 | máximo | 1/27 |
| e | (0, 0) | 0 | 0 | −12 | −144 | sela | 0 |
| e | (2, 1) | 12 | 48 | −12 | 432 | mínimo | −8 |

**Erros comuns:**

1. **Olhar f_xx antes de |H|.** A ordem certa é: primeiro o sinal de |H|. Se for negativo, já é sela e acabou.
2. **Errar o sinal de (f_xy)².** Quando f_xy é negativo, (−12)·(−12) = +144. Esse número é sempre subtraído, então o termo cruzado sempre "puxa" |H| para baixo.
3. **Esquecer de substituir o ponto.** Calcule |H| com números, depois de trocar x e y pelos valores do ponto crítico.
4. **Confundir f_xy com f_xx.** f_xy é derivar f_x em relação a **y**. Use a conferência (derivar f_y em relação a x) para pegar erros.
5. **Achar que f_xx = 0 impede a conclusão.** Nos pontos (2, 2) do item c e (0, 0) dos itens d e e, f_xx = 0, mas |H| < 0 já resolve: sela.
