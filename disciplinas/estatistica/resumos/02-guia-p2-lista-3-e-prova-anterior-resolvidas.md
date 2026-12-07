# Guia de estudos: variáveis aleatórias, esperança e distribuições

Estatística Econômica I · Prof. Adriano Paixão · P2

> Versão em Markdown da página [Guia P2 Estatística Econômica I](https://claude.ai/artifact/28Vko6MeiHudGsQi8q9we9). A página original (com as soluções que abrem e fecham) também está salva em [`html/guia-p2-estatistica.html`](html/guia-p2-estatistica.html).

Tudo que está nas 4 aulas (FP/FDA, esperança e variância, discretas, contínuas) e na Lista 3, com a lista inteira resolvida passo a passo e 12 exercícios novos no mesmo estilo.

**1. Leia o mapa** Saber qual distribuição usar é metade da questão.

**2. Decore o formulário** E(X) e Var(X) de cada distribuição.

**3. Refaça a Lista 3** Tente sozinho(a), depois abra a solução.

**4. Faça os extras** Simulado com gabarito escondido.

## Como identificar a distribuição

| O enunciado fala de…                                             | Distribuição                   | Pistas no texto                                        |
|------------------------------------------------------------------|--------------------------------|--------------------------------------------------------|
| Uma tabela de valores com probabilidades                         | **Discreta genérica**          | “distribuição dada por”, tabela x \| P(X=x)            |
| Valores inteiros 1, …, k todos com a mesma chance                | **Uniforme discreta** $U\{1,\dots,k\}$ | “sorteia um número de 1 a 10”, dado honesto            |
| **Uma única** tentativa, sim/não                                 | **Bernoulli**(p)               | “um único solicitante”, “X = 1 se…, 0 caso contrário”  |
| **n tentativas independentes**, conta sucessos                   | **Binomial**(n, p)             | “6 visitas”, “amostra de 20 peças”, p constante        |
| Contagem de ocorrências **num intervalo** de tempo/espaço        | **Poisson**(λ)                 | “em média λ por hora/dia/m²”, sem n fixo               |
| Valor contínuo, todos os pontos de \[α, β\] igualmente prováveis | **Uniforme contínua** $U(\alpha,\beta)$ | “varia uniformemente entre 15 e 45 minutos”            |
| Valor contínuo em forma de sino, com média e desvio              | **Normal** $N(\mu,\sigma^2)$            | “distribui-se normalmente”, tabela Z, regra 68–95–99,7 |

**Atalho:** tem *n* fixo de tentativas? Binomial. Tem só uma “taxa média por intervalo”? Poisson. Uma tentativa só? Bernoulli.

## Conceitos essenciais

### Variável aleatória

Função que associa um número a cada resultado de um experimento aleatório.

- **Discreta:** valores contáveis (nº de clientes, nº de defeitos). Usa **função de probabilidade** $p(x)=P(X=x)$, com $0\le p(x)\le1$ e $\sum p(x)=1$.
- **Contínua:** qualquer valor num intervalo (tempo, renda, preço). Usa **função densidade** $f(x)$; probabilidade = **área** sob a curva. Área total = 1.

**Cai muito:** em variável contínua, $P(X=x)=0$ para qualquer valor exato. Por isso $P(X\le a)=P(X<a)$ no caso contínuo (no discreto *não*!).

### Função de distribuição acumulada (FDA)

$$F(x)=P(X\le x)$$

- Discreta: soma das probabilidades até x, $F(x)=\sum_{x_i\le x}p(x_i)$. Gráfico em **escada**.
- Contínua: área sob $f$ até x. Gráfico é uma **curva contínua**.
- Intervalos: $P(a< X\le b)=F(b)-F(a)$. Complemento: $P(X>a)=1-F(a)$.

### Esperança (valor esperado)

Média teórica de longo prazo, uma **média ponderada pelas probabilidades**. Não precisa ser um valor possível (dado: E = 3,5).

$$E(X)=\sum x_i\,p(x_i)\qquad\text{ou}\qquad E(X)=\int_a^b x\,f(x)\,dx$$

### Variância e desvio-padrão

Medem a dispersão em torno da média. Em economia: **esperança = retorno esperado**, **variância/DP = risco**.

$$Var(X)=E\big[(X-E(X))^2\big]=E(X^2)-[E(X)]^2\qquad DP(X)=\sqrt{Var(X)}$$

A variância fica na unidade ao quadrado (R\$²); o DP volta à unidade original (R\$).

### Propriedades lineares (sempre cai!)

$$E(aX+b)=a\,E(X)+b\qquad\qquad Var(aX+b)=a^2\,Var(X)\qquad\qquad DP(aX+b)=|a|\,DP(X)$$

A constante **b só desloca** e não muda a dispersão. A constante **a** muda a escala e entra **ao quadrado** na variância.

### Momentos

- **Momento de ordem r em relação à origem:** $E(X^r)$. O 1º é a média; o 2º, $E(X^2)$, é usado para calcular a variância.
- **Momento central de ordem r:** $E[(X-E(X))^r]$. Mede afastamentos em relação à média. O de 2ª ordem **é** a variância. Os de ordem maior descrevem a forma (3ª: assimetria; 4ª: caudas/achatamento).

## Formulário das distribuições

| Distribuição               | P(X = x) ou f(x)      | E(X)     | Var(X)   |
|----------------------------|-----------------------|----------|----------|
| Uniforme discreta $U\{1..k\}$ | $\frac1k$, x = 1, …, k | $\frac{k+1}{2}$ | $\frac{k^2-1}{12}$ |
| Bernoulli(p)               | $p^x(1-p)^{1-x}$, x ∈ {0,1}   | $p$ | $p(1-p)$ |
| Binomial(n, p)             | $\binom{n}{x}p^x(1-p)^{n-x}$              | $np$ | $np(1-p)$ |
| Poisson(λ)                 | $\dfrac{e^{-\lambda}\lambda^x}{x!}$              | $\lambda$ | $\lambda$ |
| Uniforme contínua $U(\alpha,\beta)$ | $\frac{1}{\beta-\alpha}$ em \[α, β\]  | $\frac{\alpha+\beta}{2}$ | $\frac{(\beta-\alpha)^2}{12}$ |
| Normal $N(\mu,\sigma^2)$            | sino; use $Z=\frac{X-\mu}{\sigma}$    | $\mu$ | $\sigma^2$ |

**Uniforme contínua:** $P(c\le X\le d)=\dfrac{d-c}{\beta-\alpha}$ (tamanho do pedaço ÷ tamanho total). FDA: $F(x)=\dfrac{x-\alpha}{\beta-\alpha}$.

**Combinação:** $\binom{n}{x}=\dfrac{n!}{x!(n-x)!}$. Exemplos: $\binom52=10,\ \binom62=15,\ \binom83=56,\ \binom{20}{2}=190$.

**Normal, regra empírica:** $\mu\pm\sigma\approx68\%$, $\mu\pm2\sigma\approx95\%$, $\mu\pm3\sigma\approx99{,}7\%$.

**Normal, simetria:** $P(Z\le -a)=1-P(Z\le a)$ e $P(Z>a)=1-P(Z\le a)$.

**Uniforme discreta (aula):** $E(X)=\frac1k\sum x_i$ e $Var(X)=\frac1k\sum x_i^2-\big(\frac1k\sum x_i\big)^2$. Para 1..k essas fórmulas dão $\frac{k+1}{2}$ e $\frac{k^2-1}{12}$.

## Lista 3 resolvida

Cada item mostra os dados, a fórmula usada, a substituição e uma conta por linha. Tente antes de abrir.

**Como cada solução está organizada:** **Dados:** o que o enunciado dá · **Fórmula:** qual fórmula usar · **Substituindo:** trocar as letras pelos números · **Contas:** uma operação por linha · **Resposta:** e o que ela significa.

Parte I · Questão 1 · Discreta e transformação linear

#### Retorno da carteira: X ∈ {−2, 0, 3, 5} com P = 0,15; 0,25; 0,40; 0,20

*Solução passo a passo*

##### (a) Valor esperado E(X)

1.  **Dados:** Os valores x e suas probabilidades estão na tabela do enunciado. Antes de tudo, confira que as probabilidades somam 1: 0,15 + 0,25 + 0,40 + 0,20 = 1 ✓
2.  **Fórmula:**
    $$E(X)=\sum x\cdot P(X=x)$$
    Em palavras: multiplique cada valor pela sua probabilidade e some tudo.
3.  **Contas:** Monte uma tabela; ela já serve para o item (b):

    | x    | P(X = x) | x · P             | x²  | x² · P           |
    |------|----------|-------------------|-----|------------------|
    | −2   | 0,15     | −2 × 0,15 = −0,30 | 4   | 4 × 0,15 = 0,60  |
    | 0    | 0,25     | 0 × 0,25 = 0      | 0   | 0 × 0,25 = 0     |
    | 3    | 0,40     | 3 × 0,40 = 1,20   | 9   | 9 × 0,40 = 3,60  |
    | 5    | 0,20     | 5 × 0,20 = 1,00   | 25  | 25 × 0,20 = 5,00 |
    | Soma | 1,00     | **1,90**          |     | **9,20**         |

    A soma da coluna x · P é a esperança: −0,30 + 0 + 1,20 + 1,00 = 1,90.
4.  **Resposta:** E(X) = 1,9 mil reais  
    Interpretação: se a carteira fosse observada por muitos dias, o retorno *médio* seria R\$ 1.900 por dia. Num dia específico o retorno será −2, 0, 3 ou 5 mil; o 1,9 é a média de longo prazo, não um valor que acontece.

##### (b) Segundo momento E(X²), variância e desvio-padrão

1.  **Fórmula:**
    $$E(X^2)=\sum x^2\cdot P(X=x)$$
    Mesma ideia da esperança, mas com cada valor **ao quadrado**.
2.  **Contas:** É a última coluna da tabela: 0,60 + 0 + 3,60 + 5,00 = **9,20**
3.  **Fórmula:**
    $$Var(X)=E(X^2)-[E(X)]^2$$
    “Média dos quadrados” menos “quadrado da média”.
4.  **Substituindo:** $Var(X)=9{,}2-(1{,}9)^2$
5.  **Contas:** $(1{,}9)^2=1{,}9\times1{,}9=3{,}61$  
    $Var(X)=9{,}2-3{,}61=5{,}59$
6.  **Fórmula:**
    $$DP(X)=\sqrt{Var(X)}$$
7.  **Contas:** $DP(X)=\sqrt{5{,}59}\approx2{,}364$
8.  **Resposta:** E(X²) = 9,2 Var(X) = 5,59 (mil R\$)² DP(X) ≈ 2,36 mil reais  
    O DP diz que o retorno costuma se afastar cerca de R\$ 2.360 da média: é a medida de risco da carteira.

##### (c) Retorno ajustado Y = 2X − 0,5

1.  **Dados:** Y está no formato **aX + b**, com **a = 2** (alavancagem) e **b = −0,5** (taxa). Do item anterior: E(X) = 1,9 e Var(X) = 5,59.
2.  **Fórmula:**
    $$E(aX+b)=a\cdot E(X)+b$$
3.  **Substituindo:** $E(Y)=2\cdot1{,}9+(-0{,}5)$
4.  **Contas:** $2\cdot1{,}9=3{,}8$  
    $3{,}8-0{,}5=3{,}3$
5.  **Fórmula:**
    $$Var(aX+b)=a^2\cdot Var(X)$$
    O **b some**: somar ou tirar uma constante só desloca todos os valores, não muda o quanto eles se espalham. O **a vai ao quadrado**.
6.  **Substituindo:** $Var(Y)=2^2\cdot5{,}59$
7.  **Contas:** $2^2=4$  
    $4\cdot5{,}59=22{,}36$
8.  **Resposta:** E(Y) = 3,3 mil reais Var(Y) = 22,36  
    A alavancagem dobra o retorno esperado (menos a taxa), mas multiplica a variância por 4 (o DP dobra: $\sqrt{22{,}36}\approx4{,}73$). Mais retorno, mais risco.

Parte I · Questão 2 · Conceitual

#### Diferença entre E(X), E(Xʳ) e E\[(X − E(X))ʳ\]; papel do desvio-padrão

*Resposta modelo*

| Medida                                           | Fórmula (discreta) | O que mede                                                                                        | Leitura econômica                                                        |
|--------------------------------------------------|--------------------|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| **Esperança** E(X)                               | $\sum x\,p(x)$          | O centro da distribuição: média ponderada pelas probabilidades                                    | Retorno esperado de longo prazo                                          |
| **Momento de ordem r em relação à origem** E(Xʳ) | $\sum x^r\,p(x)$          | Média das potências dos valores, medidas a partir do zero. r = 1 é a média; r = 2 é E(X²)         | Sozinho não tem leitura direta; E(X²) é a peça para calcular a variância |
| **Momento central de ordem r** E\[(X − E(X))ʳ\]  | $\sum (x-\mu)^r\,p(x)$          | Afastamentos **em relação à média**. r = 2 é a variância; r = 3 e 4 descrevem assimetria e caudas | Dispersão e forma dos resultados possíveis                               |

**Papel do desvio-padrão:** $DP=\sqrt{Var}$ volta para a unidade da variável (R\$). É a medida de **risco**: dois investimentos podem ter o mesmo retorno esperado e DPs bem diferentes. O de maior DP tem resultados mais espalhados, ou seja, mais chance de ficar longe da média, inclusive com perdas.

Parte II · Questão 3 · Uniforme discreta

#### Sorteio X ~ U{1, …, 10}

*Solução passo a passo*

##### (a) Função de probabilidade e F(4)

1.  **Dados:** X assume os valores 1, 2, …, 10, todos com a mesma chance. Número de valores: **k = 10**.
2.  **Fórmula:**
    $$P(X=x)=\frac{1}{k},\quad x=1,2,\dots,k$$
3.  **Substituindo:** $P(X=x)=\frac{1}{10}=0{,}1$ para x = 1, 2, …, 10 (e 0 para qualquer outro valor).
4.  **Fórmula:**
    $$F(x)=P(X\le x)=\text{soma das probabilidades até } x$$
5.  **Contas:** $F(4)=P(1)+P(2)+P(3)+P(4)=0{,}1+0{,}1+0{,}1+0{,}1=0{,}4$
6.  **Resposta:** P(X = x) = 1/10 F(4) = 0,4 (40% de chance de sortear um lote de 1 a 4)

##### (b) Esperança e variância

1.  **Fórmula:**
    $$E(X)=\frac{1}{k}\sum x_i$$
    Como todos têm a mesma probabilidade, a esperança é a média simples dos valores.
2.  **Contas:** $1+2+3+\dots+10=55$  
    $E(X)=\frac{55}{10}=5{,}5$
3.  **Fórmula:**
    $$Var(X)=\frac{1}{k}\sum x_i^2-\Big(\frac{1}{k}\sum x_i\Big)^2$$
    É o mesmo “E(X²) − \[E(X)\]²” de sempre.
4.  **Contas:** Soma dos quadrados: 1 + 4 + 9 + 16 + 25 + 36 + 49 + 64 + 81 + 100 = 385  
    $E(X^2)=\frac{385}{10}=38{,}5$  
    $[E(X)]^2=5{,}5^2=30{,}25$  
    $Var(X)=38{,}5-30{,}25=8{,}25$
5.  **Conferência:** Atalho para 1..k: $E=\frac{k+1}{2}=\frac{11}{2}=5{,}5$ e $Var=\frac{k^2-1}{12}=\frac{99}{12}=8{,}25$ ✓
6.  **Resposta:** E(X) = 5,5 Var(X) = 8,25

Parte II · Questão 4 · Bernoulli

#### Inadimplência de um único solicitante, p = 0,18

*Solução passo a passo*

1.  **Dados:** **Um único** solicitante e só dois resultados (inadimplente ou não). Sucesso = inadimplência, então **p = 0,18** e 1 − p = 0,82.
2.  **Identificar:** Uma tentativa, dois resultados → **Bernoulli(p = 0,18)**.
3.  **Fórmula:**
    $$P(X=x)=p^x(1-p)^{1-x},\quad x\in\{0,1\}$$
4.  **Substituindo:** $P(X=x)=0{,}18^x\cdot0{,}82^{1-x}$
5.  **Contas:** x = 1: $0{,}18^1\cdot0{,}82^0=0{,}18\cdot1=0{,}18$  
    x = 0: $0{,}18^0\cdot0{,}82^1=1\cdot0{,}82=0{,}82$
6.  **Fórmula:**
    $$E(X)=p\qquad Var(X)=p(1-p)$$
7.  **Contas:** $E(X)=0{,}18$  
    $Var(X)=0{,}18\times0{,}82=0{,}1476$
8.  **Resposta:** Bernoulli(0,18) E(X) = 0,18 Var(X) = 0,1476

Parte II · Questão 5 · Binomial

#### 6 visitas, p = 0,30 de fechar contrato

*Solução passo a passo*

1.  **Dados:** Número fixo de tentativas **n = 6**, independentes, cada uma com **p = 0,3** de sucesso (1 − p = 0,7). X conta os sucessos → **Binomial(6; 0,3)**.
2.  **Fórmula:**
    $$P(X=x)=\binom{n}{x}\,p^x\,(1-p)^{n-x}\qquad \binom{n}{x}=\frac{n!}{x!\,(n-x)!}$$
    $\binom{n}{x}$ conta de quantas formas os x sucessos podem aparecer entre as n tentativas.

##### (a) Exatamente 2 contratos: P(X = 2)

1.  **Substituindo:** $P(X=2)=\binom{6}{2}(0{,}3)^2(0{,}7)^{4}$  (n − x = 6 − 2 = 4)
2.  **Contas:** $\binom62=\frac{6!}{2!\,4!}=\frac{6\times5}{2\times1}=15$  
    $(0{,}3)^2=0{,}09$  
    $(0{,}7)^4=0{,}7\times0{,}7\times0{,}7\times0{,}7=0{,}2401$  
    $15\times0{,}09=1{,}35$  
    $1{,}35\times0{,}2401=0{,}3241$
3.  **Resposta:** P(X = 2) ≈ 0,3241 (32,41%)

##### (b) No máximo 1 contrato: P(X ≤ 1)

1.  **Ideia:** “No máximo 1” = 0 **ou** 1 contrato. Então $P(X\le1)=P(X=0)+P(X=1)$.
2.  **Contas:** x = 0: $\binom60(0{,}3)^0(0{,}7)^6=1\times1\times0{,}117649=0{,}117649$
3.  **Contas:** x = 1: $\binom61(0{,}3)^1(0{,}7)^5=6\times0{,}3\times0{,}16807=1{,}8\times0{,}16807=0{,}302526$
4.  **Somando:** $0{,}117649+0{,}302526=0{,}420175$
5.  **Resposta:** P(X ≤ 1) ≈ 0,4202 (42,02%)

##### (c) Média e desvio-padrão

1.  **Fórmula:**
    $$E(X)=np\qquad Var(X)=np(1-p)\qquad DP=\sqrt{Var(X)}$$
2.  **Contas:** $E(X)=6\times0{,}3=1{,}8$  
    $Var(X)=6\times0{,}3\times0{,}7=1{,}26$  
    $DP=\sqrt{1{,}26}\approx1{,}12$
3.  **Resposta:** E(X) = 1,8 contrato DP ≈ 1,12 contrato  
    Em média a equipe fecha 1,8 contrato por semana, com variação típica de cerca de 1 contrato para mais ou para menos.

Parte II · Questão 6 · Poisson

#### λ = 5 chamados urgentes por hora, e⁻⁵ ≈ 0,00674

*Solução passo a passo*

1.  **Dados:** Conta ocorrências num intervalo (por hora), com média **λ = 5**. Não há número fixo de tentativas → **Poisson(5)**.
2.  **Fórmula:**
    $$P(X=x)=\frac{e^{-\lambda}\,\lambda^x}{x!}$$
    Lembre: $0!=1$, $1!=1$, $2!=2$, $3!=3\times2\times1=6$, e qualquer número elevado a 0 é 1.

##### (a) Exatamente 3 chamados: P(X = 3)

1.  **Substituindo:** $P(X=3)=\dfrac{e^{-5}\cdot5^3}{3!}$
2.  **Contas:** $5^3=125$  
    $3!=6$  
    $e^{-5}\cdot125=0{,}00674\times125=0{,}8425$  
    $0{,}8425\div6=0{,}1404$
3.  **Resposta:** P(X = 3) ≈ 0,1404 (14,04%)

##### (b) Pelo menos 2 chamados: P(X ≥ 2)

1.  **Ideia:** “Pelo menos 2” é 2, 3, 4, … até o infinito: impossível somar tudo. Use o **complemento**: $P(X\ge2)=1-[P(X=0)+P(X=1)]$.
2.  **Contas:** x = 0: $\frac{e^{-5}\cdot5^0}{0!}=\frac{0{,}00674\times1}{1}=0{,}00674$
3.  **Contas:** x = 1: $\frac{e^{-5}\cdot5^1}{1!}=\frac{0{,}00674\times5}{1}=0{,}0337$
4.  **Somando:** $0{,}00674+0{,}0337=0{,}04044$  
    $1-0{,}04044=0{,}95956$
5.  **Resposta:** P(X ≥ 2) ≈ 0,9596 (95,96%)

##### (c) Esperança e variância

1.  **Fórmula:**
    $$E(X)=\lambda\qquad Var(X)=\lambda$$
    Na Poisson, média e variância são iguais.
2.  **Resposta:** E(X) = 5 Var(X) = 5

Parte III · Questão 7 · Uniforme contínua

#### Espera X ~ U(15, 45) minutos

*Solução passo a passo*

1.  **Dados:** Limite inferior **α = 15**, limite superior **β = 45**. Tamanho do intervalo: β − α = 30.

##### (a) Densidade e P(X = 25)

1.  **Fórmula:**
    $$f(x)=\frac{1}{\beta-\alpha}\ \text{ para } \alpha\le x\le\beta,\quad 0 \text{ fora}$$
2.  **Substituindo:** $f(x)=\frac{1}{45-15}=\frac{1}{30}$ para 15 ≤ x ≤ 45, e 0 fora desse intervalo.
3.  **P(X = 25):** Em variável contínua, probabilidade é **área**. Um ponto tem largura zero, então a área é zero.
4.  **Resposta:** f(x) = 1/30 P(X = 25) = 0

##### (b) Média, variância e desvio-padrão

1.  **Fórmula:**
    $$E(X)=\frac{\alpha+\beta}{2}\qquad Var(X)=\frac{(\beta-\alpha)^2}{12}\qquad \sigma=\sqrt{Var(X)}$$
2.  **Contas:** $E(X)=\frac{15+45}{2}=\frac{60}{2}=30$
3.  **Contas:** $Var(X)=\frac{(45-15)^2}{12}=\frac{30^2}{12}=\frac{900}{12}=75$
4.  **Contas:** $\sigma=\sqrt{75}\approx8{,}66$
5.  **Resposta:** E(X) = 30 min Var(X) = 75 min² σ ≈ 8,66 min

##### (c) P(20 ≤ X ≤ 32)

1.  **Fórmula:**
    $$P(c\le X\le d)=\frac{d-c}{\beta-\alpha}$$
    Tamanho do pedaço pedido ÷ tamanho do intervalo todo (é a área de um retângulo).
2.  **Substituindo:** c = 20, d = 32: $P=\frac{32-20}{45-15}$
3.  **Contas:** $\frac{12}{30}=0{,}4$
4.  **Resposta:** P(20 ≤ X ≤ 32) = 0,4 (40%)

Parte III · Questão 8 · Normal e regra empírica

#### Faturamento X ~ N(12000, 1500²)

*Solução passo a passo*

1.  **Dados:** Em N(μ, σ²): **μ = 12.000** e **σ = 1.500**. Atenção: o 1500² do enunciado é a variância; o desvio-padrão é 1500.

##### (a) Intervalo com ~95% das lojas

1.  **Fórmula:**
    $$P(\mu-2\sigma\le X\le\mu+2\sigma)\approx95\%$$
    Regra empírica: 1σ → 68%, 2σ → 95%, 3σ → 99,7%.
2.  **Contas:** $2\sigma=2\times1500=3000$  
    $\mu-2\sigma=12000-3000=9000$  
    $\mu+2\sigma=12000+3000=15000$
3.  **Resposta:** R\$ 9.000 a R\$ 15.000

##### (b) Padronizar R\$ 14.250

1.  **Fórmula:**
    $$Z=\frac{X-\mu}{\sigma}$$
    Z diz quantos desvios-padrão o valor está acima (Z positivo) ou abaixo (Z negativo) da média.
2.  **Substituindo:** $Z=\frac{14250-12000}{1500}$
3.  **Contas:** $14250-12000=2250$  
    $2250\div1500=1{,}5$
4.  **Resposta:** Z = 1,5: a loja fatura 1,5 desvio-padrão acima da média do centro comercial.

##### (c) P(X \> 14.250)

1.  **Ideia:** Pelo item (b), X = 14.250 corresponde a Z = 1,5. Então $P(X>14250)=P(Z>1{,}5)$.
2.  **Fórmula:**
    $$P(Z>z)=1-P(Z\le z)$$
    A tabela dá a área **à esquerda** (≤). Para “maior que”, faça 1 menos a tabela.
3.  **Contas:** $1-0{,}9332=0{,}0668$
4.  **Resposta:** P(X \> 14.250) ≈ 0,0668 (6,68%)

Parte III · Questão 9 · Padronização e comparação

#### Linha A ~ N(500, 40²), Linha B ~ N(620, 50²)

*Solução passo a passo*

1.  **Dados:** Linha A: μ = 500, σ = 40. Linha B: μ = 620, σ = 50.

##### (a) Quem teve melhor desempenho relativo?

1.  **Fórmula:**
    $$Z=\frac{X-\mu}{\sigma}$$
    As linhas têm médias e desvios diferentes, então não dá para comparar 560 com 685 direto. O Z coloca as duas na mesma escala.
2.  **Linha A:** $Z_A=\frac{560-500}{40}=\frac{60}{40}=1{,}5$
3.  **Linha B:** $Z_B=\frac{685-620}{50}=\frac{65}{50}=1{,}3$
4.  **Comparar:** 1,5 \> 1,3.
5.  **Resposta:** Linha A teve melhor desempenho relativo: ficou 1,5 DP acima da sua média, contra 1,3 DP da Linha B (mesmo produzindo menos em números absolutos).

##### (b) P(460 ≤ X_A ≤ 540)

1.  **Padronizar:** Limite de baixo: $Z_1=\frac{460-500}{40}=\frac{-40}{40}=-1$  
    Limite de cima: $Z_2=\frac{540-500}{40}=\frac{40}{40}=1$
2.  **Fórmula:**
    $$P(z_1\le Z\le z_2)=P(Z\le z_2)-P(Z\le z_1)$$
    Área até o limite de cima menos a área até o limite de baixo.
3.  **Substituindo:** $P(-1\le Z\le1)=P(Z\le1)-P(Z\le-1)$
4.  **Contas:** $0{,}8413-0{,}1587=0{,}6826$
5.  **Resposta:** ≈ 0,6826 (68,26%): é o “68%” da regra empírica, pois o intervalo é μ ± 1σ.

## Prova anterior resolvida (Unidade II)

A avaliação da Unidade II do semestre passado, com o enunciado completo de cada questão e a resolução no mesmo formato da lista. Dá para fazer como simulado: leia o enunciado, resolva no papel e só depois abra a solução. Os quadros vermelhos mostram onde a prova corrigida perdeu pontos.

**Instruções da prova original:** leia atentamente cada questão antes de responder. Justifique suas respostas sempre que necessário. Total: 10 pontos (Q1 2,0 · Q2 2,0 · Q3 1,0 · Q4 1,0 · Q5 1,0 · Q6 1,0 · Q7 2,0).

**Lição geral da correção:** a nota caiu muito por **falta de conta escrita** (“como você chegou a esses resultados?”, “o cálculo deve estar na prova”, “cadê os cálculos?”). Sempre escreva: fórmula → substituição → resultado. Resposta certa sem conta vale pouco.

Questão 1 · 2,0 pts · Verdadeiro ou falso

#### Classifique e justifique as falsas

Analise as afirmativas a seguir e classifique-as como verdadeiras (V) ou falsas (F). Justifique as afirmativas consideradas falsas.

1.  Uma variável aleatória é uma função que associa um número real a cada resultado do espaço amostral de um experimento não aleatório.
2.  Uma variável aleatória contínua pode assumir qualquer valor pertencente a determinado intervalo, e suas probabilidades são calculadas por meio da área sob a função densidade.
3.  Para uma variável aleatória contínua X, a probabilidade P(X = x) pode ser positiva quando x corresponde ao valor médio da distribuição.
4.  Se X é uma variável aleatória discreta, então a soma das probabilidades associadas a todos os seus possíveis valores deve ser igual a 1.
5.  Uma variável aleatória discreta pode ser obtida por contagem, enquanto uma variável aleatória contínua é normalmente obtida por mensuração.
6.  A esperança matemática representa necessariamente um valor que a variável aleatória pode assumir.
7.  A variância mede a dispersão dos valores da variável aleatória em torno de sua função de acumulação.
8.  Duas variáveis aleatórias que possuem a mesma esperança matemática também possuem necessariamente a mesma variância e a mesma distribuição.
9.  Tanto para variáveis discretas quanto para contínuas, a função de distribuição acumulada é definida por F(x) = P(X ≤ x).
10. Se Y = aX + b, em que a e b são constantes, então E(Y) = aE(X) + b e Var(Y) = aVar(X) + b.

*Gabarito com justificativas*

| Item                                                                      | V/F   | Por quê                                                                                                                    |
|---------------------------------------------------------------------------|-------|----------------------------------------------------------------------------------------------------------------------------|
| 1\. VA associa número a resultado de experimento *não aleatório*          | **F** | A variável aleatória é definida sobre o espaço amostral de um experimento **aleatório**.                                   |
| 2\. VA contínua assume qualquer valor num intervalo; probabilidade = área | **V** | É a definição: $P(a\le X\le b)=\int_a^b f(x)\,dx$.                                                                                                  |
| 3\. Contínua: P(X = x) pode ser positiva na média                         | **F** | Na contínua, $P(X=x)=0$ para **qualquer** x, inclusive a média. Um ponto não tem área.                                      |
| 4\. Discreta: probabilidades somam 1                                      | **V** | $\sum P(X=x)=1$.                                                                                                                 |
| 5\. Discreta por contagem, contínua por mensuração                        | **V** | Ex.: nº de clientes (conta) × renda, altura, tempo (mede).                                                                 |
| 6\. E(X) é necessariamente um valor que X pode assumir                    | **F** | Contraexemplo: num dado, E(X) = 3,5, que nunca sai. Também na Q3 abaixo: E(X) = 4,5 vendas.                                |
| 7\. Variância mede dispersão em torno da *função de acumulação*           | **F** | Mede a dispersão em torno da **média**: $Var(X)=E[(X-\mu)^2]$.                                                                         |
| 8\. Mesma esperança ⇒ mesma variância e distribuição                      | **F** | Contraexemplo: X = 0 sempre e Y = −1 ou 1 com prob. ½. Ambas têm média 0, mas Var(X) = 0 e Var(Y) = 1.                     |
| 9\. F(x) = P(X ≤ x) vale para discretas e contínuas                       | **V** | A FDA tem a mesma definição nos dois casos.                                                                                |
| 10\. Y = aX + b ⇒ E(Y) = aE(X) + b e Var(Y) = aVar(X) + b                 | **F** | A esperança está certa, mas $Var(Y)=a^2\,Var(X)$: o a entra **ao quadrado** e o b **some** (somar constante só desloca, não espalha). |

**Erro da prova corrigida:** o item 7 foi marcado V. Cuidado com a pegadinha: a palavra-chave certa é “média”, não “função de acumulação”.

Questão 2 · 2,0 pts · Dissertativa

#### Discorra sobre as principais distribuições: conceito, fórmulas e aplicações

Discorra sobre as principais distribuições estudadas em sala. Apresente cada uma delas com suas principais características: conceito, fórmulas e aplicações.

*Resposta modelo*

Para tirar nota cheia, cada distribuição precisa ter os **três** itens pedidos: conceito, fórmulas (probabilidade, média e variância) e uma aplicação econômica.

| Distribuição          | Conceito                                                            | Fórmulas                                          | Aplicação                                            |
|-----------------------|---------------------------------------------------------------------|---------------------------------------------------|------------------------------------------------------|
| **Uniforme discreta** | n valores inteiros igualmente prováveis                             | $P(X=x)=\tfrac1n$; $E=\tfrac{a+b}{2}$; $Var=\tfrac{n^2-1}{12}$                   | Nº de vendas entre 2 e 7, todas igualmente prováveis |
| **Bernoulli**         | Um único ensaio com dois resultados: sucesso (1) ou fracasso (0)    | $P(X=1)=p$; $E=p$; $Var=p(1-p)$                   | Um cliente aceita ou não o cartão                    |
| **Binomial**          | Nº de sucessos em n ensaios de Bernoulli independentes, com mesmo p | $P(X=k)=\binom nk p^k(1-p)^{n-k}$; $E=np$; $Var=np(1-p)$                   | Quantos de 10 clientes atrasam o pagamento           |
| **Poisson**           | Nº de ocorrências num intervalo (tempo, espaço), taxa média λ       | $P(X=k)=\dfrac{e^{-\lambda}\lambda^k}{k!}$; $E=Var=\lambda$                              | Chegadas de clientes por hora, falhas por mês        |
| **Uniforme contínua** | Qualquer valor em \[a, b\] com a mesma densidade                    | $f(x)=\tfrac{1}{b-a}$; $E=\tfrac{a+b}{2}$; $Var=\tfrac{(b-a)^2}{12}$                   | Tempo de espera entre 0 e 30 min                     |
| **Normal**            | Contínua, simétrica em forma de sino, definida por μ e σ            | $Z=\dfrac{X-\mu}{\sigma}$; $E=\mu$; $Var=\sigma^2$; regra 68–95–99,7 | Salários, demanda, retornos, notas                   |

Dica de prova: se faltar tempo, escreva ao menos Bernoulli, Binomial, Poisson e Normal completas. Uma linha de aplicação por distribuição já mostra que você sabe quando usar cada uma.

Questão 3 · 1,0 pt · Uniforme discreta

#### Entre 2 e 7 vendas por dia, todos os inteiros igualmente prováveis. Lucro de R\$ 120 por venda.

Uma empresa realiza diariamente entre 2 e 7 vendas, sendo todos os valores inteiros desse intervalo igualmente prováveis. Considere a variável aleatória X como o número de vendas realizadas em determinado dia.

1.  Qual a distribuição de probabilidade de X? Justifique sua resposta.
2.  Determine o número esperado de vendas diárias.
3.  Calcule a variância e o desvio-padrão de X.
4.  Sabendo que o lucro obtido em cada venda é de R\$ 120,00, determine o lucro diário esperado da empresa. **Interprete o resultado.**

*Solução passo a passo*

##### (a) Qual a distribuição? Justifique.

1.  **Dados:** Valores possíveis: 2, 3, 4, 5, 6, 7, ou seja, n = 6 valores, “igualmente prováveis”.
2.  **Resposta:** X ~ Uniforme discreta em {2, …, 7}  
    Justificativa: X é discreta (conta vendas), assume um número finito de valores e todos têm a mesma probabilidade, $P(X=x)=\tfrac16$.

##### (b) Número esperado de vendas

1.  **Fórmula:**
    $$E(X)=\frac{a+b}{2}$$
    Na uniforme, a média é o ponto do meio entre o menor (a) e o maior (b) valor.
2.  **Substituindo:** $E(X)=\dfrac{2+7}{2}$
3.  **Contas:** $\dfrac{9}{2}=4{,}5$
4.  **Conferindo pela definição:** $E(X)=\sum x\,P(x)=\tfrac16(2+3+4+5+6+7)=\tfrac{27}{6}=4{,}5$ ✓
5.  **Resposta:** E(X) = 4,5 vendas por dia (média de longo prazo; nenhum dia tem 4,5 vendas).

##### (c) Variância e desvio-padrão

1.  **Fórmula:**
    $$Var(X)=\frac{n^2-1}{12}$$
    n = quantidade de valores possíveis (aqui, 6). Só vale para inteiros consecutivos.
2.  **Substituindo:** $Var(X)=\dfrac{6^2-1}{12}=\dfrac{36-1}{12}$
3.  **Contas:** $\dfrac{35}{12}\approx2{,}917$
4.  **Conferindo pela definição:** $E(X^2)=\tfrac16(4+9+16+25+36+49)=\tfrac{139}{6}\approx23{,}167$  
    $Var(X)=E(X^2)-[E(X)]^2=23{,}167-4{,}5^2=23{,}167-20{,}25=2{,}917$ ✓
5.  **Fórmula:**
    $$\sigma=\sqrt{Var(X)}$$
6.  **Contas:** $\sigma=\sqrt{2{,}917}\approx1{,}708$
7.  **Resposta:** Var(X) ≈ 2,917 σ ≈ 1,71 vendas

##### (d) Lucro diário esperado. Interprete.

1.  **Dados:** Lucro diário L = 120 · X (cada venda dá R\$ 120).
2.  **Fórmula:**
    $$E(aX+b)=a\,E(X)+b$$
    Aqui a = 120 e b = 0.
3.  **Substituindo:** $E(L)=120\times E(X)=120\times4{,}5$
4.  **Contas:** $120\times4{,}5=540$
5.  **Resposta:** E(L) = R\$ 540 por dia  
    Interpretação: no longo prazo, a empresa lucra **em média** R\$ 540 por dia. Em um dia específico o lucro será 240, 360, …, 840; o 540 é a média ao longo de muitos dias.

**Erro da prova corrigida:** os números estavam certos (4,5; 2,917; 1,7; 540), mas sem nenhuma conta. A professora escreveu “o cálculo deve estar na prova”. Além disso, “em um dia ela tem lucro de 540” está impreciso: o certo é **em média**.

Questão 4 · 1,0 pt · Binomial

#### 20% dos clientes atrasam o pagamento; 10 clientes escolhidos de forma independente. X = nº que atrasa.

Uma instituição financeira verificou que 20% dos clientes atrasam o pagamento mensal de seus empréstimos. Em determinado mês, são selecionados aleatoriamente 10 clientes, considerando que o comportamento de pagamento de cada cliente é independente. Seja X a variável aleatória que representa o número de clientes que atrasam o pagamento.

1.  Qual a distribuição de X? Quais são os parâmetros? Justifique sua resposta.
2.  Calcule a probabilidade de exatamente 2 clientes atrasarem o pagamento.
3.  Calcule a probabilidade de pelo menos 1 cliente atrasar o pagamento.
4.  Determine o número esperado de clientes inadimplentes e a variância de X. **Interprete o resultado.**

*Solução passo a passo*

##### (a) Distribuição e parâmetros

1.  **Dados:** n = 10 clientes; cada um atrasa (sucesso) com p = 0,20; independentes.
2.  **Resposta:** X ~ Binomial(n = 10, p = 0,2)  
    Justificativa: são 10 ensaios de Bernoulli **independentes**, cada um com dois resultados (atrasa / não atrasa) e a **mesma** probabilidade p = 0,2. X conta quantos sucessos ocorrem.

##### (b) P(exatamente 2 atrasarem)

1.  **Fórmula:**
    $$P(X=k)=\binom nk\,p^k\,(1-p)^{n-k}$$
2.  **Substituindo:** $P(X=2)=\binom{10}{2}\,(0{,}2)^2\,(0{,}8)^8$
3.  **Contas:** $\binom{10}{2}=\dfrac{10\times9}{2\times1}=45$  
    $(0{,}2)^2=0{,}04$  
    $(0{,}8)^8=0{,}16777$  
    $45\times0{,}04=1{,}8$  
    $1{,}8\times0{,}16777=0{,}3020$
4.  **Resposta:** P(X = 2) ≈ 0,3020 (30,2%)

##### (c) P(pelo menos 1 atrasar)

1.  **Fórmula:**
    $$P(X\ge1)=1-P(X=0)$$
    “Pelo menos 1” tem 10 casos (1, 2, …, 10); o complemento tem só 1 caso (0). Muito mais rápido.
2.  **Substituindo:** $P(X=0)=\binom{10}{0}(0{,}2)^0(0{,}8)^{10}=1\times1\times(0{,}8)^{10}$
3.  **Contas:** $(0{,}8)^{10}=0{,}1074$  
    $1-0{,}1074=0{,}8926$
4.  **Resposta:** P(X ≥ 1) ≈ 0,8926 (89,26%)

##### (d) Número esperado e variância. Interprete.

1.  **Fórmula:**
    $$E(X)=np\qquad Var(X)=np(1-p)$$
2.  **Contas:** $E(X)=10\times0{,}2=2$  
    $Var(X)=10\times0{,}2\times0{,}8=1{,}6$  
    $\sigma=\sqrt{1{,}6}\approx1{,}26$
3.  **Resposta:** E(X) = 2 clientes Var(X) = 1,6  
    Interpretação: a cada grupo de 10 clientes, espera-se que **em média 2** atrasem. O desvio-padrão de ≈ 1,26 cliente indica que, tipicamente, o número de atrasos fica perto de 2, variando cerca de 1 para mais ou para menos.

**Erro da prova corrigida:** valeu só 0,2. Os números de (b), (c) e (d) estavam certos, mas a justificativa do item (a) e as contas não estavam na folha. Escreva a fórmula da Binomial com os números substituídos.

Questão 5 · 1,0 pt · Bernoulli

#### Probabilidade de o cliente aceitar o cartão = 40%. X = 1 se aceita, 0 se não. Receita de R\$ 80 quando aceita.

Uma instituição financeira oferece um cartão de crédito a um cliente previamente selecionado. Com base em dados históricos, a probabilidade de o cliente aceitar a oferta é de 40%. Defina a variável aleatória X da seguinte forma: X = 1 se o cliente aceitar o cartão; X = 0 se o cliente não aceitar o cartão.

1.  Qual a distribuição de X? Quais são os parâmetros? Justifique sua resposta.
2.  Calcule a esperança matemática de X.
3.  Determine a variância e o desvio-padrão de X.
4.  Sabendo que a instituição obtém uma receita de R\$ 80,00 quando o cliente aceita o cartão, determine a receita esperada com essa oferta. **Interprete o resultado.**

*Solução passo a passo*

##### (a) Distribuição e parâmetro

1.  **Resposta:** X ~ Bernoulli(p = 0,4)  
    Justificativa: um único cliente, um único ensaio, dois resultados (1 = aceita, 0 = não aceita) e P(X = 1) = 0,4.

##### (b) Esperança

1.  **Fórmula:**
    $$E(X)=\sum x\,P(x)=0\cdot(1-p)+1\cdot p=p$$
2.  **Contas:** $E(X)=0\times0{,}6+1\times0{,}4=0{,}4$
3.  **Resposta:** E(X) = 0,4 (40% dos clientes aceitam, em média).

##### (c) Variância e desvio-padrão

1.  **Fórmula:**
    $$Var(X)=p(1-p)$$
2.  **Contas:** $Var(X)=0{,}4\times0{,}6=0{,}24$  
    $\sigma=\sqrt{0{,}24}\approx0{,}49$
3.  **Resposta:** Var(X) = 0,24 σ ≈ 0,49

**Cuidado:** a variância é 0,24, **não** “24%”. Variância não é probabilidade e não se escreve em porcentagem.

##### (d) Receita esperada. Interprete.

1.  **Dados:** Receita R = 80 · X (80 se aceita, 0 se não).
2.  **Fórmula:**
    $$E(aX)=a\,E(X)$$
3.  **Contas:** $E(R)=80\times0{,}4=32$
4.  **Resposta:** E(R) = R\$ 32 por cliente abordado  
    Interpretação: cada cliente gera R\$ 80 ou R\$ 0, nunca R\$ 32. Mas, oferecendo o cartão a muitos clientes, a receita média por cliente abordado é R\$ 32 (ex.: 100 clientes → cerca de R\$ 3.200).

**Erro da prova corrigida:** nota 0 com o comentário “cadê os cálculos?”. A interpretação de (d) estava incompleta. Mostre a conta 80 × 0,4 = 32 e diga o que o número significa.

Questão 6 · 1,0 pt · Normal

#### Demanda mensal ~ Normal com μ = 2.000 e σ = 300 unidades

A demanda mensal por determinado produto é normalmente distribuída, com média de 2.000 unidades e desvio-padrão de 300 unidades. Considere X a demanda mensal.

1.  Calcule a probabilidade de a demanda ser superior a 2.500 unidades.
2.  Calcule a probabilidade de a demanda estar entre 1.700 e 2.300 unidades.
3.  Determine a esperança e a variância da demanda.
4.  Interprete os resultados e explique como a distribuição normal pode auxiliar a empresa na definição de sua política de estoques.

*Solução passo a passo*

##### (a) P(demanda \> 2.500)

1.  **Fórmula:**
    $$Z=\frac{X-\mu}{\sigma}$$
    Transforma X na normal padrão para poder usar a tabela.
2.  **Substituindo:** $Z=\dfrac{2500-2000}{300}=\dfrac{500}{300}$
3.  **Contas:** $Z\approx1{,}67$
4.  **Tabela:** A tabela (área de 0 até z) dá $P(0<Z<1{,}67)=0{,}4525$.
5.  **Fórmula:**
    $$P(Z>z)=0{,}5-P(0<Z<z)$$
    Metade da curva (0,5) fica à direita do zero; tire a parte entre 0 e z.
6.  **Contas:** $0{,}5-0{,}4525=0{,}0475$
7.  **Resposta:** P(X \> 2.500) ≈ 0,0475 (4,75%)

**Erro da prova corrigida:** respondeu 45,25%, que é só o valor da tabela. Faltou fazer 0,5 − 0,4525. Pergunte sempre: “a área que eu quero é a da tabela, ou o que sobra?” Uma demanda 500 acima da média não pode ter quase 50% de chance.

##### (b) P(1.700 \< demanda \< 2.300)

1.  **Substituindo:** $Z_1=\dfrac{1700-2000}{300}=\dfrac{-300}{300}=-1$  
    $Z_2=\dfrac{2300-2000}{300}=\dfrac{300}{300}=1$
2.  **Fórmula:**
    $$P(-z<Z<z)=2\times P(0<Z<z)$$
    Intervalo simétrico: as duas metades são iguais.
3.  **Contas:** Tabela: $P(0<Z<1)=0{,}3413$  
    $2\times0{,}3413=0{,}6826$
4.  **Resposta:** ≈ 0,6826 (68,26%): é o intervalo μ ± 1σ da regra 68–95–99,7.

**Erro da prova corrigida:** respondeu 31,73%, que é o **complemento** (a chance de ficar fora do intervalo). “Entre” é a área do meio.

##### (c) Esperança e variância

1.  **Fórmula:**
    $$E(X)=\mu\qquad Var(X)=\sigma^2$$
2.  **Contas:** $E(X)=2000$  
    $Var(X)=300^2=90.000$
3.  **Resposta:** E(X) = 2.000 unidades Var(X) = 90.000 unidades²

**Erro da prova corrigida:** escreveu Var(X) = 2.000. Na Normal, a variância é σ², não μ. (E = Var só acontece na **Poisson**.)

##### (d) Interprete e explique o uso para estoques

1.  **Resposta modelo:** A demanda média é de 2.000 unidades por mês e varia, tipicamente, 300 unidades para mais ou para menos. Cerca de 68% dos meses ficam entre 1.700 e 2.300, e só 4,75% dos meses passam de 2.500.  
      
    Para a política de estoques, a empresa escolhe o risco de faltar produto que aceita e calcula o estoque necessário. Exemplo: para atender 95% dos meses, usa z = 1,645:  
    $\text{estoque}=\mu+z\,\sigma=2000+1{,}645\times300=2000+493{,}5\approx2.494$ unidades.  
    Com estoque de 2.500 unidades, a chance de faltar produto é de ≈ 4,75% (item a). Assim a Normal ajuda a equilibrar o custo de estoque parado com o custo de perder vendas.

Questão 7 · 2,0 pts · Normal a partir do gráfico

#### Salários mensais ~ Normal, a partir de um gráfico

Os salários mensais dos trabalhadores de determinado setor da economia seguem uma distribuição normal. Observe o gráfico apresentado e utilize as informações indicadas no eixo horizontal para responder às questões.

![Curva normal dos salários com marcas em 3.000, 4.000, 5.000, 6.000 e 7.000](img/guia-p2-figura-1.svg)

1.  A partir do gráfico, identifique a média e o desvio-padrão dos salários.

Os demais itens desta questão não apareciam na foto da prova.

*Solução passo a passo*

##### (a) Média e desvio-padrão a partir do gráfico

1.  **Média:** A Normal é simétrica, então a média fica no **pico** da curva, marcado em 5.000.
2.  **Fórmula:**
    $$\sigma=(\mu+\sigma)-\mu$$
    O desvio-padrão é a distância entre a média e a marca μ + σ.
3.  **Contas:** $\sigma=6000-5000=1000$  
    Conferindo com 2σ: $7000-5000=2000=2\times1000$ ✓
4.  **Resposta:** μ = R\$ 5.000 σ = R\$ 1.000

##### O que costuma vir nos itens seguintes

A foto mostra só o item (a). Com μ e σ do gráfico, as perguntas típicas saem direto da regra empírica:

- Entre R\$ 4.000 e R\$ 6.000 (μ ± 1σ): ≈ **68%** dos trabalhadores.
- Entre R\$ 3.000 e R\$ 7.000 (μ ± 2σ): ≈ **95%**.
- Acima de R\$ 7.000: ≈ (100% − 95%)/2 = **2,5%**.
- Acima de R\$ 6.500: $Z=\dfrac{6500-5000}{1000}=1{,}5$; $P=0{,}5-0{,}4332=0{,}0668$ (6,68%).

## Exercícios extras (simulado)

Criados no estilo do professor. Use papel e calculadora; só abra o gabarito depois.

Extra 1 · Discreta, FDA, E e Var

#### Vendas diárias de uma loja de eletrônicos

|              |      |      |      |      |      |
|--------------|------|------|------|------|------|
| x (unidades) | 0    | 1    | 2    | 3    | 4    |
| P(X = x)     | 0,05 | 0,15 | 0,40 | 0,25 | 0,15 |

Calcule (a) F(2), (b) P(X \> 2), (c) E(X), (d) E(X²), Var(X) e DP(X).

*Gabarito*

\(a\) F(2) = 0,05 + 0,15 + 0,40 = 0,60

\(b\) P(X \> 2) = 1 − F(2) = 0,40

\(c\) E(X) = 0 + 0,15 + 0,80 + 0,75 + 0,60 = 2,3

\(d\) E(X²) = 0 + 0,15 + 1,60 + 2,25 + 2,40 = 6,4; Var = 6,4 − 2,3² = 6,4 − 5,29 = 1,11; DP ≈ 1,054

Extra 2 · Achar a constante

#### p(x) = k·x para x = 1, 2, 3, 4

\(a\) Encontre k para que p(x) seja uma função de probabilidade. (b) Calcule E(X) e Var(X).

*Gabarito*

\(a\) Soma = 1: k(1+2+3+4) = 10k = 1 → k = 0,1

\(b\) E(X) = Σx·0,1x = 0,1(1+4+9+16) = 3; E(X²) = 0,1(1+8+27+64) = 10; Var = 10 − 9 = 1

Extra 3 · Propriedades lineares

#### E(X) = 4 e Var(X) = 9. Seja Y = 3 − 2X.

Calcule E(Y), Var(Y) e DP(Y).

*Gabarito*

E(Y) = 3 − 2·4 = −5

Var(Y) = (−2)²·9 = 36 (o sinal some ao elevar ao quadrado; o 3 não entra)

DP(Y) = \|−2\|·3 = 6

Extra 4 · Contínua com integral

#### f(x) = 3x² para 0 ≤ x ≤ 1

\(a\) Mostre que é uma densidade. (b) E(X). (c) Var(X). (d) P(X ≤ 0,5).

*Gabarito*

\(a\) $\int_0^1 3x^2dx=x^3\big|_0^1=1$ ✓ (e f ≥ 0)

\(b\) $E(X)=\int_0^1 x\cdot3x^2dx=\frac{3x^4}{4}\big|_0^1=$ 0,75

\(c\) $E(X^2)=\int_0^1 3x^4dx=\frac35$; Var = 0,6 − 0,5625 = 0,0375

\(d\) $F(0{,}5)=0{,}5^3=$ 0,125

Extra 5 · Bernoulli

#### Uma nota fiscal tem 25% de chance de conter erro. Uma nota é auditada.

Defina X, identifique a distribuição e calcule E(X) e Var(X).

*Gabarito*

X = 1 se tem erro, 0 se não. **Bernoulli(0,25)**.

E(X) = 0,25; Var(X) = 0,25·0,75 = 0,1875

Extra 6 · Binomial

#### 4 clientes recebem oferta; cada um aceita com p = 0,2, de forma independente.

\(a\) P(nenhum aceitar). (b) P(pelo menos um aceitar). (c) P(exatamente 2). (d) E(X) e Var(X).

*Gabarito*

\(a\) 0,8⁴ = 0,4096

\(b\) 1 − 0,4096 = 0,5904 (complemento!)

\(c\) $\binom42$(0,2)²(0,8)² = 6·0,04·0,64 = 0,1536

\(d\) E = 4·0,2 = 0,8; Var = 4·0,2·0,8 = 0,64

Extra 7 · Poisson

#### Uma agência recebe em média 2 reclamações por dia (e⁻² ≈ 0,1353).

\(a\) P(nenhuma reclamação). (b) P(no máximo 2). (c) P(3 ou mais).

*Gabarito*

\(a\) P(0) = e⁻² = 0,1353

\(b\) P(0) + P(1) + P(2) = e⁻²(1 + 2 + 4/2) = 5·0,1353 = 0,6767

\(c\) 1 − 0,6767 = 0,3233

Extra 8 · Poisson com mudança de intervalo (desafio)

#### Um caixa eletrônico recebe em média 3 clientes por hora. Qual a probabilidade de nenhum cliente em 2 horas? (e⁻⁶ ≈ 0,00248)

*Gabarito*

O λ acompanha o intervalo: em 2 horas, λ = 3·2 = 6.

P(X = 0) = e⁻⁶ ≈ 0,00248 (0,25%)

Extra 9 · Uniforme contínua e FDA

#### O horário de chegada de um ônibus (em minutos após as 8h) é X ~ U(0, 60).

\(a\) Escreva F(x). (b) P(X \> 45). (c) E(X), Var(X) e σ.

*Gabarito*

\(a\) F(x) = x/60 para 0 ≤ x ≤ 60 (0 antes, 1 depois)

\(b\) 1 − F(45) = 1 − 0,75 = 0,25

\(c\) E = 30 min; Var = 60²/12 = 300; σ ≈ 17,32 min

Extra 10 · Normal: três tipos de pergunta

#### O preço de um produto é X ~ N(50, 5²). Use P(Z ≤ 1) = 0,8413 e P(Z ≤ 2) = 0,9772.

\(a\) P(X ≤ 55). (b) P(X \> 60). (c) P(40 ≤ X ≤ 60). (d) P(X \< 45).

*Gabarito*

\(a\) Z = 1 → 0,8413

\(b\) Z = 2 → 1 − 0,9772 = 0,0228

\(c\) Z de −2 a 2 → 0,9772 − (1 − 0,9772) = 0,9544 (≈ 95% da regra empírica)

\(d\) Z = −1 → 1 − 0,8413 = 0,1587 (simetria)

Extra 11 · Comparar com Z

#### Ana tirou 7,5 numa prova com notas N(6; 1²). Bruno tirou 80 noutra prova com notas N(70; 8²). Quem foi melhor relativamente?

*Gabarito*

Z_Ana = (7,5 − 6)/1 = 1,5; Z_Bruno = (80 − 70)/8 = 1,25.

Ana: está mais desvios-padrão acima da média da sua turma.

Extra 12 · Identifique a distribuição

#### Diga qual distribuição modela cada caso e o(s) parâmetro(s).

1.  Número de acidentes por mês numa rodovia, média 4.
2.  Se um único cliente paga o boleto em dia (p = 0,9).
3.  Número de clientes, entre 15 atendidos, que compram (p = 0,3).
4.  Peso de pacotes, média 1 kg e DP 0,05 kg, formato de sino.
5.  Tempo de espera, igualmente provável entre 5 e 25 minutos.

*Gabarito*

a\) **Poisson(λ = 4)** · b) **Bernoulli(p = 0,9)** · c) **Binomial(n = 15, p = 0,3)** · d) **Normal N(1; 0,05²)** · e) **Uniforme contínua U(5, 25)**

