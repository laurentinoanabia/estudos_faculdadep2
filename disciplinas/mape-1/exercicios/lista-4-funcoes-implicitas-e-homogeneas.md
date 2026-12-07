# Lista 4 — Funções Implícitas e Funções Homogêneas

Matemática Aplicada à Economia I · Ciências Econômicas/UFPB · 2026.2

## Ferramentas usadas

**Teorema da Função Implícita (TFI).** Se F é de classe C¹, F(x₀, y₀) = 0 e F_y(x₀, y₀) ≠ 0, então F(x, y) = 0 define y = g(x) perto de x₀, e a derivada é:

$$g'(x_0) = -\frac{F_x(x_0,y_0)}{F_y(x_0,y_0)}$$

**Função homogênea de grau k:** multiplicar todas as variáveis por t > 0 multiplica a função por tᵏ.

$$f(tx, ty) = t^{k}\, f(x, y)$$

**Teorema de Euler:** se f é homogênea de grau k e diferenciável, então:

$$x\,\frac{\partial f}{\partial x} + y\,\frac{\partial f}{\partial y} = k\, f(x,y)$$

## Questão 1

Equação: F(x, y) = x³y³ − x − y + 1 = 0, no ponto (1, 1). Afirmação: y é função implícita de x perto de (1, 1) e y′(1) = −1.

**Passo 1 — o ponto está na curva?** Calculamos F(1, 1):

$$F(1,1) = 1^3\cdot 1^3 - 1 - 1 + 1 = 0 \quad \checkmark$$

**Passo 2 — derivadas parciais.** Derivamos F em relação a x (tratando y como constante) e em relação a y (tratando x como constante):

$$F_x = 3x^2y^3 - 1 \;\Rightarrow\; F_x(1,1) = 3\cdot 1^2\cdot 1^3 - 1 = 2$$

$$F_y = 3x^3y^2 - 1 \;\Rightarrow\; F_y(1,1) = 3\cdot 1^3\cdot 1^2 - 1 = 2 \neq 0$$

Como F é polinomial (logo C¹) e F_y(1, 1) ≠ 0, o TFI garante que y = g(x) existe perto de (1, 1).

**Passo 3 — derivada de y.**

$$y'(1) = -\frac{F_x(1,1)}{F_y(1,1)} = -\frac{2}{2} = -1$$

**Resposta: a afirmação é VERDADEIRA.**

## Questão 2

F(x₁, x₂, y) = x₁² − x₂² + y³.

**a) Encontrar y com x₁ = 6 e x₂ = 3.** Substituímos em F = 0 e isolamos y:

$$6^2 - 3^2 + y^3 = 0 \;\Rightarrow\; 36 - 9 + y^3 = 0 \;\Rightarrow\; y^3 = -27 \;\Rightarrow\; y = -3$$

**b) Define y como função implícita?** Verificamos as condições do TFI no ponto (6, 3, −3). F é polinomial (C¹), F(6, 3, −3) = 0 pelo item (a), e:

$$F_y = 3y^2 \;\Rightarrow\; F_y(6,3,-3) = 3\cdot(-3)^2 = 27 \neq 0$$

Logo, **sim**: y = y(x₁, x₂) está bem definida perto de (6, 3), com y(6, 3) = −3.

**c) Derivadas parciais de y.** Primeiro as derivadas de F em relação a x₁ e x₂:

$$F_{x_1} = 2x_1 \Rightarrow F_{x_1}(6,3,-3) = 12 \qquad F_{x_2} = -2x_2 \Rightarrow F_{x_2}(6,3,-3) = -6$$

Agora aplicamos a fórmula do TFI, ∂y/∂xᵢ = −F_xᵢ / F_y:

$$\frac{\partial y}{\partial x_1}(6,3) = -\frac{12}{27} = -\frac{4}{9}$$

$$\frac{\partial y}{\partial x_2}(6,3) = -\frac{-6}{27} = \frac{6}{27} = \frac{2}{9}$$

## Questão 3

Método: calcular f(tx, ty) e ver se sai tᵏ · f(x, y). Num polinômio, isso equivale a todos os termos terem o mesmo grau total (soma dos expoentes).

