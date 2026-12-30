# Guia de estudo — 3ª prova de MAPE I

5 de dez. de 2026

## Como usar este guia

A 3ª prova deve cobrar a Lista 7 e os slides das Aulas 10 e 11: concavidade/convexidade (com Hessiana) e integrais. Pelo histórico, 8 das 10 questões das provas anteriores vieram de exercícios de lista, com números trocados. Estude cada parte assim: teoria, exemplos dos slides, Lista 7 e, por fim, as questões prováveis.

**Padrões da professora que valem ponto**

- **Sem cálculo, sem nota.** Respostas sem os devidos cálculos não são consideradas. Escreva cada passo, mesmo os óbvios.
- **Verifique e escreva as condições.** Na 2ª prova ela tirou ponto por faltar a verificação de uma hipótese. Aqui isso significa escrever o sinal de cada menor (D₁, D₂, D₃) e a conclusão em palavras.
- **Uma demonstração por prova**, geralmente a última questão, valendo 2,0 a 2,5. Candidatas: concavidade implica máximo global; a reta é côncava e convexa; Cobb-Douglas côncava se a soma dos expoentes ≤ 1.
- **Pelo menos uma questão econômica** com itens encadeados (firma ou consumidor). A Cobb-Douglas caiu nas duas provas.
- **Calculadora permitida**, exceto a do celular.

**Onde concentrar o estudo** (seus pontos fracos nas provas anteriores reaparecem aqui)

| Prioridade | Assunto | Por quê |
| --- | --- | --- |
| 1 | Hessiana e menores principais | Está nos Exercícios 2 e 3; foi onde você perdeu mais na 2ª prova |
| 2 | Integral por substituição | 6 dos 13 itens de integral; depende da regra da cadeia |
| 3 | Custo total e médio a partir do marginal | Formato da questão aplicada de firma |
| 4 | Cobb-Douglas (concavidade e homogeneidade) | Caiu nas duas provas |
| 5 | Integral por partes e definida | Itens 4h e Exercício 5 |
| 6 | Conceitos (conjunto convexo, definições) | Podem virar item de "justifique" ou demonstração |

## Parte 1 — Concavidade e convexidade (Aula 10)

A ideia central: se a função é côncava, todo ponto crítico é máximo global; se é convexa, todo ponto crítico é mínimo global. Por isso a convexidade importa em otimização.

### 1.1 Máximos e mínimos globais

- **Máximo global** em x\*: f(x\*) ≥ f(x) para todo x do domínio. **Mínimo global**: f(x\*) ≤ f(x). Com desigualdade estrita, o extremo é global estrito.
- **Funções sem extremo global**: domínio aberto com f indo a +∞ de um lado e −∞ do outro (ex.: f(x) = x³), ou função estritamente crescente/decrescente num intervalo aberto (ex.: f(x) = 10x em \[0, 1), que nunca atinge 10).
- **Quando o local vira global**:
  1. Ponto crítico único: domínio é um intervalo, x\* é máximo local e é o único ponto crítico → x\* é máximo global.
  2. Teorema local-global: f côncava → máximo local é global; f convexa → mínimo local é global. Se for estrita, a solução é única.

### 1.2 Conjuntos convexos

**Combinação convexa** de x e y: um ponto do segmento que liga os dois.

```math
z = \alpha x + (1-\alpha) y, \qquad \alpha \in [0,1]
```

**Definição formal**: U é convexo se, para quaisquer x, y em U, todo o segmento entre eles fica em U.

```math
x, y \in U,\ \alpha \in [0,1] \ \Rightarrow\ \alpha x + (1-\alpha) y \in U
```

- **Intuição**: ligue dois pontos quaisquer; se o segmento nunca sai do conjunto, ele é convexo.
- **Convexos**: disco, retângulo, triângulo, reta, semiplano, o próprio ℝⁿ.
- **Não convexos**: estrela, lua crescente, anel, formato de L ou C, dois discos separados.
- **Atenção (slide 17)**: conjunto convexo e função convexa são conceitos diferentes. O domínio de uma função côncava ou convexa precisa ser um conjunto convexo.

### 1.3 Funções côncavas e convexas

Seja f definida num conjunto convexo S, com α em \[0, 1\] e x, x' em S.

```math
\text{Côncava: } f(\alpha x + (1-\alpha)x') \ \ge\ \alpha f(x) + (1-\alpha) f(x')
```

```math
\text{Convexa: } f(\alpha x + (1-\alpha)x') \ \le\ \alpha f(x) + (1-\alpha) f(x')
```

