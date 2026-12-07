# MAPE I — Lista 6: Resolução completa

11 nov. 2026 · Ana Beatriz Laurentino

Otimização em funções de duas ou mais variáveis — resoluções passo a passo, com a justificativa de cada etapa.

> A Questão 2 também tem uma versão mais detalhada, item por item: [`lista-6-questao-2-passo-a-passo.md`](lista-6-questao-2-passo-a-passo.md).

## Como resolver: o roteiro geral

Com duas ou mais variáveis, a lógica é a mesma de uma variável: zerar as derivadas (agora parciais) e depois olhar a "curvatura", que agora é dada pela matriz Hessiana.

**Passo 1 — Condições de primeira ordem (CPO).** Todas as derivadas parciais iguais a zero, resolvidas como um sistema:

$$f_x(x, y) = \frac{\partial f}{\partial x} = 0 \qquad f_y(x, y) = \frac{\partial f}{\partial y} = 0$$

Dica para sistemas não lineares: fatorar cada equação e usar "produto igual a zero" (A · B = 0 ⇒ A = 0 ou B = 0), separando em casos. Cada combinação de casos pode gerar um ponto crítico.

**Passo 2 — Condições de segunda ordem (Hessiana).** Para duas variáveis, a Hessiana e seus menores principais líderes são:

$$H = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix} \qquad |H_1| = f_{xx} \qquad |H_2| = |H| = f_{xx} f_{yy} - (f_{xy})^2$$

(Pelo Teorema de Young, as derivadas cruzadas são iguais: f_xy = f_yx.) Avaliamos no ponto crítico e aplicamos a regra:

| Sinais no ponto crítico | Classificação |
|---|---|
| \|H₁\| > 0 e \|H\| > 0 (H positiva definida) | mínimo relativo |
| \|H₁\| < 0 e \|H\| > 0 (H negativa definida) | máximo relativo |
| \|H\| < 0 | ponto de sela |
| \|H\| = 0 | teste inconclusivo |

**Para n variáveis** (Questão 3) a regra se generaliza: mínimo se todos os menores principais líderes forem positivos (+, +, +, …); máximo se os sinais alternarem começando por negativo (−, +, −, …).

**Ponto de sela:** é mínimo numa direção e máximo em outra, como o centro de uma sela de cavalo. Por isso não é nem máximo nem mínimo.

## Questão 1 — Pontos críticos (condições de primeira ordem)

### 1a) f(x, y) = 9 − 2x + 4y − x² − 4y²

As variáveis aparecem separadas (não há termo xy), então cada equação tem uma só incógnita:

$$f_x = -2 - 2x = 0 \;\Rightarrow\; x = -1 \qquad f_y = 4 - 8y = 0 \;\Rightarrow\; y = \tfrac{1}{2}$$

**Ponto crítico:** (−1, 1/2), com f(−1, 1/2) = 9 + 2 + 2 − 1 − 1 = **11**.

### 1b) f(x, y) = x³y − 12x² − 8y

$$f_x = 3x^2 y - 24x = 3x(xy - 8) = 0 \qquad f_y = x^3 - 8 = 0$$

A segunda equação dá direto x³ = 8, logo **x = 2**. Substituindo na primeira:

$$3(2)(2y - 8) = 0 \;\Rightarrow\; 2y = 8 \;\Rightarrow\; y = 4$$

(O caso x = 0 da primeira equação é impossível, pois a segunda exige x = 2.)

**Ponto crítico:** (2, 4), com f(2, 4) = 8·4 − 12·4 − 8·4 = 32 − 48 − 32 = **−48**.

### 1c) f(x, y) = y³ + 3x²y − 6x² − 6y² + 2

$$f_x = 6xy - 12x = 6x(y - 2) = 0 \qquad f_y = 3y^2 + 3x^2 - 12y = 0$$

A primeira equação dá dois casos: x = 0 ou y = 2.

**Caso 1: x = 0.** Na segunda: 3y² − 12y = 3y(y − 4) = 0, logo y = 0 ou y = 4. Pontos (0, 0) e (0, 4).

