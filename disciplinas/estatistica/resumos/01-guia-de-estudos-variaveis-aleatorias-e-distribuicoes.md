# Guia de Estudos — Estatística Econômica I

17 nov. 2026 · Ana Beatriz Laurentino

Este guia resume as quatro aulas do Prof. Dr. Adriano Paixão (base: Bussab e Morettin, cap. 6 e 7). Os temas se encadeiam: primeiro se define a variável aleatória, depois se resume ela por média e dispersão, e por fim se aprendem os modelos prontos (distribuições).

## Como usar este guia

| Ordem | Aula | O que você precisa saber fazer |
|---|---|---|
| 1 | Variáveis aleatórias, FP e FDA | Classificar a variável, montar p(x) e F(x), calcular probabilidade em intervalo |
| 2 | Esperança, variância e momentos | Calcular E(X), E(X²), Var(X) e DP(X); usar as propriedades lineares |
| 3 | Distribuições discretas | Escolher entre Bernoulli, Binomial e Poisson e aplicar a fórmula |
| 4 | Distribuições contínuas | Usar a uniforme contínua e padronizar a normal com Z |

Sugestão de estudo: leia a seção do tema, refaça os exemplos sem olhar a resolução e só então passe aos exercícios. O formulário-resumo serve de cola para revisão final.

## 1. Variáveis aleatórias, função de probabilidade e FDA

Uma variável aleatória (v.a.) é uma função que associa um número a cada resultado de um experimento aleatório. Experimento aleatório é aquele cujo resultado não se prevê com certeza (lançar um dado, contar clientes, medir um tempo de espera).

### Discreta ou contínua?

|  | Discreta | Contínua |
|---|---|---|
| Valores | Contáveis (em geral inteiros) | Qualquer valor real num intervalo |
| Exemplos | Face do dado, filhos por família, peças defeituosas, inadimplentes numa carteira | Tempo de espera, altura, renda mensal, preço, tempo de desemprego |
| Descrita por | Função de probabilidade p(x) | Função densidade f(x) |
| P(X = valor exato) | p(x), pode ser maior que 0 | Sempre 0 |
| Probabilidade vem de | Somar p(x) | Área sob f(x) |
| Formato da FDA | Escada (saltos) | Curva contínua |

### Função de probabilidade (caso discreto)

A função de probabilidade dá a chance de cada valor: p(x) = P(X = x). Ela só é válida se cumprir duas condições:

$$0 \le p(x) \le 1 \qquad \text{e} \qquad \sum_x p(x) = 1$$

No dado equilibrado, p(1) = … = p(6) = 1/6, e 6 × 1/6 = 1.

### Função densidade (caso contínuo)

A densidade f(x) mostra como a probabilidade se espalha ao longo do intervalo. A probabilidade é a área sob a curva, e a área total vale 1. Por isso, só faz sentido perguntar por intervalos, como P(5 ≤ Y ≤ 10), nunca por um ponto exato.

### Função de distribuição acumulada (FDA)

A FDA acumula a probabilidade até o ponto x, para qualquer tipo de variável:

$$F(x) = P(X \le x)$$

$$\text{Discreta: } F(x) = \sum_{x_i \le x} p(x_i) \qquad \text{Contínua: } F(y) = \text{área sob } f \text{ até } y$$

Para intervalos no caso contínuo, basta subtrair: P(a ≤ Y ≤ b) = F(b) − F(a). E para “maior que”: P(Y > a) = 1 − F(a).

### Exemplos da aula

**Dado (discreta).** F(x) cresce 1/6 a cada face: F(1) = 1/6, F(2) = 2/6, …, F(6) = 1. Logo, P(X ≤ 4) = F(4) = 4/6 ≈ 66,67%.

**Vendas diárias (discreta).** X = unidades vendidas por dia.

| x | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| p(x) | 0,10 | 0,20 | 0,35 | 0,25 | 0,10 |
| F(x) | 0,10 | 0,30 | 0,65 | 0,90 | 1,00 |

A chance de vender no máximo 2 unidades se lê direto na FDA: F(2) = 65%.

**Tempo de espera no banco (contínua).** Y uniforme entre 0 e 20 minutos, f(y) = 1/20. Então P(5 ≤ Y ≤ 10) = (10 − 5) × 1/20 = 0,25, e F(y) = y/20, de modo que F(8) = 0,40.