Com > ou < (e x ≠ x', α entre 0 e 1), a concavidade ou convexidade é **estrita**.

- **Leitura gráfica**: na convexa, a secante (corda) fica **acima** da curva (formato de U). Na côncava, a secante fica **abaixo** (formato de ∩).
- **Ligação com conjuntos**: f é convexa se a região acima do gráfico (epígrafo) é um conjunto convexo; f é côncava se a região abaixo do gráfico (hipógrafo) é convexa.
- **Observações do slide 21**: se f é côncava, −f é convexa. Uma reta é côncava e convexa ao mesmo tempo, porque vale a igualdade.
- **Economia (slides 23–24)**: numa função de produção, trecho convexo = f′ crescente (produto marginal crescente); trecho côncavo = f′ decrescente (rendimentos decrescentes).

### 1.4 Teste em uma variável

| Sinal de f″(x) no intervalo | Classificação |
| --- | --- |
| f″(x) ≥ 0 | convexa |
| f″(x) > 0 | estritamente convexa |
| f″(x) ≤ 0 | côncava |
| f″(x) < 0 | estritamente côncava |

### 1.5 Teste em n variáveis: a Hessiana

A Hessiana é a matriz das derivadas parciais de segunda ordem. Pelo Teorema de Young, f\_xy = f\_yx, então ela é simétrica.

```math
H = \begin{pmatrix} f_{xx} & f_{xy} & f_{xz} \\ f_{yx} & f_{yy} & f_{yz} \\ f_{zx} & f_{zy} & f_{zz} \end{pmatrix}
```

**Menores principais líderes**: os determinantes dos quadrados do canto superior esquerdo.

```math
D_1 = f_{xx}, \qquad D_2 = \begin{vmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{vmatrix} = f_{xx}f_{yy} - (f_{xy})^2, \qquad D_3 = \det H
```

| Sinais dos menores | Hessiana | Função |
| --- | --- | --- |
| D₁ > 0, D₂ > 0, D₃ > 0 (todos positivos) | positiva definida | estritamente convexa |
| D₁ < 0, D₂ > 0, D₃ < 0 (alternam, começando negativo) | negativa definida | estritamente côncava |
| todos os menores principais ≥ 0 | positiva semidefinida | convexa |
| menores de ordem ímpar ≤ 0, de ordem par ≥ 0 | negativa semidefinida | côncava |
| D₂ < 0 (em 2 variáveis) | indefinida | nem côncava nem convexa (ponto de sela) |

- **Regra de memória**: côncava = sinais alternados começando com menos (−, +, −); convexa = tudo positivo.
- **Cuidado com o semidefinido**: se algum D vale 0, o teste dos líderes não decide. Olhe todos os menores principais (cada elemento da diagonal e cada 2×2 formado por linhas/colunas iguais), não só os do canto.
- **Hessiana diagonal** (sem termos cruzados): basta o sinal de cada elemento da diagonal.
- **Determinante 3×3 (Sarrus)**: some os produtos das três diagonais que descem para a direita e subtraia os das três que sobem.

### 1.6 Propriedades (slides 30–34)

1. **Ponto crítico é ótimo global**: f côncava (convexa) num conjunto aberto e convexo e ∇f(x₀) = 0 → x₀ é máximo (mínimo) global. Por isso, em lucro côncavo, as condições de primeira ordem bastam.
2. **Soma com pesos positivos**: se f₁, …, f\_k são côncavas (convexas) e a₁, …, a\_k > 0, então a₁f₁ + … + a\_kf\_k é côncava (convexa). Útil para atalhos: 3eˣ + 5x⁴ é convexa porque é soma de convexas.
3. **Conjuntos de nível**: se f é côncava, o conjunto {x : f(x) ≥ f(x₀)} é convexo; se f é convexa, {x : f(x) ≤ f(x₀)} é convexo. Na utilidade, isso dá curvas de indiferença convexas em relação à origem.

## Parte 1 — Exemplos dos slides resolvidos

Os três exemplos do slide 29 e o lucro do slide 31 seguem o mesmo roteiro: derivadas primeiras, derivadas segundas, Hessiana, menores, conclusão escrita.

### Exemplo (a): f(x, y) = x⁴ + x²y² + y⁴ − 3x − 8y

**Passo 1 — derivadas primeiras**

```math
f_x = 4x^3 + 2xy^2 - 3, \qquad f_y = 2x^2y + 4y^3 - 8
```

**Passo 2 — derivadas segundas**

```math
f_{xx} = 12x^2 + 2y^2, \qquad f_{yy} = 2x^2 + 12y^2, \qquad f_{xy} = f_{yx} = 4xy
```

**Passo 3 — menores**

```math
D_1 = 12x^2 + 2y^2 \ge 0
```

```math
D_2 = (12x^2+2y^2)(2x^2+12y^2) - (4xy)^2 = 24x^4 + 148x^2y^2 + 24y^4 - 16x^2y^2 = 24x^4 + 132x^2y^2 + 24y^4 \ge 0
```

**Conclusão**: D₁ > 0 e D₂ > 0 em todo ponto diferente de (0, 0), e no (0, 0) a Hessiana é nula (semidefinida). Logo f é **convexa** em ℝ². Qualquer ponto crítico é mínimo global.

### Exemplo (b): f(x, y) = xy

```math
f_x = y,\quad f_y = x,\quad f_{xx} = 0,\quad f_{yy} = 0,\quad f_{xy} = 1
```

```math
H = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \qquad D_1 = 0, \qquad D_2 = 0\cdot 0 - 1^2 = -1 < 0
```

**Conclusão**: D₂ < 0, a Hessiana é indefinida. f **não é côncava nem convexa**; o ponto (0, 0) é ponto de sela.

### Exemplo (c): Cobb-Douglas f(x, y) = x^α y^β, com x, y > 0 e α, β > 0

**Passo 1 — derivadas** (desce o expoente e subtrai 1)

```math
f_x = \alpha x^{\alpha-1}y^{\beta}, \qquad f_y = \beta x^{\alpha}y^{\beta-1}
```

```math
f_{xx} = \alpha(\alpha-1)x^{\alpha-2}y^{\beta}, \quad f_{yy} = \beta(\beta-1)x^{\alpha}y^{\beta-2}, \quad f_{xy} = \alpha\beta x^{\alpha-1}y^{\beta-1}
```

**Passo 2 — menores**

```math
D_1 = \alpha(\alpha-1)x^{\alpha-2}y^{\beta}
```

```math
D_2 = \alpha(\alpha-1)\beta(\beta-1)x^{2\alpha-2}y^{2\beta-2} - \alpha^2\beta^2x^{2\alpha-2}y^{2\beta-2} = \alpha\beta(1-\alpha-\beta)\,x^{2\alpha-2}y^{2\beta-2}
```

(Conta do colchete: (α−1)(β−1) − αβ = αβ − α − β + 1 − αβ = 1 − α − β.)

**Passo 3 — sinais**: as potências de x e y são positivas, então o sinal de D₁ é o de (α − 1) e o de D₂ é o de (1 − α − β).

| Caso | D₁ | D₂ | Conclusão | Retornos de escala |
| --- | --- | --- | --- | --- |
| α + β < 1 | < 0 | > 0 | estritamente côncava | decrescentes |
| α + β = 1 | < 0 | = 0 | côncava (não estrita) | constantes |
| α + β > 1 | qualquer | < 0 | nem côncava nem convexa | crescentes |

O grau de homogeneidade da Cobb-Douglas é α + β. Por isso concavidade e retornos de escala andam juntos.

### Exemplo do lucro (slide 31)

As condições de primeira ordem do slide são compatíveis com o lucro da sua 2ª prova: π = P₁Q₁ + P₂Q₂ − (2Q₁² + Q₁Q₂ + 2Q₂²).

```math
\pi_1 = P_1 - 4Q_1 - Q_2 = 0, \qquad \pi_2 = P_2 - Q_1 - 4Q_2 = 0
```

**Concavidade**:

```math
H = \begin{pmatrix} -4 & -1 \\ -1 & -4 \end{pmatrix}, \quad D_1 = -4 < 0, \quad D_2 = (-4)(-4) - (-1)^2 = 15 > 0
```

Sinais alternados (−, +): π é estritamente côncava, então o ponto crítico é o máximo global e único.

**Resolvendo o sistema**: 4Q₁ + Q₂ = P₁ e Q₁ + 4Q₂ = P₂. Multiplique a primeira por 4 e subtraia a segunda: 15Q₁ = 4P₁ − P₂.

```math
Q_1^* = \frac{4P_1 - P_2}{15}, \qquad Q_2^* = \frac{4P_2 - P_1}{15}
```

Com P₁ = P₂ = 15 (números da 2ª prova): Q₁\* = Q₂\* = 3 e π\* = 45 + 45 − (18 + 9 + 18) = 45.

## Parte 2 — Cálculo integral (Aula 11)

Integrar é desfazer a derivada: dada a taxa de variação (custo marginal, crescimento da população), a integral reconstrói a função total.

### 2.1 Integral indefinida

Se F′(x) = f(x), F é uma antiderivada de f e:

```math
\int f(x)\,dx = F(x) + C
```

- O **+ C** é obrigatório: existem infinitas funções com a mesma derivada. No exemplo dos slides, H(t) = 2t^(1/2), 2t^(1/2) + 50 e 2t^(1/2) + 40 têm todas derivada t^(−1/2).
- **Verificação (slide 10)**: derive sua resposta. Se voltar ao integrando, está certa. Faça isso na prova.

### 2.2 Regras básicas

| Regra | Fórmula | Exemplo |
| --- | --- | --- |
| 1. Potência (n ≠ −1) | ∫ xⁿ dx = xⁿ⁺¹/(n+1) + C | ∫ x³ dx = x⁴/4 + C; ∫ 1 dx = x + C |
| 2. Exponencial | ∫ eˣ dx = eˣ + C | ∫ e^(kx) dx = e^(kx)/k + C |
| 3. Logaritmo | ∫ (1/x) dx = ln\|x\| + C | é o caso n = −1 da potência |
| Atalho exponencial | ∫ f′(x)·e^f(x) dx = e^f(x) + C | ∫ 2e^(2x) dx = e^(2x) + C |
| Atalho logaritmo | ∫ f′(x)/f(x) dx = ln\|f(x)\| + C | ∫ 2x/(x²+1) dx = ln(x²+1) + C |
| Soma | ∫ \[f + g\] dx = ∫ f dx + ∫ g dx | integra termo a termo |
| Constante | ∫ k·f dx = k ∫ f dx | a constante sai para fora |

**Antes de integrar, reescreva**: 1/x³ = x⁻³; √x = x^(1/2); 1/√x = x^(−1/2).

### 2.3 Integral por substituição

Vem da regra da cadeia ao contrário. Use quando aparece uma função "dentro" de outra e a derivada dessa função de dentro está multiplicando (a menos de uma constante).

```math
\int f(u)\,\frac{du}{dx}\,dx = \int f(u)\,du = F(u) + C
```

1. Identifique a expressão de dentro e chame de u.
2. Calcule du/dx e isole du (ou isole o pedaço que aparece na integral, como x dx = du/2).
3. Substitua tudo; a integral deve ficar só com u. Sobrou x? A escolha de u está errada.
4. Resolva em u e volte para x.

**Exemplo do slide**: ∫ 2x·e^(x²) dx. Com u = x², du = 2x dx, fica ∫ eᵘ du = eᵘ + C = e^(x²) + C.

### 2.4 Integral por partes

Vem da regra do produto: d(uv) = u dv + v du. Integrando os dois lados, uv = ∫ u dv + ∫ v du. Na notação da professora:

```math
\int v\,du = uv - \int u\,dv
```

- **Regra de bolso dos slides**: v = a parte mais fácil de **derivar**; du = a parte mais fácil de **integrar**.
- **LIATE** para escolher quem derivar (primeiro da lista): Logaritmo, Inversa trigonométrica, Algébrica (xⁿ), Trigonométrica, Exponencial. Em ∫ x ln x dx, deriva-se ln x; em ∫ x eˣ dx, deriva-se x.
- **Atenção à notação**: muitos livros escrevem ∫ u dv = uv − ∫ v du. É a mesma regra com as letras trocadas. Use a da professora na prova para não se confundir.

### 2.5 Integral definida

**Ideia (área)**: divida \[a, b\] em n faixas de largura Δx = (b − a)/n, aproxime cada faixa por um retângulo de altura f(xᵢ\*) e some. Quando n → ∞, a soma converge para a área sob a curva.

```math
\int_a^b f(x)\,dx = \lim_{n\to\infty} \sum_{i=1}^{n} f(x_i^*)\,\Delta x, \qquad \Delta x = \frac{b-a}{n}
```

- No exemplo de y = x² em \[0, 1\] com 4 retângulos: L₄ = 0,21875 (alturas nas extremidades esquerdas) e R₄ = 0,46875 (direitas), então 0,21875 < A < 0,46875. O valor exato é 1/3.
- Mais retângulos: Lₙ sobe, Rₙ desce, e os dois se aproximam da área real.

**Teorema Fundamental do Cálculo**: se F′ = f,

```math
\int_a^b f(x)\,dx = \Big[F(x)\Big]_a^b = F(b) - F(a)
```

Roteiro: (1) ache F; (2) calcule F(b); (3) calcule F(a); (4) subtraia. Na definida não há + C (ele se cancela).

**Substituição em integral definida (slide 37)**: os limites são de x, não de u. Duas formas certas:

1. Trocar os limites para u (calcule u(a) e u(b)) e não voltar para x.
2. Resolver a indefinida, voltar para x e só então aplicar os limites originais.

O erro clássico é misturar: usar os limites de x numa expressão em u.

### 2.6 Aplicação econômica: do marginal ao total

- C(Q) = ∫ CMg(Q) dQ. A constante de integração é determinada pelo custo fixo, porque C(0) = CF.
- Da mesma forma, RT(Q) = ∫ RMg(Q) dQ, com RT(0) = 0 (sem vendas, sem receita).
- Custo médio: CMe(Q) = C(Q)/Q, para Q > 0. Custo variável: CV(Q) = C(Q) − CF.
- Variação do custo ao passar de Q = a para Q = b: ∫ de a até b de CMg(Q) dQ = C(b) − C(a).

## Parte 2 — Exemplos dos slides resolvidos

Todos os exemplos que aparecem nos slides da Aula 11, na ordem em que aparecem. O exemplo de custo (slide 38) tem uma armadilha: a constante não é igual ao custo fixo.

### Regras básicas e operações

```math
\int x^3\,dx = \frac{x^4}{4} + C \qquad\qquad \int 1\,dx = \int x^0\,dx = x + C
```

```math
\int 2e^{2x}\,dx = e^{2x} + C \quad (\text{atalho } f' e^{f}: \ f = 2x,\ f' = 2)
```

```math
\int (x^3 + x + 1)\,dx = \frac{x^4}{4} + \frac{x^2}{2} + x + C
```

```math
\int 2x^2\,dx = 2\cdot\frac{x^3}{3} + C = \frac{2x^3}{3} + C
```

```math
\int \left(5e^x - x^2 + \frac{3}{x}\right)dx = 5e^x - \frac{x^3}{3} + 3\ln|x| + C
```

### Substituição

**∫ 2x(x² + 1) dx**: u = x² + 1, du = 2x dx.

```math
\int u\,du = \frac{u^2}{2} + C = \frac{(x^2+1)^2}{2} + C
```

**∫ 6x²(x³ + 2)⁹⁹ dx**: u = x³ + 2, du = 3x² dx, então 6x² dx = 2 du.

```math
\int u^{99}\cdot 2\,du = 2\cdot\frac{u^{100}}{100} + C = \frac{(x^3+2)^{100}}{50} + C
```

### Por partes (notação ∫ v du = uv − ∫ u dv)

**∫ x(x + 1)^(1/2) dx**: v = x (fácil de derivar) e du = (x + 1)^(1/2) dx (fácil de integrar).

```math
v = x \Rightarrow dv = dx, \qquad du = (x+1)^{1/2}dx \Rightarrow u = \tfrac{2}{3}(x+1)^{3/2}
```

```math
\int x(x+1)^{1/2}dx = x\cdot\tfrac23(x+1)^{3/2} - \int \tfrac23(x+1)^{3/2}dx = \tfrac23 x(x+1)^{3/2} - \tfrac{4}{15}(x+1)^{5/2} + C
```

**∫ ln x dx**: v = ln x e du = dx.

```math
v = \ln x \Rightarrow dv = \tfrac{1}{x}dx, \qquad du = dx \Rightarrow u = x
```

```math
\int \ln x\,dx = x\ln x - \int x\cdot\frac1x\,dx = x\ln x - x + C
```

**∫ x eˣ dx**: v = x e du = eˣ dx.

```math
v = x \Rightarrow dv = dx, \qquad du = e^x dx \Rightarrow u = e^x
```

```math
\int xe^x\,dx = xe^x - \int e^x\,dx = xe^x - e^x + C = e^x(x-1) + C
```

### Integrais definidas

**Exemplo 1**:

```math
\int_1^5 3x^2\,dx = \Big[x^3\Big]_1^5 = 125 - 1 = 124
```

**Exemplo 2** (k constante):

```math
\int_a^b ke^x\,dx = \Big[ke^x\Big]_a^b = k\,(e^b - e^a)
```

**Exemplo 3** (com substituição): ∫ de 1 a 2 de (2x³ − 1)²(6x²) dx. Faça u = 2x³ − 1, du = 6x² dx. Troque os limites: x = 1 dá u = 1; x = 2 dá u = 16 − 1 = 15.

```math
\int_1^{15} u^2\,du = \left[\frac{u^3}{3}\right]_1^{15} = \frac{3375 - 1}{3} = \frac{3374}{3} \approx 1124{,}67
```

### Aplicações

**População (slides 4–6)**: dH/dt = t^(−1/2).

```math
H(t) = \int t^{-1/2}\,dt = \frac{t^{1/2}}{1/2} + c = 2t^{1/2} + c
```

**Custo total (slides 38–39)**: C′(Q) = 2e^(0,2Q) e custo fixo CF = 90.

```math
C(Q) = \int 2e^{0{,}2Q}\,dQ = 2\cdot\frac{e^{0{,}2Q}}{0{,}2} + K = 10e^{0{,}2Q} + K
```

```math
C(0) = 10e^{0} + K = 10 + K = 90 \ \Rightarrow\ K = 80
```

```math
C(Q) = 10e^{0{,}2Q} + 80
```

Armadilha: K = 80, não 90. Como e⁰ = 1, a parte exponencial já contribui com 10 para o custo fixo. Sempre calcule C(0) e iguale ao CF.

## Lista 7 resolvida passo a passo

Respostas finais: 2a convexa; 2b côncava; 2c convexa; 2d côncava se a + b + c ≤ 1; 5a = 16/3; 5b = 6 − 4√2/9; 5c ≈ 215,39; 5d = 1; CMe(Q) = 20e^(Q/2)/Q.

### Exercício 1 — Conceitos

**a) Definição.** S ⊆ ℝⁿ é convexo se, para quaisquer x, y em S e qualquer λ em \[0, 1\], o ponto λx + (1 − λ)y pertence a S.