**Caso 2: y = 2.** Na segunda: 3(4) + 3x² − 24 = 0 ⇒ 3x² = 12 ⇒ x² = 4, logo x = 2 ou x = −2. Pontos (2, 2) e (−2, 2).

| Ponto crítico | Valor de f |
|---|---|
| (0, 0) | 2 |
| (0, 4) | 64 − 96 + 2 = −30 |
| (2, 2) | 8 + 24 − 24 − 24 + 2 = −14 |
| (−2, 2) | 8 + 24 − 24 − 24 + 2 = −14 |

### 1d) f(x, y) = xy(1 − x − y)

Primeiro expandimos: f = xy − x²y − xy². Depois derivamos e fatoramos:

$$f_x = y - 2xy - y^2 = y(1 - 2x - y) = 0 \qquad f_y = x - x^2 - 2xy = x(1 - x - 2y) = 0$$

Cada equação tem dois fatores, então há 2 × 2 = 4 combinações:

| Fator de f_x | Fator de f_y | Resolvendo | Ponto |
|---|---|---|---|
| y = 0 | x = 0 | imediato | (0, 0) |
| y = 0 | 1 − x − 2y = 0 | 1 − x = 0 ⇒ x = 1 | (1, 0) |
| 1 − 2x − y = 0 | x = 0 | 1 − y = 0 ⇒ y = 1 | (0, 1) |
| 1 − 2x − y = 0 | 1 − x − 2y = 0 | sistema linear (abaixo) | (1/3, 1/3) |

O último caso: 2x + y = 1 e x + 2y = 1. Subtraindo uma da outra, x − y = 0, logo x = y. Então 3x = 1 e x = y = 1/3.

**Valores:** f = 0 nos três primeiros pontos (um dos fatores x, y ou 1 − x − y é zero) e f(1/3, 1/3) = (1/3)(1/3)(1/3) = **1/27**.

### 1e) f(x, y) = x³ − 12xy + 8y³

$$f_x = 3x^2 - 12y = 0 \;\Rightarrow\; y = \frac{x^2}{4} \qquad f_y = -12x + 24y^2 = 0 \;\Rightarrow\; x = 2y^2$$

Substituímos x = 2y² na primeira:

$$y = \frac{(2y^2)^2}{4} = \frac{4y^4}{4} = y^4 \;\Rightarrow\; y^4 - y = 0 \;\Rightarrow\; y(y^3 - 1) = 0$$

Logo y = 0 (e x = 0) ou y = 1 (e x = 2·1² = 2).

**Pontos críticos:** (0, 0), com f = 0, e (2, 1), com f(2, 1) = 8 − 24 + 8 = **−8**.

## Questão 2 — Classificação pela Hessiana

Em cada item: calculamos as derivadas segundas, montamos H, avaliamos em cada ponto crítico e aplicamos a regra do roteiro (|H₁| = f_xx e |H| = f_xx·f_yy − (f_xy)²).

### 2a) f = 9 − 2x + 4y − x² − 4y²

$$f_{xx} = -2 \qquad f_{yy} = -8 \qquad f_{xy} = 0 \qquad H = \begin{bmatrix} -2 & 0 \\ 0 & -8 \end{bmatrix}$$

$$|H_1| = -2 < 0 \qquad |H| = (-2)(-8) - 0^2 = 16 > 0$$

**Conclusão:** H é negativa definida, então **(−1, 1/2) é ponto de máximo**, com f = 11. Como as derivadas segundas são constantes, a função é côncava em todo o plano e esse máximo é também global.

### 2b) f = x³y − 12x² − 8y

$$f_{xx} = 6xy - 24 \qquad f_{yy} = 0 \qquad f_{xy} = 3x^2$$

No ponto (2, 4): f_xx = 6(2)(4) − 24 = 24, f_yy = 0, f_xy = 3(4) = 12.

$$H(2, 4) = \begin{bmatrix} 24 & 12 \\ 12 & 0 \end{bmatrix} \qquad |H| = 24 \cdot 0 - 12^2 = -144 < 0$$

**Conclusão:** |H| < 0, então **(2, 4) é ponto de sela** (f = −48).