## 2. Esperança, variância, desvio-padrão e momentos

A esperança diz onde fica o centro da distribuição, a variância diz o quanto os valores se espalham em torno dele, e os momentos generalizam essas duas ideias. Em economia, a leitura é direta: esperança = retorno esperado; variância e desvio-padrão = risco.

### Esperança (valor esperado)

É a média teórica, ponderada pelas probabilidades: o valor médio que se observaria repetindo o experimento muitas vezes.

$$E(X) = \sum_i x_i \, p(x_i) \qquad\qquad E(X) = \int_{-\infty}^{+\infty} x \, f(x)\, dx$$

A esperança não precisa ser um valor possível: no dado, E(X) = 21/6 = 3,5, e não existe face 3,5. Ela é uma média de longo prazo.

### Variância e desvio-padrão

Duas variáveis podem ter a mesma média e comportamentos bem diferentes. A variância mede a média dos afastamentos ao quadrado:

$$\mathrm{Var}(X) = \sum_i [x_i - E(X)]^2 \, p(x_i) \qquad\qquad \mathrm{Var}(X) = \int [x - E(X)]^2 f(x)\, dx$$

Na prática, use a forma alternativa (vale para discretas e contínuas):

$$\mathrm{Var}(X) = E(X^2) - [E(X)]^2 \qquad\qquad DP(X) = \sqrt{\mathrm{Var}(X)}$$

A variância fica na unidade ao quadrado (reais²); o desvio-padrão volta à unidade original (reais).

### Propriedades lineares

$$E(aX + b) = a\,E(X) + b \qquad\qquad \mathrm{Var}(aX + b) = a^2\,\mathrm{Var}(X)$$

Somar uma constante b desloca a média, mas não muda a dispersão. Multiplicar por a muda a escala: Var(2X) = 4 Var(X).

### Momentos

| Momento | Fórmula | O que é |
|---|---|---|
| 1º em relação à origem | E(X) | A média |
| 2º em relação à origem | E(X²) | Usado para calcular a variância |
| Ordem r em relação à origem | E(Xʳ) = Σ xʳ p(x) ou ∫ xʳ f(x) dx | Caracteriza a forma da distribuição |
| Central de ordem r | E[(X − E(X))ʳ] | Afastamentos em relação à média |
| Central de 2ª ordem | E[(X − E(X))²] | A própria variância |

### Exemplos da aula

**Lucro por montagem (empresário).** X = lucro por conjunto, com valores 15; 10; 5; −5 e probabilidades 0,56; 0,23; 0,02; 0,19.

- E(X) = 15(0,56) + 10(0,23) + 5(0,02) − 5(0,19) = 8,40 + 2,30 + 0,10 − 0,95 = **R$ 9,85**
- E(X²) = 225(0,56) + 100(0,23) + 25(0,02) + 25(0,19) = 154,25
- Var(X) = 154,25 − 9,85² = 154,25 − 97,02 = 57,23, e DP(X) ≈ **R$ 7,57**
- Se os valores dobrarem (Z = 2X): E(Z) = 19,70

Leitura: o lucro médio é positivo, mas a dispersão é grande em relação a ele, ou seja, há risco relevante.

**Contratos vendidos por dia (consultoria).** x = 0, 1, 2, 3 com p = 0,10; 0,30; 0,40; 0,20.

- E(X) = 0,30 + 0,80 + 0,60 = 1,70 contrato/dia
- E(X²) = 0,30 + 1,60 + 1,80 = 3,70
- Var(X) = 3,70 − 2,89 = 0,81, e DP(X) = 0,90 contrato
- A R$ 1.000 por contrato, receita esperada diária = R$ 1.700

**Densidade f(x) = 2x em [0, 1] (contínua).** E(X) = ∫₀¹ 2x² dx = 2/3.

**Preço da saca de milho.** Y ~ U(80, 120), f(y) = 1/40. E(Y) = (1/40) × (120² − 80²)/2 = (1/40) × 4.000 = R$ 100. Vendendo 100 sacas, receita esperada = R$ 10.000.

## 3. Distribuições discretas

O segredo desta aula é reconhecer o modelo pelo enunciado: uma tentativa é Bernoulli, n tentativas independentes é Binomial, contagem num intervalo de tempo ou espaço é Poisson.