**b) Intuição.** O segmento que liga dois pontos quaisquer do conjunto fica inteiro dentro dele. Desenhe: um disco e um retângulo (convexos, com um segmento interno); uma estrela e uma lua crescente (não convexos, com um segmento que sai do conjunto).

**c) Sim.** A reta é L = {p + t·d : t ∈ ℝ}. Com x = p + t₁d e y = p + t₂d:

```math
\lambda x + (1-\lambda)y = p + [\lambda t_1 + (1-\lambda)t_2]\,d \in L
```

O colchete é um número real, então o ponto está na reta.

**d) Funções.** f é convexa se o conjunto acima do gráfico (epígrafo) é convexo, o que equivale a f(λx + (1 − λ)y) ≤ λf(x) + (1 − λ)f(y): a corda fica acima do gráfico. f é côncava se o conjunto abaixo do gráfico (hipógrafo) é convexo, o que equivale a ≥: a corda fica abaixo. Ilustre x² (U, convexa) e √x ou −x² (∩, côncava), cada uma com uma corda.

**e) Importância.** Pelo teorema local-global, se f é côncava, um ponto crítico (∇f = 0) é máximo global; se é convexa, é mínimo global; se a concavidade for estrita, o ótimo é único. Sem isso, um ponto crítico pode ser máximo local, mínimo local ou sela. Em Economia, lucro e utilidade costumam ser côncavos e custo convexo, e por isso as condições de primeira ordem bastam.