### 2c) f = y³ + 3x²y − 6x² − 6y² + 2

$$f_{xx} = 6y - 12 \qquad f_{yy} = 6y - 12 \qquad f_{xy} = 6x$$

| Ponto | f_xx | f_yy | f_xy | \|H\| = f_xx·f_yy − (f_xy)² | Classificação | f |
|---|---|---|---|---|---|---|
| (0, 0) | −12 | −12 | 0 | 144 > 0 | **máximo** (f_xx < 0) | 2 |
| (0, 4) | 12 | 12 | 0 | 144 > 0 | **mínimo** (f_xx > 0) | −30 |
| (2, 2) | 0 | 0 | 12 | −144 < 0 | **sela** | −14 |
| (−2, 2) | 0 | 0 | −12 | −144 < 0 | **sela** | −14 |

### 2d) f = xy(1 − x − y) = xy − x²y − xy²

Derivando f_x = y − 2xy − y² e f_y = x − x² − 2xy mais uma vez:

$$f_{xx} = -2y \qquad f_{yy} = -2x \qquad f_{xy} = 1 - 2x - 2y$$

| Ponto | f_xx | f_yy | f_xy | \|H\| | Classificação | f |
|---|---|---|---|---|---|---|
| (0, 0) | 0 | 0 | 1 | 0 − 1 = −1 < 0 | **sela** | 0 |
| (1, 0) | 0 | −2 | −1 | 0 − 1 = −1 < 0 | **sela** | 0 |
| (0, 1) | −2 | 0 | −1 | 0 − 1 = −1 < 0 | **sela** | 0 |
| (1/3, 1/3) | −2/3 | −2/3 | −1/3 | 4/9 − 1/9 = 1/3 > 0 | **máximo** (f_xx < 0) | 1/27 |

Cálculo do f_xy em (1/3, 1/3): 1 − 2/3 − 2/3 = −1/3.

### 2e) f = x³ − 12xy + 8y³

$$f_{xx} = 6x \qquad f_{yy} = 48y \qquad f_{xy} = -12$$

| Ponto | f_xx | f_yy | f_xy | \|H\| | Classificação | f |
|---|---|---|---|---|---|---|
| (0, 0) | 0 | 0 | −12 | 0 − 144 = −144 < 0 | **sela** | 0 |
| (2, 1) | 12 | 48 | −12 | 576 − 144 = 432 > 0 | **mínimo** (f_xx > 0) | −8 |

## Questão 3 — Função de três variáveis

O ponto crítico é (x₁, x₂, x₃) = (0, 0, 0), com **z\* = 0**, e ele é um **mínimo**.

$$z = x_1^2 + 3x_2^2 - 3x_1 x_2 + 4x_2 x_3 + 6x_3^2$$

**CPO.** Derivamos em relação a cada variável:

$$z_1 = \frac{\partial z}{\partial x_1} = 2x_1 - 3x_2 = 0$$

$$z_2 = \frac{\partial z}{\partial x_2} = -3x_1 + 6x_2 + 4x_3 = 0$$

$$z_3 = \frac{\partial z}{\partial x_3} = 4x_2 + 12x_3 = 0$$

**Resolvendo o sistema.** Da primeira, x₁ = (3/2)x₂. Da terceira, x₃ = −x₂/3. Substituindo na segunda:

$$-3\left(\tfrac{3}{2}x_2\right) + 6x_2 + 4\left(-\tfrac{x_2}{3}\right) = -\tfrac{9}{2}x_2 + 6x_2 - \tfrac{4}{3}x_2 = \tfrac{-27 + 36 - 8}{6}x_2 = \tfrac{1}{6}x_2 = 0$$

Logo x₂ = 0 e, voltando, x₁ = 0 e x₃ = 0. (Outra forma de ver: o sistema é linear e homogêneo e o determinante dos coeficientes, que é o |H| calculado abaixo, vale 4 ≠ 0; então a única solução é a trivial.)

**Ponto crítico:** (0, 0, 0). **Valor ótimo:** z* = z(0, 0, 0) = 0.