**(a)** f(x, y) = 3x⁵y + 2x²y⁴ − 3x³y³

$$f(tx,ty) = 3t^5x^5\cdot t y + 2t^2x^2\cdot t^4y^4 - 3t^3x^3\cdot t^3y^3 = t^6\left(3x^5y + 2x^2y^4 - 3x^3y^3\right) = t^6 f(x,y)$$

**Homogênea de grau 6** (graus dos termos: 5+1, 2+4, 3+3).

**(b)** f(x, y) = 3x⁵y + 2x²y⁴ − 3x³y⁴

$$f(tx,ty) = t^6\left(3x^5y + 2x^2y^4\right) - t^7\,3x^3y^4$$

Os termos têm graus 6, 6 e 7 (3+4). Não dá para colocar uma única potência de t em evidência, então **não é homogênea**.

**(c)** f(x, y) = x^(1/2) y^(−1/2) + 3x y⁻¹ + 7

$$f(tx,ty) = t^{\frac12 - \frac12}x^{1/2}y^{-1/2} + 3\,t^{1-1}\,x y^{-1} + 7 = t^0 f(x,y)$$

Cada termo tem grau 0 (a constante 7 = 7·t⁰). **Homogênea de grau 0.**

**(d)** f(x, y) = x^(3/4) y^(1/4) + 6x

$$f(tx,ty) = t^{\frac34 + \frac14}x^{3/4}y^{1/4} + 6\,t\,x = t\left(x^{3/4}y^{1/4} + 6x\right) = t^1 f(x,y)$$

**Homogênea de grau 1.**

| Item | Graus dos termos | Homogênea? | Grau |
|---|---|---|---|
| (a) | 6, 6, 6 | Sim | 6 |
| (b) | 6, 6, 7 | Não | — |
| (c) | 0, 0, 0 | Sim | 0 |
| (d) | 1, 1 | Sim | 1 |

## Questão 4

CES com a₀ = 0:

$$F(x_1,x_2) = A\left(a_1x_1^{\rho} + a_2x_2^{\rho}\right)^{1/\rho}$$

**Objetivo:** mostrar que F(tx₁, tx₂) = t · F(x₁, x₂), isto é, grau de homogeneidade 1. **Passo a passo**, com t > 0:

$$F(tx_1,tx_2) = A\left(a_1 (tx_1)^{\rho} + a_2 (tx_2)^{\rho}\right)^{1/\rho}$$

Usando (tx)^ρ = t^ρ x^ρ e colocando t^ρ em evidência:

$$= A\left(t^{\rho}\left[a_1x_1^{\rho} + a_2x_2^{\rho}\right]\right)^{1/\rho}$$

Distribuindo o expoente 1/ρ, temos (t^ρ)^(1/ρ) = t:

$$= A\, t\left(a_1x_1^{\rho} + a_2x_2^{\rho}\right)^{1/\rho} = t\,F(x_1,x_2)$$

F é homogênea de grau 1, ou seja, **tem retornos constantes de escala**: multiplicar os insumos por t multiplica o produto por t.

Observação: com a₀ ≠ 0, a constante não é multiplicada por t^ρ, então não dá para colocar t^ρ em evidência e a propriedade se perde.

## Questão 5

f(x, y) = x² + y².

**Passo 1 — grau de homogeneidade:**

$$f(tx,ty) = (tx)^2 + (ty)^2 = t^2\left(x^2+y^2\right) = t^2 f(x,y) \;\Rightarrow\; k = 2$$

**Passo 2 — derivadas parciais:**

$$\frac{\partial f}{\partial x} = 2x \qquad \frac{\partial f}{\partial y} = 2y$$

**Passo 3 — lado esquerdo de Euler:**

$$x\frac{\partial f}{\partial x} + y\frac{\partial f}{\partial y} = x(2x) + y(2y) = 2x^2 + 2y^2 = 2\left(x^2+y^2\right)$$

**Passo 4 — comparar com k·f:**

$$2\left(x^2+y^2\right) = 2\, f(x,y) = k\, f(x,y) \quad \checkmark$$

O Teorema de Euler é **satisfeito** com k = 2.