**f) As duas.** Para f(x) = ax + b:

```math
f(\lambda x + (1-\lambda)y) = a\lambda x + a(1-\lambda)y + b = \lambda(ax+b) + (1-\lambda)(ay+b) = \lambda f(x) + (1-\lambda)f(y)
```

Vale a igualdade, então valem ≤ e ≥: a reta é côncava e convexa, mas nenhuma das duas estritamente. Também f″(x) = 0.

### Exercício 2 — Classificação

**a) f(x) = 3eˣ + 5x⁴ − ln x**, domínio x > 0.

```math
f'(x) = 3e^x + 20x^3 - \frac{1}{x}, \qquad f''(x) = 3e^x + 60x^2 + \frac{1}{x^2}
```

As três parcelas de f″ são positivas para x > 0, logo f″ > 0: **estritamente convexa**.

**b) f(x, y) = −3x² + 2xy − y² + 3x − 4y + 1**

```math
f_x = -6x + 2y + 3, \qquad f_y = 2x - 2y - 4
```

```math
H = \begin{pmatrix} -6 & 2 \\ 2 & -2 \end{pmatrix}, \quad D_1 = -6 < 0, \quad D_2 = (-6)(-2) - 2^2 = 8 > 0
```

Sinais alternados (−, +) em todo ponto: H negativa definida, f **estritamente côncava**.