**Condições de segunda ordem.** Derivadas segundas: z₁₁ = 2, z₂₂ = 6, z₃₃ = 12, z₁₂ = −3, z₁₃ = 0, z₂₃ = 4.

$$H = \begin{bmatrix} 2 & -3 & 0 \\ -3 & 6 & 4 \\ 0 & 4 & 12 \end{bmatrix}$$

Menores principais líderes:

$$|H_1| = 2 > 0$$

$$|H_2| = \begin{vmatrix} 2 & -3 \\ -3 & 6 \end{vmatrix} = 12 - 9 = 3 > 0$$

Para |H₃| = |H|, expandimos pela primeira linha (cofatores):

$$|H_3| = 2\begin{vmatrix} 6 & 4 \\ 4 & 12 \end{vmatrix} - (-3)\begin{vmatrix} -3 & 4 \\ 0 & 12 \end{vmatrix} + 0 = 2(72 - 16) + 3(-36 - 0) = 112 - 108 = 4 > 0$$

**Conclusão:** os três menores são positivos (+, +, +), então H é positiva definida e **(0, 0, 0) é ponto de mínimo**, com z* = 0. Como H é constante, a função é convexa e esse mínimo é global.

## Questão 4 — Minimização do custo da empresa

O custo é mínimo em **Q₁\* = 0 e Q₂\* = 0**, com **C\* = 0**.

$$C(Q_1, Q_2) = 2Q_1^2 + 2Q_2^2, \qquad Q_1, Q_2 \geq 0$$

### (a) Quantidades que minimizam o custo

**CPO:**

$$\frac{\partial C}{\partial Q_1} = 4Q_1 = 0 \;\Rightarrow\; Q_1^* = 0 \qquad \frac{\partial C}{\partial Q_2} = 4Q_2 = 0 \;\Rightarrow\; Q_2^* = 0$$

O ponto (0, 0) respeita as restrições Q₁, Q₂ ≥ 0, então é um candidato válido.

### (b) Condições de segunda ordem e custo mínimo

Derivadas segundas: C₁₁ = 4, C₂₂ = 4, C₁₂ = 0.

$$H = \begin{bmatrix} 4 & 0 \\ 0 & 4 \end{bmatrix} \qquad |H_1| = 4 > 0 \qquad |H_2| = 4 \cdot 4 - 0^2 = 16 > 0$$

**Conclusão:** H é positiva definida, então (0, 0) é **ponto de mínimo**. Como H não depende de Q₁ nem de Q₂, a função custo é convexa e o mínimo é global.

**Custo mínimo:**

$$C^* = C(0, 0) = 2(0)^2 + 2(0)^2 = 0$$

**Interpretação econômica:** sem custo fixo e sem nenhuma exigência de produção, o jeito mais barato é não produzir nada. O resultado é matematicamente correto, mas economicamente trivial. Em problemas reais de minimização de custo a empresa precisa atingir uma meta (por exemplo, Q₁ + Q₂ = 100); aí o problema passa a ser de otimização com restrição, resolvido pelo método de Lagrange.

## Quadro-resumo das respostas

| Item | Ponto crítico | \|H\| no ponto | Classificação | Valor da função |
|---|---|---|---|---|
| a | (−1, 1/2) | 16 | máximo | 11 |
| b | (2, 4) | −144 | sela | −48 |
| c | (0, 0) | 144 | máximo | 2 |
| c | (0, 4) | 144 | mínimo | −30 |
| c | (2, 2) | −144 | sela | −14 |
| c | (−2, 2) | −144 | sela | −14 |
| d | (0, 0) | −1 | sela | 0 |
| d | (1, 0) | −1 | sela | 0 |
| d | (0, 1) | −1 | sela | 0 |
| d | (1/3, 1/3) | 1/3 | máximo | 1/27 |
| e | (0, 0) | −144 | sela | 0 |
| e | (2, 1) | 432 | mínimo | −8 |
| Q3 | (0, 0, 0) | menores 2, 3, 4 | mínimo | z = 0 |
| Q4 | (0, 0) | 16 | mínimo | C = 0 |
