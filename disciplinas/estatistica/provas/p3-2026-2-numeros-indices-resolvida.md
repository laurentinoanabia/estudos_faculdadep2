# 3ª Avaliação — Estatística Econômica I

UFPB — Dept. de Economia · Prof. Dr. Adriano Paixão · 7 de dez. de 2026

**Nome:** Ana Beatriz Laurentino   **Matrícula:** \_\_\_\_\_\_\_\_\_\_\_\_

## Questão 1 — Teórica: Números Índices

**(a)** A diferença entre os dois índices está no período de onde vêm as quantidades usadas como peso. O índice de Laspeyres pondera os preços pelas quantidades do período-base (q₀). Ele responde quanto custaria, aos preços atuais, adquirir a mesma cesta consumida no período-base.

```math
I_L = \frac{\sum p_{it}\, q_{i0}}{\sum p_{i0}\, q_{i0}} \times 100
```

O índice de Paasche pondera pelas quantidades do período atual (qₜ). Ele compara o custo da cesta consumida hoje com o custo que essa mesma cesta teria aos preços do período-base.

```math
I_P = \frac{\sum p_{it}\, q_{it}}{\sum p_{i0}\, q_{it}} \times 100
```

Os índices simples (não ponderados) atribuem o mesmo peso a todos os bens, independentemente da sua participação no gasto total. Assim, a variação de preço de um item pouco consumido pesa tanto quanto a de um item essencial no orçamento. Quando há informação sobre as quantidades comercializadas, ignorá-la distorce a medida da variação do custo de vida.

**(b)** Quando o preço relativo de um bem sobe muito e existe um substituto próximo, os consumidores reduzem a quantidade desse bem e passam a consumir o substituto (efeito substituição). O índice de Laspeyres mantém fixa a cesta do período-base, que ainda contém a quantidade elevada do bem que encareceu. Por isso, ele atribui peso excessivo a esse bem e **superestima** o aumento do custo de vida.

O índice de Paasche, por usar as quantidades atuais já ajustadas à substituição, tende a **subestimar** esse aumento. Os dois funcionam, então, como limites superior e inferior da variação verdadeira do custo de vida.

O índice de Fisher é a média geométrica dos dois:

```math
I_F = \sqrt{I_L \times I_P}
```

Ele fica entre Laspeyres e Paasche e compensa os vieses opostos de cada um. Além disso, satisfaz os testes de reversão do tempo e de reversão dos fatores, razão pela qual é chamado de índice “ideal” e oferece uma aproximação melhor da variação real do custo de vida.

## Questão 2 — Cálculo: Números Índices

Primeiro, calculam-se os quatro somatórios necessários a partir da tabela:

| Produto | p₀·q₀ | pₜ·q₀ | p₀·qₜ | pₜ·qₜ |
| --- | --- | --- | --- | --- |
| Arroz | 20 × 4 = 80 | 25 × 4 = 100 | 20 × 3 = 60 | 25 × 3 = 75 |
| Feijão | 8 × 5 = 40 | 10 × 5 = 50 | 8 × 4 = 32 | 10 × 4 = 40 |
| Carne bovina | 30 × 6 = 180 | 40 × 6 = 240 | 30 × 4 = 120 | 40 × 4 = 160 |
| **Total (R$)** | **300** | **390** | **212** | **275** |

**(a) Índice de Laspeyres**

```math
I_L = \frac{\sum p_{it}\, q_{i0}}{\sum p_{i0}\, q_{i0}} \times 100 = \frac{390}{300} \times 100 = 130{,}00
```

Interpretação: a cesta consumida no período-base ficou 30,00% mais cara. Para manter o mesmo padrão de consumo de antes, a família precisaria gastar R$ 390,00 em vez de R$ 300,00.

**(b) Índice de Paasche**

```math
I_P = \frac{\sum p_{it}\, q_{it}}{\sum p_{i0}\, q_{it}} \times 100 = \frac{275}{212} \times 100 = 129{,}72
```

Interpretação: considerando a cesta efetivamente consumida no período atual, os preços subiram 29,72% em relação ao período-base.

**(c) Índice ideal de Fisher**

```math
I_F = \sqrt{I_L \times I_P} = \sqrt{1{,}3000 \times 1{,}2972} \times 100 = \sqrt{1{,}6863} \times 100 = 129{,}86
```

Interpretação: pelo índice de Fisher, o aumento de preços da cesta básica foi de 29,86%. O resultado confirma a relação esperada IP (129,72) < IF (129,86) < IL (130,00). As quantidades consumidas caíram em todos os produtos, sobretudo a carne, cujo preço subiu 33,33% (contra 25,00% do arroz e do feijão). Esse ajuste do consumo é o efeito substituição que faz o Laspeyres ficar acima do Paasche.