**c) f(x, y, z) = 3eˣ + 5y⁴ − ln z**, com z > 0. As derivadas cruzadas são zero.

```math
H = \begin{pmatrix} 3e^x & 0 & 0 \\ 0 & 60y^2 & 0 \\ 0 & 0 & 1/z^2 \end{pmatrix}
```

```math
D_1 = 3e^x > 0, \quad D_2 = 180e^xy^2 \ge 0, \quad D_3 = \frac{180e^xy^2}{z^2} \ge 0
```

Todos ≥ 0 (zero só quando y = 0): H positiva semidefinida, f **convexa**. Atalho pela Propriedade 2: é soma de três convexas (3eˣ, 5y⁴ e −ln z).

**d) f(x, y, z) = A x^a y^b z^c**, com A, a, b, c > 0 e x, y, z > 0. Escreva tudo em função de f:

```math
f_x = \frac{af}{x}, \quad f_{xx} = \frac{a(a-1)f}{x^2}, \quad f_{xy} = \frac{abf}{xy}, \quad f_{xz} = \frac{acf}{xz}
```

(e análogos para y e z). Os menores ficam:

```math
D_1 = \frac{a(a-1)f}{x^2}, \qquad D_2 = \frac{ab(1-a-b)f^2}{x^2y^2}, \qquad D_3 = \frac{abc(a+b+c-1)f^3}{x^2y^2z^2}
```