| Distribuição | Quando usar | Valores | Parâmetros | E(X) | Var(X) |
|---|---|---|---|---|---|
| Uniforme discreta | k valores igualmente prováveis | x₁, …, xₖ | k | média simples dos xᵢ | (1/k)[Σxᵢ² − (Σxᵢ)²/k] |
| Bernoulli | Uma tentativa, sucesso ou fracasso | 0 ou 1 | p | p | p(1 − p) |
| Binomial | n tentativas independentes, p constante | 0, 1, …, n | n, p | np | np(1 − p) |
| Poisson | Ocorrências num intervalo | 0, 1, 2, … | λ | λ | λ |

### Uniforme discreta

Cada um dos k valores tem probabilidade 1/k, e F(x) = (nº de valores ≤ x)/k. No dado, E(X) = 3,5 e Var(X) = 35/12 ≈ 2,92.

### Bernoulli

$$P(X = x) = p^x (1-p)^{1-x}, \quad x \in \{0, 1\}$$

Exemplo: proposta comercial com 30% de chance de aceite. P(X = 1) = 0,30; P(X = 0) = 0,70; E(X) = 0,30; Var(X) = 0,30 × 0,70 = 0,21.

### Binomial

X = número de sucessos em n tentativas. As quatro condições: n fixo, dois resultados por tentativa, p constante, tentativas independentes.

$$P(X = x) = \binom{n}{x} p^x (1-p)^{n-x}, \qquad \binom{n}{x} = \frac{n!}{x!\,(n-x)!}$$

Exemplo: 5 propostas, p = 0,30. P(X = 2) = 10 × 0,09 × 0,343 = **0,3087 (30,87%)**. E(X) = 1,5 cliente; Var(X) = 1,05.

### Poisson

X = número de ocorrências num intervalo (por hora, por mês, por peça), com λ = média de ocorrências nesse intervalo.

$$P(X = x) = \frac{e^{-\lambda} \lambda^x}{x!}, \qquad E(X) = \mathrm{Var}(X) = \lambda$$

Exemplo: central com média de 4 ligações/hora. P(X = 2) = e⁻⁴ × 16/2 = 8e⁻⁴ ≈ 8 × 0,0183 = **0,1465 (≈ 14,6%)**.

Atenção: λ tem que estar na mesma unidade de intervalo da pergunta. Se a média é 4 por hora e a pergunta é sobre meia hora, use λ = 2.

### Como identificar no enunciado

**Bernoulli, Binomial ou Poisson: o enunciado decide**

```mermaid
flowchart LR
    V["Variável discreta<br/><small>O que o enunciado descreve?</small>"] --> B["Bernoulli (p)<br/><small>Uma tentativa: sucesso ou fracasso</small>"]
    V --> N["Binomial (n, p)<br/><small>Sucessos em n tentativas independentes</small>"]
    V --> P["Poisson (λ)<br/><small>Contagem por intervalo (tempo, espaço)</small>"]
```

- “Um consumidor compra ou não compra” → Bernoulli
- “Quantos compram entre 10 consumidores” → Binomial
- “Quantos clientes chegam por hora” → Poisson

Pistas no texto: “em n tentativas/peças/pessoas” e uma porcentagem fixa apontam para Binomial; “em média X por hora/mês/km” aponta para Poisson.

## 4. Distribuições contínuas: uniforme e normal

Na uniforme a probabilidade é uma proporção de comprimentos; na normal ela sai da tabela Z depois de padronizar. Em ambas, P(X = x) = 0 e só se calculam intervalos.

### Uniforme contínua: X ~ U(α, β)

Todos os valores do intervalo [α, β] têm a mesma densidade. O gráfico é um retângulo de base β − α e altura 1/(β − α), com área 1.

$$f(x) = \frac{1}{\beta - \alpha}, \quad \alpha \le x \le \beta \qquad\qquad P(c \le X \le d) = \frac{d - c}{\beta - \alpha}$$

$$E(X) = \frac{\alpha + \beta}{2} \qquad \mathrm{Var}(X) = \frac{(\beta - \alpha)^2}{12} \qquad \sigma = \frac{\beta - \alpha}{\sqrt{12}}$$