## Armadilhas que tiram ponto

**Var(aX + b) ≠ a·Var(X) + b.** É a²·Var(X); o b some. Com a negativo, o sinal também some.

**Var = E(X²) − \[E(X)\]².** Não confunda E(X²) (média dos quadrados) com \[E(X)\]² (quadrado da média).

**“Pelo menos” e “mais que”:** use o complemento. P(X ≥ 2) = 1 − P(0) − P(1).

**Discreta: ≤ e \< são diferentes.** P(X ≤ 1) inclui o 1; P(X \< 1) = P(X = 0). Na contínua tanto faz.

**Normal: a tabela dá a área à esquerda.** Para “maior que”, faça 1 − tabela. Para Z negativo, use simetria.

**N(μ, σ²) traz a variância.** Em N(12000, 1500²), σ = 1500, não 1500². Divida por σ na padronização.

**Poisson: λ é para o intervalo pedido.** Se a média é por hora e a pergunta é em 2 horas, dobre λ.

**Interprete!** O professor pede “interprete no contexto econômico”: E(X) é média de longo prazo, DP é risco, Z é “quantos desvios-padrão da média”.

## Valores úteis

|        |        |        |        |        |         |         |
|--------|--------|--------|--------|--------|---------|---------|
| λ      | 1      | 2      | 3      | 4      | 5       | 6       |
| e^(−λ) | 0,3679 | 0,1353 | 0,0498 | 0,0183 | 0,00674 | 0,00248 |

|          |        |        |        |        |        |        |        |        |        |
|----------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| z        | 0,5    | 1,0    | 1,28   | 1,5    | 1,645  | 1,96   | 2,0    | 2,5    | 3,0    |
| P(Z ≤ z) | 0,6915 | 0,8413 | 0,8997 | 0,9332 | 0,9500 | 0,9750 | 0,9772 | 0,9938 | 0,9987 |

Para z negativo: P(Z ≤ −z) = 1 − P(Z ≤ z). Exemplo: P(Z ≤ −1) = 0,1587.

Feito a partir dos slides das aulas (FP/FDA; Esperança, Variância e Momentos; Distribuições Discretas; Distribuições Contínuas) e da Terceira Lista de Exercícios. Boa prova!