## Questão 3 — Teórica: Inflação, Deflação e Deflacionamento

**(a)** Os três conceitos descrevem o comportamento do nível geral de preços:

- **Inflação:** aumento generalizado e persistente do nível geral de preços da economia, que reduz o poder de compra da moeda.
- **Desinflação:** redução da *taxa* de inflação, que continua positiva. Os preços seguem subindo, mas em ritmo mais lento (por exemplo, a inflação passa de 10% para 6% ao ano).
- **Deflação:** queda generalizada e persistente do nível geral de preços, ou seja, taxa de inflação negativa.

O deflacionamento não é um fenômeno econômico, e sim um procedimento estatístico. Ele consiste em dividir uma série de valores nominais por um índice de preços, para expressá-la a preços constantes de um período-base e assim retirar o efeito da variação de preços. Esse procedimento é usado justamente em contextos de inflação, quando é preciso separar o que foi aumento de preços do que foi variação real. Por isso, deflacionar uma série não significa que houve deflação na economia.

**(b)** O **valor nominal** é medido a preços correntes, isto é, aos preços vigentes em cada período. O **valor real** é medido a preços constantes de um período-base e reflete o poder de compra efetivo, já descontada a variação de preços.

A relação entre crescimento nominal, inflação (π) e crescimento real é:

```math
1 + g_{real} = \frac{1 + g_{nominal}}{1 + \pi} \quad\Rightarrow\quad g_{real} = \frac{1{,}15}{1 + \pi} - 1
```

Portanto, houve **perda real de receita** se a inflação do período foi **superior a 15%**. Nesse caso, o faturamento cresceu menos que os preços e passou a comprar menos bens e serviços do que antes. Por exemplo, com inflação de 20%: 1,15 / 1,20 − 1 = −4,17%. Se a inflação for exatamente 15%, a receita real fica estável.

## Questão 4 — Cálculo: Inflação e Deflacionamento de Séries

**(a) Taxas de inflação**

A inflação de cada ano é a variação do índice de preços em relação ao ano anterior:

```math
\pi_{2023} = \frac{I_{2023}}{I_{2022}} - 1 = \frac{105}{100} - 1 = 0{,}0500 = 5{,}00\%
```

```math
\pi_{2024} = \frac{I_{2024}}{I_{2023}} - 1 = \frac{115}{105} - 1 = 0{,}0952 = 9{,}52\%
```

A inflação acumulada no biênio é obtida pela composição das taxas (e não pela soma):

```math
\pi_{acum} = (1 + 0{,}05)(1 + 0{,}0952) - 1 = \frac{115}{100} - 1 = 15{,}00\%
```

Interpretação: os preços subiram 5,00% em 2023 e aceleraram para 9,52% em 2024, acumulando alta de 15,00% entre 2022 e 2024.

**(b) Deflacionamento a preços de 2022**

Cada valor nominal é dividido pelo índice do respectivo ano, expresso em base unitária:

```math
Gasto\ Real_t = \frac{Gasto\ Nominal_t}{I_t / 100}
```

| Ano | Gasto nominal (R$ mi) | Índice (2022 = 100) | Cálculo | Gasto real a preços de 2022 (R$ mi) |
| --- | --- | --- | --- | --- |
| 2022 | 40,00 | 100,00 | 40,00 ÷ 1,00 | **40,00** |
| 2023 | 44,10 | 105,00 | 44,10 ÷ 1,05 | **42,00** |
| 2024 | 48,30 | 115,00 | 48,30 ÷ 1,15 | **42,00** |

**(c) Crescimento nominal e real entre 2022 e 2024**

```math
g_{nominal} = \frac{48{,}30}{40{,}00} - 1 = 0{,}2075 = 20{,}75\%
```

```math
g_{real} = \frac{42{,}00}{40{,}00} - 1 = 0{,}0500 = 5{,}00\%
```

Verificação pela relação exata entre as taxas: 1,2075 / 1,15 − 1 = 0,0500 = 5,00%.

**Conclusão econômica:** embora o gasto nominal tenha crescido 20,75%, a maior parte desse aumento apenas repôs a inflação de 15,00% do período. O crescimento real efetivo dos recursos aplicados em infraestrutura foi de apenas 5,00%, e ocorreu todo em 2023 (de R$ 40,00 mi para R$ 42,00 mi a preços de 2022). Em 2024, o gasto real ficou estagnado em R$ 42,00 mi, pois o aumento nominal de 9,52% foi exatamente igual à inflação do ano. Analisar apenas os valores nominais levaria à conclusão equivocada de uma expansão muito maior do programa.