Para côncava: D₁ < 0 (a < 1), D₂ > 0 (a + b < 1), D₃ < 0 (a + b + c < 1). Como os expoentes são positivos, a última condição implica as outras.

| Caso | Conclusão | Retornos |
| --- | --- | --- |
| a + b + c < 1 | estritamente côncava | decrescentes |
| a + b + c = 1 | côncava (D₃ = 0) | constantes |
| a + b + c > 1 | nem côncava nem convexa | crescentes |

Nunca é convexa: precisaria de a, b ≥ 1 e, ao mesmo tempo, 1 − a − b ≥ 0, o que é impossível.

### Exercício 3 — Regiões

Nos quatro itens f\_xy = 0, então a Hessiana é diagonal: convexa onde f\_xx ≥ 0 e f\_yy ≥ 0; côncava onde os dois são ≤ 0; sinais opostos, nenhuma das duas.

**a) f = x³ + y³**: f\_xx = 6x, f\_yy = 6y. Convexa em x ≥ 0, y ≥ 0 (1º quadrante); côncava em x ≤ 0, y ≤ 0 (3º quadrante). Nos 2º e 4º, D₂ = 36xy < 0.

**b) f = x⁴ − 6x² + y⁴ − 6y²**: f\_xx = 12x² − 12 = 12(x² − 1), f\_yy = 12(y² − 1). Côncava no quadrado |x| ≤ 1, |y| ≤ 1; convexa onde |x| ≥ 1 e |y| ≥ 1.

**c) f = e^(−x²) + e^(−y²)**: cadeia e depois produto.

```math
f_x = -2xe^{-x^2}, \qquad f_{xx} = -2e^{-x^2} + (-2x)(-2x)e^{-x^2} = (4x^2 - 2)e^{-x^2}
```

e^(−x²) > 0, então o sinal é o de 4x² − 2. Côncava em |x| ≤ 1/√2 e |y| ≤ 1/√2; convexa em |x| ≥ 1/√2 e |y| ≥ 1/√2.

**d) f = ln(1 + x²) + ln(1 + y²)**: cadeia e depois quociente.

```math
f_x = \frac{2x}{1+x^2}, \qquad f_{xx} = \frac{2(1+x^2) - 2x\cdot 2x}{(1+x^2)^2} = \frac{2(1-x^2)}{(1+x^2)^2}
```

Convexa em |x| ≤ 1 e |y| ≤ 1; côncava em |x| ≥ 1 e |y| ≥ 1.

### Exercício 4 — Integrais indefinidas

```math
\text{a) } \int 6x^{-3}dx = 6\cdot\frac{x^{-2}}{-2} + C = -\frac{3}{x^2} + C
```

```math
\text{b) } \int (x^5 - 3x)\,dx = \frac{x^6}{6} - \frac{3x^2}{2} + C
```

**c)** u = −2x, du = −2 dx, então dx = −du/2.

```math
\int 2e^{u}\left(-\frac{du}{2}\right) = -e^u + C = -e^{-2x} + C
```

**d)** u = x² + 1, du = 2x dx, então 4x dx = 2 du.

```math
\int \frac{2\,du}{u} = 2\ln|u| + C = 2\ln(x^2+1) + C
```

**e)** u = ax² + bx, du = (2ax + b) dx, que já está na integral.

```math
\int u^7\,du = \frac{u^8}{8} + C = \frac{(ax^2+bx)^8}{8} + C
```

**f)** u = x² + 9, du = 2x dx, então x dx = du/2.

```math
\int e^u\,\frac{du}{2} = \frac12 e^{x^2+9} + C
```

**g)** u = x² + 3, du = 2x dx (atalho f′/f).

```math
\int \frac{du}{u} = \ln(x^2+3) + C
```

**h) Por partes**, ∫ v du = uv − ∫ u dv, com v = ln x (derivar) e du = x dx (integrar).

```math
v = \ln x \Rightarrow dv = \frac{dx}{x}, \qquad du = x\,dx \Rightarrow u = \frac{x^2}{2}
```

```math
\int x\ln x\,dx = \frac{x^2}{2}\ln x - \int \frac{x^2}{2}\cdot\frac{1}{x}dx = \frac{x^2}{2}\ln x - \frac{x^2}{4} + C
```

**i)** u = x² − 9, du = 2x dx, então x dx = du/2.

```math
\int \sqrt{u}\,\frac{du}{2} = \frac12\cdot\frac{u^{3/2}}{3/2} + C = \frac13(x^2-9)^{3/2} + C
```

### Exercício 5 — Integrais definidas

**a)**

```math
\int_0^4 (x^2+x-6)\,dx = \left[\frac{x^3}{3} + \frac{x^2}{2} - 6x\right]_0^4 = \frac{64}{3} + 8 - 24 - 0 = \frac{64-48}{3} = \frac{16}{3}
```

**b)** u = t³ + 1, du = 3t² dt, então t² dt = du/3. Limites: t = 1 → u = 2; t = 2 → u = 9.

```math
\int_2^9 \sqrt{u}\,\frac{du}{3} = \frac13\cdot\frac23\Big[u^{3/2}\Big]_2^9 = \frac29(27 - 2\sqrt2) = 6 - \frac{4\sqrt2}{9} \approx 5{,}37
```