$$F(x) = \frac{x - \alpha}{\beta - \alpha}, \quad \alpha \le x \le \beta \quad (F = 0 \text{ antes de } \alpha,\ F = 1 \text{ depois de } \beta)$$

Exemplo: atendimento X ~ U(10, 30) minutos. E(X) = 20 min; Var(X) = 400/12 ≈ 33,33; σ ≈ 5,77 min; P(15 ≤ X ≤ 25) = 10/20 = **50%**.

### Normal: X ~ N(μ, σ²)

Modela fenômenos concentrados em torno de uma média (notas, altura, erros de medição, renda). É definida por dois parâmetros: média μ e variância σ².

$$f(x) = \frac{1}{\sigma\sqrt{2\pi}} \, e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}, \quad -\infty < x < +\infty$$

Características que caem em prova:

- Formato de sino, simétrica em torno de μ
- Média = mediana = moda = μ
- Área total = 1; as caudas se aproximam do eixo sem tocá-lo
- Quanto maior σ, mais achatada e espalhada a curva
- A integral não tem solução elementar: por isso se usa padronização + tabela (ou software)

**Regra empírica 68–95–99,7:** cerca de 68% dos valores ficam a até 1σ da média, 95% a até 2σ e 99,7% a até 3σ.

### Padronização

$$Z = \frac{X - \mu}{\sigma} \sim N(0, 1)$$

Z diz quantos desvios-padrão o valor está acima (Z > 0) ou abaixo (Z < 0) da média. Padronizar permite usar uma única tabela para qualquer normal e comparar valores de distribuições diferentes.

**Roteiro de cálculo:**

1. Identifique μ e σ (cuidado: em N(70, 10²), σ = 10, não 100).
2. Converta cada limite em Z.
3. Consulte a tabela: ela dá P(Z ≤ z).
4. Ajuste: “maior que” = 1 − tabela; “entre” = tabela(z₂) − tabela(z₁); para Z negativo, P(Z ≤ −z) = 1 − P(Z ≤ z).

| Exemplo da aula | Padronização | Resultado |
|---|---|---|
| Notas N(70, 10²): P(X ≤ 85) | Z = 1,5 | 0,9332 (93,32%) |
| Notas N(70, 10²): P(60 ≤ X ≤ 80) | Z de −1 a 1 | 0,8413 − 0,1587 = 0,6826 |
| Renda N(3000, 500²): P(X < 4000) | Z = 2 | 0,9772 (97,72%) |
| Salário N(2500, 400²): P(X ≤ 2900) | Z = 1 | 0,8413 (84,13%) |

Valores da tabela que vale decorar: P(Z ≤ 1) = 0,8413; P(Z ≤ 1,5) = 0,9332; P(Z ≤ 2) = 0,9772; P(Z ≤ 3) = 0,9987.

### Uniforme × normal

|  | Uniforme contínua | Normal |
|---|---|---|
| Forma | Retângulo | Sino |
| Centro | (α + β)/2 | μ |
| Variância | (β − α)²/12 | σ² |
| Uso | Intervalos equiprováveis | Valores concentrados na média |
| Como calcular | Proporção de comprimentos | Padronização + tabela Z |

## 5. Formulário-resumo

Tudo o que você precisa ter na ponta da língua, numa tabela só.

| Conceito | Discreta | Contínua |
|---|---|---|
| Probabilidade | p(x) = P(X = x) | Área sob f(x); P(X = x) = 0 |
| Validade | 0 ≤ p(x) ≤ 1 e Σ p(x) = 1 | f(x) ≥ 0 e ∫ f(x) dx = 1 |
| FDA | F(x) = Σ p(xᵢ) para xᵢ ≤ x | F(x) = ∫ f até x; P(a ≤ X ≤ b) = F(b) − F(a) |
| Esperança | E(X) = Σ x p(x) | E(X) = ∫ x f(x) dx |
| 2º momento | E(X²) = Σ x² p(x) | E(X²) = ∫ x² f(x) dx |
| Variância | E(X²) − [E(X)]² | E(X²) − [E(X)]² |
| Desvio-padrão | √Var(X) | √Var(X) |

