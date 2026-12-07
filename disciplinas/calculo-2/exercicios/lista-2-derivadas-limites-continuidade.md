# Cálculo I — Lista de Exercícios 2

Derivadas • Reta tangente • Limites • Limites laterais • Limites no infinito • Continuidade

---

## Derivada pela definição
Use sempre: m = lim(h→0) [f(x+h) − f(x)]/h

**1.** f(x) = x² − 5x

**2.** f(x) = 4x² + 2

**3.** f(x) = x² + x − 6

## Taxa de variação média e reta tangente

**4.** Ache a taxa de variação média de f(x) = x² − 1 no intervalo [1, 3].

**5.** Escreva a equação da reta tangente a f(x) = x² no ponto x = −2.
(Derivada de x² é 2x.)

**6.** Escreva a equação da reta tangente a f(x) = x² − 4x no ponto x = 1.
(Derivada de x² − 4x é 2x − 4.)

## Limites

**7.** lim (x→2) (3x − 4)/(x + 1)

**8.** lim (x→5) (x² − 25)/(x − 5)   *(0/0 → fatorar)*

**9.** lim (x→1) (x² + 2x − 3)/(x − 1)   *(0/0 → fatorar)*

**10.** lim (x→9) (√x − 3)/(x − 9)   *(0/0 → racionalizar)*

**11.** lim (x→−3) (x + 3)/(x² − 9)   *(0/0 → fatorar)*

## Limites laterais e continuidade

**12.** Para a função abaixo, calcule os limites laterais em x = 1 e diga se o limite existe:
$$f(x) = \begin{cases} 2x, & x < 1 \\ x + 3, & x \ge 1 \end{cases}$$

**13.** A função abaixo é contínua em x = 2? Justifique pelas três condições.
$$g(x) = \begin{cases} x^2, & x \ne 2 \\ 5, & x = 2 \end{cases}$$

## Limites no infinito

**14.** lim (x→+∞) (7x³ − x)/(2x³ + 5)

**15.** lim (x→+∞) (4x² + 1)/(x³ − x)

**16.** lim (x→+∞) (x⁴ − 2x)/(3x² + 6)

---

## Gabarito

**1.** f(x+h) = (x+h)² − 5(x+h) = x² + 2xh + h² − 5x − 5h.
Subtraindo f(x): 2xh + h² − 5h. Dividindo por h: 2x + h − 5. Limite h→0: **2x − 5**

**2.** f(x+h) = 4(x+h)² + 2 = 4x² + 8xh + 4h² + 2.
Subtraindo f(x): 8xh + 4h². Dividindo por h: 8x + 4h. Limite: **8x**

**3.** f(x+h) = (x+h)² + (x+h) − 6 = x² + 2xh + h² + x + h − 6.
Subtraindo f(x): 2xh + h² + h. Dividindo por h: 2x + h + 1. Limite: **2x + 1**

**4.** (f(3) − f(1))/(3 − 1) = (8 − 0)/2 = **4**

**5.** m = 2·(−2) = −4; ponto (−2, 4): y − 4 = −4(x + 2) → **y = −4x − 4**

**6.** m = 2·1 − 4 = −2; ponto (1, −3): y + 3 = −2(x − 1) → **y = −2x − 1**

**7.** substituição direta: (6 − 4)/(2 + 1) = 2/3 = **≈ 0,667**

**8.** (x−5)(x+5)/(x−5) = x + 5 → **10**

**9.** (x+3)(x−1)/(x−1) = x + 3 → **4**

**10.** racionalizando por (√x + 3): (x−9)/[(x−9)(√x+3)] = 1/(√x+3) → 1/(3+3) = **1/6**

**11.** (x+3)/[(x+3)(x−3)] = 1/(x−3) → 1/(−3−3) = **−1/6**

**12.** lim (x→1⁻) = 2·1 = 2; lim (x→1⁺) = 1 + 3 = 4. Laterais diferentes → **o limite não existe**.

**13.** lim (x→2) g(x) = 2² = 4 (o limite ignora o ponto isolado). Mas g(2) = 5. Como 4 ≠ 5, **é descontínua em x = 2** (o limite existe, mas não coincide com o valor da função).

**14.** graus iguais (3 e 3): razão dos termos de maior grau, 7x³/2x³ = **7/2**

**15.** grau do denominador (3) maior que o do numerador (2): 4x²/x³ = 4/x → **0**

**16.** grau do numerador (4) maior que o do denominador (2): x⁴/3x² = x²/3 → **+∞**

---

### Dica de padrão nos limites no infinito
Compare os maiores graus de cima e de baixo:
- graus **iguais** → o limite é a razão dos coeficientes (ex.: 7/2)
- grau de **baixo maior** → o limite é **0**
- grau de **cima maior** → vai para **±∞**