**c)**

```math
\int_1^3 (e^{2x}+e^x)\,dx = \left[\frac{e^{2x}}{2} + e^x\right]_1^3 = \frac{e^6 - e^2}{2} + e^3 - e \approx 215{,}39
```

**d)**

```math
\int_{-1}^{e-2}\frac{dx}{x+2} = \Big[\ln|x+2|\Big]_{-1}^{e-2} = \ln e - \ln 1 = 1 - 0 = 1
```

### Exercício 6 — Custo médio

**Passo 1 — custo total.** Com u = Q/2, dQ = 2 du:

```math
C(Q) = \int 10e^{Q/2}\,dQ = 20e^{Q/2} + K
```

**Passo 2 — constante.**

```math
C(0) = 20e^0 + K = 20 + K = 20 \ \Rightarrow\ K = 0 \ \Rightarrow\ C(Q) = 20e^{Q/2}
```

**Passo 3 — custo médio.**

```math
CMe(Q) = \frac{C(Q)}{Q} = \frac{20e^{Q/2}}{Q}, \qquad Q > 0
```

**Conferência**: C′(Q) = 20 · (1/2) e^(Q/2) = 10e^(Q/2) = CMg.

## Questões prováveis no estilo da professora

São previsões feitas a partir dos tipos de adaptação que ela já usou: troca de números, junção de exercícios, troca do objetivo econômico e passagem para demonstração. Tente resolver sozinha antes de ler a resolução.

### Q1 — Firma: custo total, médio e variação (adaptação do Exercício 6)

Uma firma tem CMg(Q) = 3Q² − 8Q + 10 e custo fixo 50. (a) Determine C(Q). (b) Determine CMe(Q). (c) Calcule CMe(5). (d) Quanto o custo aumenta se a produção passa de 2 para 4 unidades?

```math
\text{(a) } C(Q) = \int (3Q^2 - 8Q + 10)\,dQ = Q^3 - 4Q^2 + 10Q + K, \quad C(0) = K = 50
```

```math
C(Q) = Q^3 - 4Q^2 + 10Q + 50
```

```math
\text{(b) } CMe(Q) = \frac{C(Q)}{Q} = Q^2 - 4Q + 10 + \frac{50}{Q}, \quad Q > 0
```

```math
\text{(c) } CMe(5) = 25 - 20 + 10 + 10 = 25
```

```math
\text{(d) } \int_2^4 (3Q^2 - 8Q + 10)\,dQ = \Big[Q^3 - 4Q^2 + 10Q\Big]_2^4 = 40 - 12 = 28
```

**Variante exponencial (cuidado com a constante)**: CMg = 4e^(0,5Q) e CF = 30. Então C = 8e^(0,5Q) + K, e C(0) = 8 + K = 30 dá K = 22. Logo C(Q) = 8e^(0,5Q) + 22.

### Q2 — Receita total a partir da marginal

RMg(Q) = 100 − 4Q. Determine a receita total e a função de demanda.

```math
RT(Q) = \int (100 - 4Q)\,dQ = 100Q - 2Q^2 + K, \quad RT(0) = 0 \Rightarrow K = 0
```

Como RT = P·Q, o preço é a receita média: P = RT/Q = 100 − 2Q.

### Q3 — Cobb-Douglas numérica (adaptação do 2d)

Q = 10K^0,3 L^0,5, com K, L > 0. (a) Classifique os retornos de escala. (b) Verifique se a função é côncava.

**(a)** Grau de homogeneidade = 0,3 + 0,5 = 0,8 < 1: retornos **decrescentes** de escala.

**(b)** Derivadas:

```math
Q_K = 3K^{-0{,}7}L^{0{,}5}, \qquad Q_L = 5K^{0{,}3}L^{-0{,}5}
```

```math
Q_{KK} = -2{,}1K^{-1{,}7}L^{0{,}5}, \quad Q_{LL} = -2{,}5K^{0{,}3}L^{-1{,}5}, \quad Q_{KL} = 1{,}5K^{-0{,}7}L^{-0{,}5}
```

```math
D_1 = -2{,}1K^{-1{,}7}L^{0{,}5} < 0
```

```math
D_2 = (-2{,}1)(-2{,}5)K^{-1{,}4}L^{-1} - (1{,}5)^2K^{-1{,}4}L^{-1} = (5{,}25 - 2{,}25)K^{-1{,}4}L^{-1} = 3K^{-1{,}4}L^{-1} > 0
```

D₁ < 0 e D₂ > 0 para todo K, L > 0: Hessiana negativa definida, função **estritamente côncava**. Confere com a regra: 0,3 + 0,5 < 1.

### Q4 — Lucro com concavidade (junção do 2b com a 2ª prova, Q3)

Uma firma vende dois bens a P₁ = 12 e P₂ = 20, com custo C = Q₁² + Q₁Q₂ + 2Q₂². (a) Escreva o lucro. (b) Mostre que o lucro é côncavo. (c) Encontre o lucro máximo e justifique por que é global.

```math
\text{(a) } \pi = 12Q_1 + 20Q_2 - Q_1^2 - Q_1Q_2 - 2Q_2^2
```

```math
\text{(b) } \pi_1 = 12 - 2Q_1 - Q_2, \quad \pi_2 = 20 - Q_1 - 4Q_2, \quad H = \begin{pmatrix} -2 & -1 \\ -1 & -4 \end{pmatrix}
```

D₁ = −2 < 0 e D₂ = (−2)(−4) − (−1)² = 7 > 0: π é estritamente côncava.

