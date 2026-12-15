# Prova 2 de 2026.2 resolvida (2ª avaliação)

> 2ª avaliação de Estatística Econômica I, Prof. Dr. Adriano Paixão, aplicada em 2026.2. Enunciado transcrito das fotos de uma prova.
> Teoria de apoio: [guia de estudos](../resumos/01-guia-de-estudos-variaveis-aleatorias-e-distribuicoes.md) e [Guia P2 com a Lista 3 resolvida](../resumos/02-guia-p2-lista-3-e-prova-anterior-resolvidas.md).

A prova tem 4 questões de 2,5 pontos, uma por bloco do conteúdo:

| Questão | Tema | Parecida com |
| --- | --- | --- |
| 1 | Esperança, variância e transformação linear | Lista 3, questão 1 |
| 2 | Normal e padronização Z | Lista 3, questão 8 |
| 3 | Bernoulli e Binomial | Lista 3, questões 4 e 5 |
| 4 | Poisson | Lista 3, questão 6 |

---

## Questão 1: Lucro mensal discreto (2,5 pontos)

X = lucro líquido mensal, em **dezenas de milhares de reais** (R$ 10 mil).

| Lucro x | −1 | 1 | 3 | 5 |
| --- | --- | --- | --- | --- |
| p(x) | 0,10 | 0,30 | 0,40 | 0,20 |

### a) E(X), E(X²), Var(X) e DP(X)

Monte a tabela de apoio: uma coluna para x · p(x) e outra para x² · p(x).

| x | p(x) | x · p(x) | x² | x² · p(x) |
| --- | --- | --- | --- | --- |
| −1 | 0,10 | −0,10 | 1 | 0,10 |
| 1 | 0,30 | 0,30 | 1 | 0,30 |
| 3 | 0,40 | 1,20 | 9 | 3,60 |
| 5 | 0,20 | 1,00 | 25 | 5,00 |
| **Soma** | 1,00 | **2,40** | | **9,00** |

1. **E(X) = Σ x · p(x) = 2,40**, ou seja, R$ 24 mil por mês em média.
2. **E(X²) = Σ x² · p(x) = 9,00**
3. **Var(X) = E(X²) − [E(X)]² = 9,00 − 2,40² = 9,00 − 5,76 = 3,24** (dezenas de mil R$)²
4. **DP(X) = √3,24 = 1,80**, ou seja, R$ 18 mil.

Interpretação: o lucro médio esperado é R$ 24 mil por mês, mas varia em torno disso com desvio típico de R$ 18 mil. O risco é alto em relação à média, e há 10% de chance de prejuízo.

### b) Novo lucro Y = 2X − 0,5

Y está no formato aX + b, com **a = 2** e **b = −0,5**.

1. **E(Y) = a · E(X) + b = 2 · 2,40 − 0,5 = 4,80 − 0,5 = 4,30**, ou seja, R$ 43 mil.
2. **Var(Y) = a² · Var(X) = 4 · 3,24 = 12,96** (o b não entra na variância).
3. DP(Y) = √12,96 = 3,60, ou seja, R$ 36 mil.

Interpretação: a reestruturação aumenta o retorno esperado de R$ 24 mil para R$ 43 mil (quase o dobro), mas o risco também cresce. O desvio-padrão dobra, de R$ 18 mil para R$ 36 mil, e a variância quadruplica. O custo fixo de 0,5 (R$ 5 mil) só reduz a média, sem mexer no risco.

---

## Questão 2: Gasto com alimentação, normal (2,5 pontos)

X ~ N(1.200; 250²): μ = 1.200 e σ = 250.
Valores dados: P(0 < Z < 1,00) = 0,3413 e P(0 < Z < 1,60) = 0,4452.

Atenção: a tabela desta prova dá a área **de 0 até z** (metade da curva), não a área até z. Cada metade da curva vale 0,5.

### a) P(X > 1.600)

1. Padronize: Z = (1.600 − 1.200) / 250 = 400 / 250 = **1,60**
2. P(X > 1.600) = P(Z > 1,60)
3. A área acima de 0 é 0,5. Tire a parte de 0 a 1,60: P(Z > 1,60) = 0,5 − 0,4452 = **0,0548**
4. **Resposta: ≈ 5,48%** das famílias gastam mais de R$ 1.600.

### b) P(950 < X < 1.450)

1. Padronize os dois limites:
    - Z₁ = (950 − 1.200) / 250 = −250 / 250 = **−1,00**
    - Z₂ = (1.450 − 1.200) / 250 = 250 / 250 = **1,00**
