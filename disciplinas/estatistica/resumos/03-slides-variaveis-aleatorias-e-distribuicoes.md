# Estatística Econômica I — Variáveis aleatórias e distribuições (slides)

17 nov. 2026 · Ana Beatriz Laurentino

> Texto dos 17 slides da apresentação [Estatística Econômica I — Variáveis Aleatórias e Distribuições](https://claude.ai/artifact/5mHtY4uJaWJPPiXVJYfSrS). Os gráficos foram descritos em palavras. O [guia de estudos](01-guia-de-estudos-variaveis-aleatorias-e-distribuicoes.md) acompanha este material com exercícios resolvidos.

---

## 1. Variáveis aleatórias e distribuições de probabilidade

*Estatística Econômica I · síntese das aulas*

FDA, esperança e variância, distribuições discretas e contínuas. Material base: slides do Prof. Dr. Adriano Paixão (Bussab e Morettin, cap. 6 e 7).

---

## 2. Roteiro: quatro aulas, um fio condutor

| # | Aula | Conteúdo |
|---|---|---|
| 01 | Variáveis aleatórias e FDA | Discreta ou contínua; p(x), f(x) e a FDA |
| 02 | Esperança e variância | Centro, dispersão e momentos: retorno e risco |
| 03 | Distribuições discretas | Bernoulli, Binomial e Poisson |
| 04 | Distribuições contínuas | Uniforme, normal e padronização Z |

Primeiro se define a variável, depois ela é resumida por média e dispersão, e por fim entram os modelos prontos.

---

## 3. Uma variável aleatória dá um número a cada resultado do experimento

*Tema 1 · Variáveis aleatórias*

| Discreta | Contínua |
|---|---|
| Valores contáveis, em geral inteiros | Qualquer valor real num intervalo |
| Face obtida num dado; clientes atendidos por dia; inadimplentes numa carteira | Tempo de espera no banco; renda mensal de um trabalhador; preço da saca de milho |
| Descrita pela função de probabilidade p(x); P(X = x) pode ser maior que 0 | Descrita pela densidade f(x); P(X = x) = 0, só intervalos têm probabilidade |

---

## 4. A FDA acumula a probabilidade até o valor x

*Tema 1 · Função de probabilidade e FDA*

- **Função de probabilidade:** p(x) = P(X = x)
- **Condições:** 0 ≤ p(x) ≤ 1 e Σ p(x) = 1
- **FDA:** F(x) = P(X ≤ x) = Σ p(xᵢ), para xᵢ ≤ x

| Vendas/dia (x) | p(x) | F(x) |
|---|---|---|
| 0 | 0,10 | 0,10 |
| 1 | 0,20 | 0,30 |
| 2 | 0,35 | 0,65 |
| 3 | 0,25 | 0,90 |
| 4 | 0,10 | 1,00 |

Vender no máximo 2 unidades se lê direto na FDA: F(2) = 0,65, ou 65%.

---

## 5. No contínuo, probabilidade é área sob a densidade

*Tema 1 · Variável contínua*

Gráfico: densidade uniforme f(y) = 1/20 entre 0 e 20 minutos, com a faixa de 5 a 10 destacada (área = 0,25).

Tempo de espera Y, uniforme entre 0 e 20 minutos:

- P(5 ≤ Y ≤ 10) = 5 × 1/20 = 0,25
- F(y) = y/20, logo F(8) = 0,40

P(Y = 10) = 0. Para intervalos, use a FDA: P(a ≤ Y ≤ b) = F(b) − F(a).

---

## 6. A esperança é a média de longo prazo, ponderada pelas probabilidades

*Tema 2 · Esperança matemática*

- **Variável discreta:** E(X) = Σ x · p(x)
- **Variável contínua:** E(X) = ∫ x · f(x) dx

**3,5** é o valor esperado de um dado: (1 + 2 + … + 6)/6. Nenhuma face mostra 3,5; é para onde a média tende após muitos lançamentos.

**Propriedade linear:** E(aX + b) = a · E(X) + b. Dobrar todos os valores dobra a esperança. Exemplo contínuo da aula: f(x) = 2x em [0, 1] dá E(X) = 2/3.

---

## 7. A variância mede o quanto os valores se afastam da média

*Tema 2 · Variância e desvio-padrão*

**Forma prática (discreta ou contínua):** Var(X) = E(X²) − [E(X)]²

- **Definição:** Var(X) = Σ [x − E(X)]² · p(x), ou a integral no caso contínuo
- **Desvio-padrão:** DP(X) = √Var(X), de volta à unidade original (reais, minutos)
- **Propriedade:** Var(aX + b) = a² · Var(X): somar b não muda a dispersão

Em economia, esperança é retorno esperado; variância e desvio-padrão são risco.

---

## 8. Lucro esperado positivo, mas com risco relevante

*Tema 2 · Exemplo da aula*

Montagem de esfera e cilindro: lucro de R$ 15, R$ 10, R$ 5 ou prejuízo de R$ 5, com probabilidades 0,56; 0,23; 0,02 e 0,19.

| Medida | Valor | Conta |
|---|---|---|
| Lucro esperado, E(X) | R$ 9,85 | 15(0,56) + 10(0,23) + 5(0,02) − 5(0,19) |
| Variância, Var(X) | 57,23 | E(X²) − [E(X)]² = 154,25 − 9,85² |
| Desvio-padrão, DP(X) | R$ 7,57 | √57,23: quase tão grande quanto a própria média |

---

## 9. Momentos generalizam a média e a variância

*Tema 2 · Momentos*

| Momento | Fórmula | O que representa |
|---|---|---|
| 1º em relação à origem | E(X) | A média |
| 2º em relação à origem | E(X²) | Entra no cálculo da variância |
| Ordem r, origem | E(Xʳ) = Σ xʳ p(x) | Forma da distribuição |
| Central de ordem r | E[(X − E(X))ʳ] | Afastamentos da média |
| Central de 2ª ordem | E[(X − E(X))²] | A própria variância |

**Exemplo (contratos vendidos por dia):** E(X) = 1,70 · E(X²) = 3,70 · Var(X) = 0,81 · DP(X) = 0,90

---

## 10. Bernoulli, Binomial ou Poisson: o enunciado decide

*Tema 3 · Distribuições discretas*

| | Bernoulli (p) | Binomial (n, p) | Poisson (λ) |
|---|---|---|---|
| Situação | Uma tentativa: sucesso ou fracasso | Sucessos em n tentativas independentes | Ocorrências num intervalo de tempo ou espaço |
| Valores | 0 ou 1 | 0, 1, …, n | 0, 1, 2, … |
| Média e variância | E(X) = p · Var(X) = p(1 − p) | E(X) = np · Var(X) = np(1 − p) | E(X) = Var(X) = λ |
| Exemplo | Um consumidor compra ou não | Compradores entre 10 consumidores | Clientes que chegam por hora |

---

## 11. Binomial: quantos sucessos em n tentativas

*Tema 3 · Binomial*

- **Função de probabilidade:** P(X = x) = C(n, x) · pˣ · (1 − p)ⁿ⁻ˣ
- **Combinação:** C(n, x) = n! / [x! (n − x)!]
- **Condições:** n fixo, dois resultados por tentativa, p constante e tentativas independentes.

**Exemplo da aula:** 5 propostas, cada uma com 30% de aceite. Qual a chance de exatamente 2 aceitarem?

- C(5, 2) = 10
- 10 × 0,30² × 0,70³ = 10 × 0,09 × 0,343 = **30,87%**
- E(X) = 5 × 0,30 = 1,5 cliente · Var(X) = 1,05

---

## 12. Poisson: contagens num intervalo de tempo ou espaço

*Tema 3 · Poisson*

- **Função de probabilidade:** P(X = x) = e^(−λ) · λˣ / x!
- **Média e variância:** E(X) = Var(X) = λ
- λ é a média de ocorrências no intervalo e precisa estar na mesma unidade da pergunta: 4 por hora equivale a 2 por meia hora.

**Exemplo da aula:** uma central recebe em média 4 ligações por hora. Qual a chance de receber exatamente 2 numa hora?

- e^(−4) · 4² / 2! = 8 · e^(−4) ≈ 8 × 0,0183 ≈ **14,6%**
- Caso x = 0: P(X = 0) = e^(−λ). Com λ = 3, ≈ 4,98%.

---

## 13. Uniforme: probabilidade é a fração do intervalo

*Tema 4 · Uniforme contínua*

- **Densidade, X ~ U(α, β):** f(x) = 1/(β − α), para α ≤ x ≤ β
- **Probabilidade:** P(c ≤ X ≤ d) = (d − c)/(β − α)
- **Média e variância:** E(X) = (α + β)/2 · Var(X) = (β − α)²/12

**Exemplo da aula:** atendimento numa repartição, X ~ U(10, 30) minutos.

- E(X) = (10 + 30)/2 = 20 min
- Var(X) = 20²/12 ≈ 33,33 · σ ≈ 5,77 min
- P(15 ≤ X ≤ 25) = 10/20 = **50%**

---

## 14. Normal: valores concentrados em sino em torno da média

*Tema 4 · Distribuição normal*

Gráfico: curva normal com 68% da área entre μ − σ e μ + σ e 13,5% em cada faixa entre 1 e 2 desvios-padrão.

X ~ N(μ, σ²):

- Simétrica: média = mediana = moda = μ
- Área total 1; as caudas nunca tocam o eixo
- σ maior deixa a curva mais achatada

**Regra empírica:** 68% · 95% · 99,7% dentro de ±1σ, ±2σ e ±3σ da média.

---

## 15. Padronizar leva qualquer normal para uma única tabela

*Tema 4 · Padronização*

**Variável padronizada:** Z = (X − μ) / σ ~ N(0, 1)

1. Identifique μ e σ: em N(70, 10²), σ = 10
2. Converta cada limite em Z
3. A tabela dá P(Z ≤ z)
4. "Maior que": 1 − tabela; "entre": diferença

| Exemplo da aula | Pergunta | Z | Resultado |
|---|---|---|---|
| Notas, N(70, 10²) | P(X ≤ 85) | 1,5 | 0,9332 |
| Notas, N(70, 10²) | P(60 ≤ X ≤ 80) | −1 a 1 | 0,6826 |
| Renda, N(3000, 500²) | P(X < 4000) | 2 | 0,9772 |
| Salário, N(2500, 400²) | P(X ≤ 2900) | 1 | 0,8413 |

---

## 16. Formulário: os cinco modelos numa tabela

*Revisão*

| Modelo | Probabilidade | E(X) | Var(X) |
|---|---|---|---|
| Bernoulli (p) | pˣ (1 − p)^(1 − x) | p | p(1 − p) |
| Binomial (n, p) | C(n, x) pˣ (1 − p)^(n − x) | np | np(1 − p) |
| Poisson (λ) | e^(−λ) λˣ / x! | λ | λ |
| Uniforme U(α, β) | (d − c)/(β − α) | (α + β)/2 | (β − α)²/12 |
| Normal N(μ, σ²) | Z = (X − μ)/σ e tabela | μ | σ² |

Var(X) = E(X²) − [E(X)]² · E(aX + b) = aE(X) + b · Var(aX + b) = a²Var(X)

---

## 17. Para a prova: identifique o modelo, faça a conta e traduza o número em linguagem econômica

**Erros que mais custam ponto**

- Dividir por σ², e não por σ, ao padronizar
- Esquecer o a² em Var(aX + b)
- Confundir E(X²) com [E(X)]²
- Ler a tabela Z como "maior que"

**Leitura econômica**

- E(X) é retorno ou receita esperada
- DP(X) é o risco em torno dela
- Contínua: só intervalos têm probabilidade
- Guia de estudos com exercícios resolvidos acompanha este material