**(c)** Da primeira condição, Q₂ = 12 − 2Q₁. Na segunda: 20 − Q₁ − 48 + 8Q₁ = 0, então 7Q₁ = 28 e Q₁ = 4; logo Q₂ = 4.

```math
\pi^* = 48 + 80 - 16 - 16 - 32 = 64
```

É máximo global e único porque π é estritamente côncava (teorema local-global / Propriedade 1).

### Q5 — Demonstrações curtas

**Mostre que, se f e g são côncavas, f + g é côncava.** Para x, y no domínio e λ em \[0, 1\], some as duas desigualdades de concavidade:

```math
(f+g)(\lambda x + (1-\lambda)y) \ge \lambda f(x) + (1-\lambda)f(y) + \lambda g(x) + (1-\lambda)g(y) = \lambda(f+g)(x) + (1-\lambda)(f+g)(y)
```

**Mostre que, se f é côncava, −f é convexa.** Multiplique a desigualdade de concavidade por −1, o que inverte o sinal:

```math
-f(\lambda x + (1-\lambda)y) \le \lambda(-f(x)) + (1-\lambda)(-f(y))
```

Essa é a definição de convexa para −f.

### Q6 — Integrais no formato da lista

```math
\int 3x^2e^{x^3}dx \ \ (u = x^3,\ du = 3x^2dx) = e^{x^3} + C
```

```math
\int \frac{x^2}{x^3+5}dx \ \ (u = x^3+5,\ x^2dx = du/3) = \frac13\ln|x^3+5| + C
```

Por partes, ∫ x e^(2x) dx com v = x e du = e^(2x) dx, então dv = dx e u = e^(2x)/2:

```math
\int xe^{2x}dx = \frac{xe^{2x}}{2} - \int\frac{e^{2x}}{2}dx = \frac{xe^{2x}}{2} - \frac{e^{2x}}{4} + C
```

Definida com substituição (u = x² + 1; x = 0 → u = 1; x = 1 → u = 2):

```math
\int_0^1 2x(x^2+1)^3dx = \int_1^2 u^3du = \left[\frac{u^4}{4}\right]_1^2 = \frac{16-1}{4} = \frac{15}{4}
```

### Q7 — Região com uma pegadinha (adaptação do Exercício 3)

f(x, y) = x³ − 3x² + y². Então f\_xx = 6x − 6, f\_yy = 2 e f\_xy = 0.

- f\_yy = 2 > 0 sempre, então f **nunca** é côncava.
- É convexa onde f\_xx ≥ 0, ou seja, x ≥ 1 (o semiplano à direita da reta x = 1).
- Em x < 1, D₂ = 2(6x − 6) < 0: nem côncava nem convexa.

## Checklist final e erros comuns

Na véspera, marque cada item que você consegue fazer sem consultar o guia. Os que ficarem sem marcação são o que revisar.

**Concavidade e convexidade**

- [ ] Escrever a definição de conjunto convexo e dar exemplos e contraexemplos desenhados
- [ ] Escrever as desigualdades de função côncava e convexa e explicar a posição da corda
- [ ] Explicar por que a reta é côncava e convexa
- [ ] Enunciar o teorema local-global e dizer por que ele importa na otimização
- [ ] Montar a Hessiana 2×2 e 3×3 e calcular D₁, D₂ e D₃
- [ ] Classificar pelos sinais: (+, +, +) convexa; (−, +, −) côncava; D₂ < 0, indefinida
- [ ] Achar as regiões de concavidade quando a Hessiana depende de x e y
- [ ] Mostrar que a Cobb-Douglas é côncava quando a soma dos expoentes é ≤ 1

**Integrais**

- [ ] Regras da potência, exponencial e logaritmo, com + C
- [ ] Substituição com ajuste de constante (x dx = du/2)
- [ ] Por partes na notação ∫ v du = uv − ∫ u dv
- [ ] Integral definida pelo TFC, trocando os limites na substituição
- [ ] Custo total a partir do marginal, usando C(0) = CF, e depois o custo médio

**Erros que mais custam ponto**

| Erro | Como evitar |
| --- | --- |
| Dar a classificação sem os sinais dos menores | Escreva "D₁ = … < 0, D₂ = … > 0, logo negativa definida, logo côncava" |
| Esquecer o domínio (ln x pede x > 0; Cobb-Douglas pede x, y > 0) | Declare o domínio na primeira linha |
| Concluir "estritamente" com algum D = 0 | Com D = 0, diga só côncava/convexa (semidefinida) |
| Errar f\_xy (derivada cruzada) | Derive f\_x em relação a y e confira com f\_y em relação a x |
| Errar a regra da cadeia na segunda derivada (3c, 3d) | Faça f′ primeiro, depois produto ou quociente, uma etapa por linha |
| Esquecer o + C na indefinida | Feche toda indefinida com + C |
| Esquecer a constante ao substituir (4x dx = 2 du) | Isole o pedaço exato que aparece na integral |
| Usar os limites de x numa expressão em u | Troque os limites ou volte para x antes de aplicar |
| Igualar a constante ao custo fixo direto com exponencial | Calcule C(0), lembrando que e⁰ = 1 |
| Não conferir a resposta | Derive a antiderivada; tem que voltar ao integrando |

**Valores para ter na ponta da língua**: e⁰ = 1; ln 1 = 0; ln e = 1; e ≈ 2,718; e² ≈ 7,389; e³ ≈ 20,086; √2 ≈ 1,414; 1/√2 ≈ 0,707.

**Pergunta a fazer à professora**: a prova cobra só a Lista 7 ou também o que está apenas nos slides (somas de Riemann, conjuntos de nível, receita marginal)?
