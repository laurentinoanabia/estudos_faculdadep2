# P2 de 2026.1 resolvida (prova do período anterior)

> Prova que a professora aplicou no período anterior, usada como referência de estudo.
> Copiada da Parte 5 do [guia das Aulas 06 a 08](../resumos/03-guia-aulas-06-a-08-crescimento-desemprego-sistema-financeiro.md), onde estão também os conceitos extras (valor presente, multiplicador monetário, TQM e efeito Fisher) que caíram nela.

A prova tinha seis questões de 2,0 pontos, e o aluno devia responder cinco. As Q1, Q2 e Q4 usam as Aulas 06, 08 e 07; as Q3, Q5 e Q6 usam a Parte 1.E. Uma estratégia segura é fazer as três quantitativas mais diretas (Q2, Q4, Q5) e escolher duas entre Q1, Q3 e Q6.

## Questão 1 — Determinantes da produtividade

**Enunciado:** enumere e descreva quatro determinantes da produtividade e explique como o aumento da produtividade contribui para o crescimento de longo prazo.

**Resposta-modelo:**

1. **Capital físico por trabalhador (K/L):** estoque de equipamentos e estruturas usados na produção. É um fator produzido: resulta de investimento.
2. **Capital humano por trabalhador (H/L):** conhecimento e habilidades adquiridos por educação, treinamento e experiência. Também é produzido e tem custo de oportunidade.
3. **Recursos naturais por trabalhador (N/L):** insumos fornecidos pela natureza (terra, rios, minerais), renováveis ou não. Ajudam, mas não são indispensáveis (caso do Japão).
4. **Conhecimento tecnológico (A):** o que a sociedade sabe sobre as melhores formas de produzir. Difere do capital humano: tecnologia é o conhecimento disponível; capital humano é quanto dele os trabalhadores absorveram.

Tudo se resume em Y/L = A F(1, K/L, H/L, N/L), obtida da função de produção com retornos constantes de escala.

**Ligação com o crescimento:** como a renda de um país é igual à sua produção, o padrão de vida (renda por pessoa) só cresce se a produção por trabalhador crescer. O aumento da produtividade eleva a renda per capita, o consumo possível e, por sua vez, a capacidade de poupar e investir, realimentando o processo. Dois canais: (i) a acumulação de K/L e H/L, que eleva a produtividade mas com rendimentos decrescentes, então seu efeito sobre a **taxa** de crescimento é temporário e o efeito permanente é sobre o **nível**; (ii) o progresso tecnológico (A), que desloca a função de produção para cima e é a fonte do crescimento sustentado. Conclusão: no longo prazo, o padrão de vida é determinado pela produtividade, e políticas que a afetam (poupança, educação, P&D, direitos de propriedade, comércio) definem o padrão de vida das próximas gerações.

## Questão 2 — Poupança, investimento e juros

Dados: Y = 12.000; C = 7.400; T = 2.100; G = 1.900; I = 4.000 − 80r (r em %).

**a)** Poupança privada = Y − T − C = 12.000 − 2.100 − 7.400 = **2.500**. Poupança pública = T − G = 2.100 − 1.900 = **200** (superávit).

**b)** Poupança nacional S = 2.500 + 200 = **2.700** (confira: Y − C − G = 12.000 − 7.400 − 1.900 = 2.700). Em economia fechada, I = S = **2.700**. Conferência: C + I + G = 7.400 + 2.700 + 1.900 = 12.000 = Y.

**c)** No equilíbrio do mercado de fundos, I(r) = S: 4.000 − 80r = 2.700 → 80r = 1.300 → **r = 16,25%**.

**d)** Com G = 2.300, a poupança pública passa de superávit a **déficit** (T − G cai 400), e a **poupança nacional cai** na mesma medida, pois Y, C e T estão constantes. A **oferta de fundos se desloca para a esquerda**: no juro antigo, a demanda por fundos supera a oferta, e a **taxa de juros real sobe**. Com juro maior, menos projetos são rentáveis e o **investimento cai** (movimento ao longo da curva de investimento). É o **crowding out**. Observação para valorizar a resposta: como aqui a poupança não depende do juro (C fixo), o investimento cai exatamente o aumento de G (crowding out total). Se a poupança privada reagisse ao juro, a queda seria parcial. (Só para conferir, sem precisar escrever na prova: S = 2.300, r = 21,25%, I = 2.300.)

## Questão 3 — Valor presente

r = 6% ao ano; A = R$ 250.000 em 8 anos; B = R$ 380.000 em 15 anos.

**a)**

```latex
VP_A = \frac{250.000}{1{,}06^{8}} = \frac{250.000}{1{,}59385} \approx R\$\ 156.853{,}09
```

```latex
VP_B = \frac{380.000}{1{,}06^{15}} = \frac{380.000}{2{,}39656} \approx R\$\ 158.560{,}72
```

