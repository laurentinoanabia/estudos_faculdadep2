# Cálculo I — Reta Tangente, Derivadas, Limites e Continuidade

---

## 1. Reta tangente e coeficiente angular

- **Equação da reta** que passa por um ponto (x₁, y₁): **y − y₁ = m(x − x₁)**
- Forma reduzida: **y = mx + n** (m = coeficiente angular / inclinação; n = onde corta o eixo y)
- **Coeficiente angular** entre dois pontos (x₁, y₁) e (x₂, y₂):

$$m = \frac{y_2 - y_1}{x_2 - x_1}$$

---

## 2. Taxa de variação média

Mede o quanto *y* varia em relação a *x* dentro de um intervalo [x, x+h]. É a **inclinação da reta secante** que liga dois pontos da curva:

$$\text{TVM} = \frac{f(x+h) - f(x)}{h}, \quad h \neq 0$$

**Exemplo (p(x) = x², intervalo [1,2]):**
$$\frac{p(2) - p(1)}{2 - 1} = \frac{4 - 1}{1} = 3$$
Reta pela variação, passando por (1,1): y − 1 = 3(x − 1) → **y = 3x − 2**

---

## 3. Derivada (taxa de variação instantânea)

Quando h → 0, a reta secante "vira" a **reta tangente**. O coeficiente angular dessa tangente é a **derivada**:

$$m = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

**Exemplo — f(x) = x² − 2x + 1:**
$$\lim_{h\to 0}\frac{(x+h)^2 - 2(x+h) + 1 - (x^2 - 2x + 1)}{h} = \lim_{h\to 0}\frac{2xh + h^2 - 2h}{h} = \lim_{h\to 0}(2x + h - 2) = \boxed{2x - 2}$$

**Exemplo — f(x) = 2x² − 4:**
$$\lim_{h\to 0}\frac{2(x+h)^2 - 4 - (2x^2 - 4)}{h} = \lim_{h\to 0}\frac{4xh + 2h^2}{h} = \lim_{h\to 0}(4x + 2h) = \boxed{4x}$$

> Ideia central: **derivada = inclinação da tangente = taxa de variação instantânea**.

---

## 4. Limites — noção intuitiva

**lim (x→a) f(x) = L** significa: quando *x* se aproxima de *a*, o valor de *f(x)* se aproxima de *L* (sem necessariamente chegar em *a*).

Da tabela: quanto mais x se aproxima de 2, mais (x+1) se aproxima de 3.
$$\lim_{x\to 2}(x+1) = 3$$

---

## 5. Limites laterais

- **lim (x→a⁻)** → aproximação pela **esquerda**
- **lim (x→a⁺)** → aproximação pela **direita**

**Regra de existência:** o limite existe **se e somente se** os dois laterais forem **iguais**.

$$\lim_{x\to a}f(x) = L \iff \lim_{x\to a^-}f(x) = \lim_{x\to a^+}f(x) = L$$

**Exemplo (função por partes):**
$$h(x) = \begin{cases} x^2, & x < 2 \\ 3, & x = 2 \\ 1, & x > 2 \end{cases}$$
- lim (x→2⁻) h(x) = 4  (vem de x²)
- lim (x→2⁺) h(x) = 1  (vem do valor 1)
- **lim (x→2) h(x) não existe** — os laterais são diferentes.

---

## 6. Como calcular limites

**a) Substituição direta** (funciona em polinômios e racionais quando o denominador ≠ 0):
$$\lim_{x\to 5}\frac{x+3}{x+6} = \frac{8}{11}$$

**b) Constante multiplicando sai do limite:**
$$\lim_{t\to -1} 3(2t-1)^5 = 3\cdot(-3)^5 = -729$$

**c) Indeterminação 0/0 → fatorar ou racionalizar:**
$$\lim_{x\to 2}\frac{x-2}{x^2-4} = \lim_{x\to 2}\frac{x-2}{(x+2)(x-2)} = \lim_{x\to 2}\frac{1}{x+2} = \frac{1}{4}$$