| Modelo | Probabilidade | E(X) | Var(X) |
|---|---|---|---|
| Bernoulli(p) | pˣ(1 − p)¹⁻ˣ | p | p(1 − p) |
| Binomial(n, p) | C(n, x) pˣ(1 − p)ⁿ⁻ˣ | np | np(1 − p) |
| Poisson(λ) | e⁻λ λˣ / x! | λ | λ |
| Uniforme U(α, β) | (d − c)/(β − α) | (α + β)/2 | (β − α)²/12 |
| Normal N(μ, σ²) | Z = (X − μ)/σ + tabela | μ | σ² |

Propriedades: E(aX + b) = aE(X) + b · Var(aX + b) = a²Var(X) · regra 68–95–99,7 na normal.

## 6. Exercícios das aulas resolvidos

Os exercícios das aulas de VA/FDA e de Esperança vieram sem resolução nos slides; as resoluções abaixo são minhas, conferidas por cálculo. Os de distribuições já vinham resolvidos e aparecem só como gabarito.

### Aula de VA e FDA — Exercício 1 (dado)

1. Valores possíveis: X = {1, 2, 3, 4, 5, 6}.
2. p(x) = 1/6 para x = 1, …, 6, e 0 nos demais.
3. P(X ≤ 3) = F(3) = 3/6 = **0,5 (50%)**.
4. E(X) = (1 + 2 + … + 6)/6 = 21/6 = **3,5**.
5. Interpretação: nenhum lançamento dá 3,5; é a média para a qual os resultados tendem após muitos lançamentos.

### Aula de VA e FDA — Exercício 2 (aprovação de crédito, Y ~ U(10, 50))

1. Contínua: o tempo pode assumir qualquer valor real entre 10 e 50 minutos (12; 12,5; 12,57…).
2. f(y) = 1/40 no intervalo, logo F(y) = 0 para y < 10; F(y) = (y − 10)/40 para 10 ≤ y ≤ 50; F(y) = 1 para y > 50.
3. P(Y ≤ 20) = F(20) = 10/40 = **0,25 (25%)**.
4. P(Y > 40) = 1 − F(40) = 1 − 30/40 = **0,25 (25%)**.

### Aula de Esperança — Exercício 1 (x = 0, 1, 2 com p = 0,2; 0,5; 0,3)

- E(X) = 0(0,2) + 1(0,5) + 2(0,3) = **1,1**
- E(X²) = 0 + 1(0,5) + 4(0,3) = **1,7**
- Var(X) = 1,7 − 1,1² = 1,7 − 1,21 = **0,49**
- DP(X) = √0,49 = **0,7**

### Aula de Esperança — Exercício 2 (f(x) = 2x em [0, 1])

Contexto: f é uma densidade válida porque f(x) ≥ 0 e ∫₀¹ 2x dx = [x²]₀¹ = 1. Como a densidade cresce com x, a massa de probabilidade se concentra perto de 1, e a média fica acima de 0,5.

$$E(X) = \int_0^1 2x^2\,dx = \tfrac{2}{3} \qquad E(X^2) = \int_0^1 2x^3\,dx = \tfrac{1}{2} \qquad \mathrm{Var}(X) = \tfrac{1}{2} - \tfrac{4}{9} = \tfrac{1}{18} \approx 0{,}0556$$

### Gabarito dos exercícios já resolvidos em aula

| Exercício | Modelo | Resposta |
|---|---|---|
| 40% compram após promoção, 1 consumidor | Bernoulli(0,40) | P(X = 1) = 0,40; P(X = 0) = 0,60 |
| 8 candidatos, p = 0,25, exatamente 3 | Binomial | ≈ 0,2076 |
| 6 clientes/hora, exatamente 4 | Poisson(6) | ≈ 0,1339 |
| 20 peças, 5% defeito, exatamente 2 | Binomial | ≈ 0,1887 |
| 3 emergências/hora, nenhuma | Poisson(3) | e⁻³ ≈ 0,0498 |
| Entrega U(2, 8) | Uniforme | E = 5 dias; Var = 3; P(3 ≤ X ≤ 6) = 0,5 |
| Salário N(2500, 400²), P(X ≤ 2900) | Normal | Z = 1 → 0,8413 |

## 7. Exercícios extras de prática

Nove questões novas no estilo das aulas, com gabarito no fim. Tente resolver antes de olhar.

