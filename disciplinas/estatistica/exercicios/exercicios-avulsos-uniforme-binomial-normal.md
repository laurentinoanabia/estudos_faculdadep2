# Exercícios avulsos resolvidos: uniforme discreta, binomial e normal

Resolvidos em 15/12/2026. Os números são os da lista original.

## Questão 3(b) · Uniforme discreta em {1, 2, …, 10}

Cada valor tem probabilidade 1/10.

- E(X) = (1 + 2 + … + 10)/10 = 55/10 = **5,5**
- E(X²) = 385/10 = 38,5
- Var(X) = 38,5 − 5,5² = 38,5 − 30,25 = **8,25**
- Atalho para conferir (uniforme de 1 a k): Var(X) = (k² − 1)/12 = 99/12 = 8,25 ✓
- DP(X) = √8,25 ≈ 2,87

## Questão 5 · Binomial (n = 6, p = 0,30)

P(X = x) = C(n, x) · pˣ · (1 − p)ⁿ⁻ˣ

**(a) Exatamente 2 contratos:** 15 · 0,30² · 0,70⁴ = 15 · 0,09 · 0,2401 ≈ **0,3241 (32,41%)**

**(b) No máximo 1 contrato:** P(0) + P(1) = 0,70⁶ + 6 · 0,30 · 0,70⁵ = 0,1176 + 0,3025 ≈ **0,4202 (42,02%)**

**(c) Média e desvio-padrão:** E(X) = np = **1,8**; Var(X) = np(1 − p) = 1,26; DP(X) ≈ **1,12**

## Questão 8 · Normal (μ = 12.000; σ = 1.500)

**(a) Intervalo com cerca de 95% das lojas:** μ ± 2σ, de **R$ 9.000 a R$ 15.000** por semana.

**(b) Padronizar R$ 14.250:** Z = (14.250 − 12.000)/1.500 = **1,5**, ou seja, 1,5 desvio-padrão acima da média.

**(c) P(X > 14.250):** P(Z > 1,5) = 1 − 0,9332 = **0,0668 (6,68%)**

> **Pegadinha:** a tabela usada aqui dá P(Z ≤ z). Para "superior a", subtraia de 1.