$$\lim_{t\to 1}\frac{\sqrt{t}-1}{t-1} = \lim_{t\to 1}\frac{(\sqrt{t}-1)(\sqrt{t}+1)}{(t-1)(\sqrt{t}+1)} = \lim_{t\to 1}\frac{1}{\sqrt{t}+1} = \frac{1}{2}$$

**d) Raízes e potências** passam para dentro:
$$\lim_{x\to 0}(2x-8)^{1/3} = (-8)^{1/3} = -2$$

---

## 7. Limites no infinito

Comportamento quando x cresce/decresce sem parar:
- lim (x→+∞) x = +∞  •  lim (x→−∞) x = −∞  •  lim (x→−∞) x² = +∞

**Função racional:** dominam os termos de **maior grau** do numerador e denominador:
$$\lim_{x\to +\infty}\frac{x^3 - x + 2x^2 + 1}{4x^2 - x} = \lim_{x\to +\infty}\frac{x^3}{4x^2} = \lim_{x\to +\infty}\frac{x}{4} = +\infty$$

**1/x perto de zero:** cresce sem limite (assíntota vertical) — à medida que x→0⁺, 1/x → +∞.

---

## 8. Continuidade e descontinuidade

Uma função *f* é **contínua** em um ponto *c* se, e somente se:

$$\lim_{x\to c} f(x) = f(c)$$

Ou seja, precisam valer as **três** condições:
1. f(c) existe;
2. o limite lim (x→c) f(x) existe (laterais iguais);
3. os dois valores coincidem.

Se qualquer uma falhar, *f* é **descontínua** em *c*.

> Exemplo típico: p(x) com lim (x→2) p(x) = 4 mas p(2) = 3 → limite existe, mas há descontinuidade (o valor "pula").

---

# Questões

**1.** Use a definição de derivada, m = lim(h→0) [f(x+h) − f(x)]/h, para f(x) = x² + 3x.

**2.** Determine a taxa de variação média de f(x) = x³ + 1 no intervalo [0, 1].

**3.** Escreva a equação da reta tangente a f(x) = x² no ponto x = 3.
(Dica: a derivada de x² é 2x; use o coeficiente angular nesse ponto.)

**4.** Para a função abaixo, calcule os limites laterais em t = 0 e diga se o limite existe:
$$g(t) = \begin{cases} t, & -3 \le t < 0 \\ t+1, & 0 < t \le 3 \end{cases}$$

**5.** Calcule: lim (x→3) (2x + 1)/(x − 1)

**6.** Calcule: lim (x→3) (x² − 9)/(x − 3)   *(indeterminação 0/0)*

**7.** Calcule: lim (x→4) (√x − 2)/(x − 4)   *(racionalize)*

**8.** Calcule: lim (x→+∞) (5x² − 2x)/(3x² + 7)

**9.** A função abaixo é contínua em x = 0? Justifique pelas três condições.
$$h(x) = \begin{cases} x^2 + 1, & x < 0 \\ 2, & x = 0 \\ x + 1, & x > 0 \end{cases}$$

**10.** Calcule: lim (t→−1) 4(3t − 2)³

---

## Gabarito

1. **2x + 3**
2. (p(1) − p(0))/1 = (2 − 1)/1 = **3**
3. m = 2·3 = 6; ponto (3,9): y − 9 = 6(x − 3) → **y = 6x − 9**
4. lim (t→0⁻) = 0; lim (t→0⁺) = 1. Laterais diferentes → **o limite não existe**.
5. (2·3 + 1)/(3 − 1) = 7/2 = **3,5**
6. (x−3)(x+3)/(x−3) = x + 3 → **6**
7. Racionalizando por (√x + 2): 1/(√x + 2) → 1/4 = **0,25**
8. termos de maior grau: 5x²/3x² = **5/3**
9. lim (x→0⁻) = 1; lim (x→0⁺) = 1 → limite existe e vale 1. Mas h(0) = 2. Como 1 ≠ 2, **é descontínua em x = 0**.
10. 4·(−5)³ = 4·(−125) = **−500**