1. Uma moeda honesta é lançada 4 vezes. Qual a probabilidade de sair exatamente 2 caras?
2. Um digitador comete em média 2 erros por página. Qual a probabilidade de uma página ter no máximo 1 erro?
3. O QI de uma população segue N(100, 15²). Qual a probabilidade de alguém ter QI acima de 130?
4. O tempo de espera por um ônibus é U(0, 60) minutos. Calcule E(X), Var(X) e P(X > 45).
5. Na consultoria da aula, E(X) = 1,7 e Var(X) = 0,81 contrato. Se o resultado diário for Y = 3X + 5, quanto valem E(Y) e Var(Y)?
6. Notas seguem N(70, 10²). Qual a probabilidade de uma nota entre 85 e 100?
7. Um banco concede crédito a 10 clientes; cada um tem 20% de chance de inadimplir, de forma independente. Calcule P(nenhum inadimplir), E(X) e Var(X).
8. Uma loja recebe em média 5 reclamações por semana. Qual a probabilidade de receber pelo menos uma numa semana?
9. Renda segue N(3000, 500²). Qual a probabilidade de um trabalhador ganhar mais de R$ 3.750?

### Gabarito

| Nº | Modelo | Resolução resumida | Resposta |
|---|---|---|---|
| 1 | Binomial(4; 0,5) | C(4, 2) × 0,5⁴ = 6/16 | 0,375 |
| 2 | Poisson(2) | e⁻²(1 + 2) = 3e⁻² | ≈ 0,4060 |
| 3 | Normal | Z = (130 − 100)/15 = 2 → 1 − 0,9772 | ≈ 0,0228 |
| 4 | Uniforme | E = 30; Var = 60²/12; P = 15/60 | 30 min; 300; 0,25 |
| 5 | Propriedades | E = 3(1,7) + 5; Var = 9(0,81) | 10,1; 7,29 |
| 6 | Normal | Z de 1,5 a 3 → 0,9987 − 0,9332 | ≈ 0,0655 |
| 7 | Binomial(10; 0,2) | 0,8¹⁰; np; np(1 − p) | ≈ 0,1074; 2; 1,6 |
| 8 | Poisson(5) | 1 − P(X = 0) = 1 − e⁻⁵ | ≈ 0,9933 |
| 9 | Normal | Z = 750/500 = 1,5 → 1 − 0,9332 | ≈ 0,0668 |

## 8. Erros comuns e checklist para a prova

### Erros que mais custam ponto

- Usar σ² no lugar de σ ao padronizar: em N(70, 10²) divide-se por 10, não por 100.
- Esquecer de elevar ao quadrado em Var(aX + b): o fator é a², e o b some.
- Confundir E(X²) com [E(X)]²: são diferentes, e a diferença entre eles é a variância.
- Calcular P(X = x) numa variável contínua: a resposta é sempre 0.
- Ler a tabela Z como “maior que”: ela dá P(Z ≤ z); para “maior que” use 1 − valor.
- Usar Poisson com λ na unidade errada (média por hora numa pergunta sobre 30 minutos).
- Aplicar Binomial sem checar independência e p constante.
- Achar que E(X) tem de ser um valor possível da variável.

### Checklist

- [ ] Sei classificar uma v.a. como discreta ou contínua e justificar
- [ ] Sei verificar se p(x) é uma função de probabilidade válida
- [ ] Sei montar a FDA de uma discreta e de uma uniforme contínua
- [ ] Sei calcular E(X), E(X²), Var(X) e DP(X) a partir de uma tabela
- [ ] Sei calcular E(X) e Var(X) por integral numa densidade simples
- [ ] Sei usar E(aX + b) e Var(aX + b)
- [ ] Sei escolher entre Bernoulli, Binomial e Poisson pelo enunciado
- [ ] Sei calcular C(n, x) e aplicar a fórmula da Binomial
- [ ] Sei aplicar a fórmula da Poisson (inclusive x = 0)
- [ ] Sei padronizar e usar a tabela Z para “até”, “maior que” e “entre”
- [ ] Sei a regra 68–95–99,7
- [ ] Sei interpretar os resultados em linguagem econômica (receita esperada, risco)

Fonte: slides do Prof. Dr. Adriano Paixão na pasta ESTATISTICAS do seu Drive (aula6_est_eco1_fp_fda, Est_eco1_esperanca_e_variancia, est_eco1_distrib_disretas, est_eco1_dist_continuas).