**b)** A **Proposta B** é mais vantajosa: seu valor presente é maior em cerca de R$ 1.707,63. Justificativa: dinheiro em datas diferentes só pode ser comparado na mesma data. O VP diz quanto seria preciso aplicar hoje, a 6% ao ano, para obter cada pagamento futuro. Embora B pague mais tarde, o valor nominal maior compensa os sete anos adicionais de espera a essa taxa.

**Nuance para análise crítica:** a escolha é sensível ao juro. As propostas empatam quando (1 + r)^7 = 380.000/250.000 = 1,52, ou seja, r ≈ 6,16%. Acima disso, A passa a ser melhor; a 7%, por exemplo, VP de A ≈ R$ 145.502 e VP de B ≈ R$ 137.729. Quanto maior o juro, mais se penaliza o pagamento distante.

## Questão 4 — Taxa de desocupação

Dados (em milhões): abaixo da idade de trabalhar 38,248; ocupados 101,976; desocupados 6,579; fora da força de trabalho 66,525.

**a)** Força de trabalho = 101,976 + 6,579 = **108,555 milhões**.

```latex
u = \frac{6{,}579}{108{,}555} \times 100 \approx 6{,}06\%
```

**Pegadinha:** os 38,248 milhões abaixo da idade de trabalhar **não entram em nenhuma conta**, nem na FT nem na PIA. Eles estão ali para testar se você sabe a definição. Se a prova pedisse mais: PIA = 101,976 + 6,579 + 66,525 = 175,080 milhões; taxa de participação = 108,555 / 175,080 ≈ 62,0%; nível de ocupação = 101,976 / 175,080 ≈ 58,2%.

**b) Resposta-modelo:** a taxa de desemprego é um termômetro do nível de atividade, com relação inversa. Quando a economia cresce, as empresas produzem mais, demandam mais trabalho e o desemprego cai; nas recessões, a produção cai, há demissões e o desemprego sobe. Essa é a parcela **cíclica** do desemprego, o desvio em relação à **taxa natural** (friccional + estrutural), que existe mesmo com a economia em equilíbrio. Uma taxa de cerca de 6% é baixa para o padrão brasileiro recente (na PNAD Contínua, chegou a cerca de 14% a 15% em 2020–2021) e sugere economia aquecida, operando perto ou acima do potencial, o que pode gerar pressão sobre salários e inflação. Ressalvas: o indicador exclui desalentados, não capta a subocupação por insuficiência de horas e pode ter respostas imprecisas; por isso deve ser lido junto com a taxa de participação, o nível de ocupação e a taxa de subutilização.

## Questão 5 — Multiplicador monetário

Reservas = R$ 100; sem reservas voluntárias; público deposita todo o dinheiro.

**a)** R = 10% → m = 1/0,10 = **10**. Oferta máxima de moeda = 10 × 100 = **R$ 1.000**.

**b)** R = 20% → m = 1/0,20 = **5**. Oferta máxima = 5 × 100 = **R$ 500**.

**Por que a oferta muda:** no sistema de reservas fracionárias, cada depósito permite empréstimos iguais à parte não retida, e esses empréstimos voltam como novos depósitos. Com alíquota de 20%, os bancos só podem emprestar 80% de cada depósito (antes, 90%): a cadeia de criação de moeda encolhe, e a mesma base de R$ 100 sustenta apenas R$ 500 em depósitos (antes, R$ 1.000). A oferta de moeda cai pela metade. É uma política **contracionista**: reduz a liquidez e o crédito, tende a elevar os juros e a desacelerar a atividade e a inflação. Vale citar que, sem as hipóteses do enunciado (reservas voluntárias, papel-moeda retido), o multiplicador efetivo seria menor que 1/R.

## Questão 6 — TQM e efeito Fisher

**a) Resposta-modelo:** a Teoria Quantitativa parte da identidade M × V = P × Y. Supondo a velocidade V estável e o produto real Y determinado por fatores reais (trabalho, capital, recursos e tecnologia, independentes da moeda no longo prazo), um aumento persistente de M só pode se refletir em P. Assim, o nível geral de preços sobe **na mesma proporção** do aumento da moeda, e o crescimento rápido e contínuo da moeda gera inflação alta e persistente: π ≈ %ΔM − %ΔY. A moeda é **neutra** no longo prazo (dicotomia clássica): afeta variáveis nominais, não as reais.

**b) Resposta-modelo:** pela equação de Fisher, i ≈ r + πe. No longo prazo, a taxa real r é determinada pela oferta e demanda de fundos para empréstimos (poupança e investimento) e, pela neutralidade da moeda, não é afetada pela inflação. Portanto, um aumento da inflação esperada eleva a **taxa nominal um para um** (os credores exigem compensação pela perda de poder de compra), enquanto a **taxa real permanece inalterada**. Exemplo: com r = 4% e πe subindo de 3% para 8%, i passa de cerca de 7% para cerca de 12%. Ressalva: no curto prazo, inflação não antecipada reduz a taxa real efetiva e redistribui renda dos credores para os devedores.