2. P(−1 < Z < 1) = P(−1 < Z < 0) + P(0 < Z < 1). Pela simetria, as duas partes são iguais.
3. P(−1 < Z < 1) = 2 · 0,3413 = **0,6826**
4. **Resposta: ≈ 68,26%** das famílias gastam entre R$ 950 e R$ 1.450. É a regra empírica: cerca de 68% ficam a até 1σ da média.

---

## Questão 3: Microcrédito, Bernoulli e Binomial (2,5 pontos)

p = 0,40 de aprovação, solicitantes independentes.

### a) Um solicitante

1. Uma tentativa com dois resultados (1 = aprovado, 0 = reprovado): **distribuição de Bernoulli com p = 0,40**.
2. P(X = x) = 0,40ˣ · 0,60¹⁻ˣ, para x ∈ {0, 1}. Logo, P(X = 1) = 0,40 e P(X = 0) = 0,60.
3. **E(X) = p = 0,40**
4. **Var(X) = p(1 − p) = 0,40 · 0,60 = 0,24**

### b) Lote de n = 5: no máximo 1 aprovação

Cinco tentativas independentes com p constante: **Binomial(n = 5; p = 0,40)**.

P(X ≤ 1) = P(X = 0) + P(X = 1)

1. P(X = 0) = C(5, 0) · 0,40⁰ · 0,60⁵ = 1 · 1 · 0,07776 = **0,07776**
2. P(X = 1) = C(5, 1) · 0,40¹ · 0,60⁴ = 5 · 0,40 · 0,1296 = **0,2592**
3. P(X ≤ 1) = 0,07776 + 0,2592 = **0,33696**
4. **Resposta: ≈ 33,70%**

Número esperado e desvio-padrão:

- **E(X) = np = 5 · 0,40 = 2,00** aprovações por lote
- Var(X) = np(1 − p) = 5 · 0,40 · 0,60 = 1,20
- **DP(X) = √1,20 ≈ 1,10** aprovação

---

## Questão 4: Reclamações por hora, Poisson (2,5 pontos)

λ = 2 reclamações por hora. Valores dados: e⁻² ≈ 0,1353 e e⁻⁸ ≈ 0,00034.

Fórmula: **P(X = x) = e^(−λ) · λ^x / x!**

### a) Exatamente 3 reclamações

1. P(X = 3) = e⁻² · 2³ / 3! = 0,1353 · 8 / 6
2. 8 / 6 = 1,3333, então 0,1353 · 1,3333 = **0,1804**
3. **Resposta: ≈ 18,04%**

### b) Pelo menos 2 reclamações

"Pelo menos 2" é 2, 3, 4, … (infinitos termos). Use o complemento:

P(X ≥ 2) = 1 − [P(X = 0) + P(X = 1)]

1. P(X = 0) = e⁻² · 2⁰ / 0! = 0,1353
2. P(X = 1) = e⁻² · 2¹ / 1! = 2 · 0,1353 = 0,2706
3. P(X = 0) + P(X = 1) = 0,4059
4. P(X ≥ 2) = 1 − 0,4059 = **0,5941**
5. **Resposta: ≈ 59,41%**

### c) Turno de 4 horas

1. Na Poisson, a taxa cresce na proporção do intervalo: λ_turno = 2 · 4 = **8 reclamações por turno**
2. Na Poisson, a média e a variância são iguais a λ: **E(X) = 8** e **Var(X) = 8**

O e⁻⁸ ≈ 0,00034 dado no enunciado serviria para calcular, por exemplo, a chance de nenhuma reclamação no turno: P(X = 0) = e⁻⁸ ≈ 0,034%. O item não pede isso.

---

## Resumo das respostas

| Item | Resposta |
| --- | --- |
| 1a | E(X) = 2,40; E(X²) = 9,00; Var(X) = 3,24; DP(X) = 1,80 |
| 1b | E(Y) = 4,30; Var(Y) = 12,96 (DP = 3,60) |
| 2a | P(X > 1.600) ≈ 0,0548 |
| 2b | P(950 < X < 1.450) ≈ 0,6826 |
| 3a | Bernoulli(0,40); E = 0,40; Var = 0,24 |
| 3b | P(X ≤ 1) ≈ 0,3370; E = 2; DP ≈ 1,10 |
| 4a | P(X = 3) ≈ 0,1804 |
| 4b | P(X ≥ 2) ≈ 0,5941 |
| 4c | λ_turno = 8; E = 8; Var = 8 |
