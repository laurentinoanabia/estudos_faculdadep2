# Macro P2 — Guia de Estudos: Crescimento, Desemprego e Sistema Financeiro

Nov 7, 2026 · @Ana Beatriz  Laurentino

## Como usar este guia

O guia cobre as três aulas da P2 de Princípios de Macroeconomia (PSAE00267, Profa. Gabriela Bezerra)**to**, : **Aula 06 — Produção e Crescimento ****Aula 07 — Desemprego** e **Aula 08 — Poupança, Investimento e Sistema Financeiro**. A base é o Mankiw, *Introdução à Economia*, 10. ed. (Bookman/Cengage, 2025), a referência dos slides.

Roteiro sugerido:

1. Leia a Parte 1 aula por aula, refazendo cada gráfico à mão.
2. Use a Parte 2 (resumo executivo) na véspera da prova.
3. Passe os flashcards (Parte 3) até acertar todos sem olhar o verso.
4. Resolva a Parte 4 sem consultar e só depois confira o gabarito.

Convenção: o que está marcado como **(além dos slides)** vem do Mankiw ou da literatura e aprofunda o conteúdo, mas não aparece literalmente nos slides. Todos os exercícios dos slides (Exercícios 1 e 2 da Aula 07 e os 8 Testes Rápidos da Aula 08) estão incluídos e resolvidos na Parte 4.

**Atualização com a P2 de 2026.1:** a prova do período passado cobrou temas fora das Aulas 06–08 (valor presente, multiplicador monetário, Teoria Quantitativa da Moeda e efeito Fisher). Eles estão na **Parte 1.E**, com 9 flashcards extras na Parte 3, e a prova inteira está resolvida na **Parte 5**.

## Parte 1.A — Aula 06: Produção e Crescimento

A ideia central da aula: **no longo prazo, o padrão de vida de um país é determinado pela sua produtividade**, e a produtividade depende de capital físico, capital humano, recursos naturais e tecnologia por trabalhador. Nenhuma posição no ranking mundial é permanente: países ricos podem ficar para trás e países pobres podem convergir.

### 1. Produtividade: o conceito-chave

**Produtividade** = quantidade de bens e serviços produzidos **por unidade de insumo de mão de obra** (por trabalhador ou por hora trabalhada). Por que ela, e não o PIB total, explica o padrão de vida? Porque a renda de uma economia é igual à sua produção (Y = renda = despesa). Um país só pode consumir muitos bens se produzir muitos bens **por pessoa**.

Pegadinha: um país pode ter PIB total enorme e baixo padrão de vida (população muito grande). O indicador relevante é Y/L (ou PIB per capita), não Y.

### 2. Os quatro determinantes da produtividade

| Determinante | Definição (slides) | Exemplos | Observações de prova |
| --- | --- | --- | --- |
| Capital físico (K) | Estoque de equipamentos e estruturas usados para produzir bens e serviços | Máquinas, prédios, ferramentas, computadores | É um fator de produção **produzido** (foi produto antes de ser insumo) |
| Capital humano (H) | Conhecimento e habilidades adquiridos por educação, treinamento e experiência | Diploma, curso técnico, experiência na função | Também é **produzido** (escolas, professores, tempo do aluno) e tem custo de oportunidade |
| Recursos naturais (N) | Insumos fornecidos pela natureza | Terra, rios, depósitos minerais | Renováveis (florestas) ou não renováveis (petróleo). **Não são necessários** para ser rico: o Japão tem poucos e é rico porque importa insumos e exporta manufaturados |
| Conhecimento tecnológico (A) | O que a sociedade sabe sobre as melhores maneiras de produzir | Uma técnica agrícola nova, um software | **Não confundir com capital humano**: tecnologia = qualidade dos livros-texto da sociedade; capital humano = tempo que a população dedicou a lê-los (além dos slides, analogia do Mankiw) |

### 3. A função de produção

A função de produção descreve a relação entre os insumos usados e o produto obtido:

```latex
Y = A \, F(L, K, H, N)
```

Variáveis: Y = produção; L = trabalho; K = capital físico; H = capital humano; N = recursos naturais; F = função que mostra como os insumos se combinam; A = nível de tecnologia disponível.

**Papel de A.** A multiplica toda a função. Quando a tecnologia melhora, A sobe e a economia produz **mais com qualquer combinação de insumos**: a curva inteira se desloca para cima. Isso é diferente de acumular K, que é um movimento **ao longo** da curva.

**Retornos constantes de escala (RCE).** Duplicar todos os insumos duplica o produto. Formalmente, para qualquer número x > 0:

```latex
xY = A \, F(xL, xK, xH, xN)
```

**Derivando a produção por trabalhador (passo a passo).** Faça x = 1/L na expressão acima:

```latex
\frac{Y}{L} = A \, F\left(1, \frac{K}{L}, \frac{H}{L}, \frac{N}{L}\right)
```

Leitura: Y/L (produtividade) depende de K/L (capital físico por trabalhador), H/L (capital humano por trabalhador), N/L (recursos naturais por trabalhador) e de A. O “1” é apenas L/L, uma constante. Consequência: o que importa para o padrão de vida são os insumos **por trabalhador**, não seus totais.

**Exemplo numérico (além dos slides).** Com uma Cobb-Douglas Y = A K^0,5 L^0,5, duplicar K e L multiplica Y por 2^0,5 × 2^0,5 = 2 (RCE). Dividindo por L: y = A k^0,5, em que k = K/L.

### 4. Rendimentos decrescentes do capital

Mantidos H, N e A constantes, cada unidade adicional de capital por trabalhador gera um ganho **menor** de produção. Graficamente, y = f(k) é crescente e côncava (cada vez mais plana): para aumentos iguais ∆k, ∆y1 > ∆y2.

![esquema ilustrativo · y = √k (curva cheia) e y = 1,3√k (tracejada)](img/aula06-funcao-de-producao.png)

Os dois degraus usam o mesmo Δk = 16: o primeiro (k de 4 para 20) rende Δy ≈ 2,5; o segundo (k de 64 para 80), só ≈ 0,9. Acumular capital é movimento **ao longo** da curva; uma melhora tecnológica (A↑) **desloca a curva inteira** para cima.

**Distinção que cai em prova:** retornos constantes **de escala** (todos os insumos variam juntos) e rendimentos decrescentes **do capital** (só K varia, os demais fixos) **não se contradizem**. São perguntas diferentes sobre a mesma função.

### 5. Poupança, investimento e o trade-off intertemporal

Para investir mais em capital, a sociedade precisa **consumir menos e poupar mais** hoje. O crescimento via acumulação de capital exige sacrificar consumo presente em troca de maior consumo futuro.

Mecanismo de ponta a ponta:

1. A taxa de poupança sobe (s ↑).
2. Mais recursos vão para produzir bens de capital, menos para bens de consumo.
3. O estoque de capital por trabalhador cresce (k ↑).
4. A produtividade sobe (y ↑), mas a cada rodada o ganho é menor (rendimentos decrescentes).
5. O crescimento acelera **temporariamente** e depois volta ao ritmo anterior, agora num **nível** mais alto.

Conclusão dos slides: **no longo prazo, uma taxa de poupança maior leva a um maior NÍVEL de produtividade e renda, mas não a uma maior TAXA DE CRESCIMENTO dessas variáveis.** O efeito sobre a taxa de crescimento é transitório (no Mankiw, essa transição pode durar décadas).

**Por que, no longo prazo, o crescimento contínuo vem da tecnologia? (além dos slides)** Se só K cresce, os rendimentos decrescentes acabam com o crescimento. Apenas aumentos sucessivos de A deslocam a curva para cima sem limite. Essa é a lógica do modelo de Solow.

### 6. Efeito de alcance (catch-up)

Países que partem de um patamar pobre tendem a crescer mais rapidamente que países que partem de um patamar rico. A razão é o próprio rendimento decrescente: onde k é baixo (parte íngreme da curva), uma unidade extra de capital gera muito produto; onde k é alto (parte plana), gera pouco. Com a mesma taxa de investimento, o país pobre cresce mais rápido.

Exemplo clássico do Mankiw: de 1960 a 1990, EUA e Coreia do Sul investiram frações parecidas do PIB, mas a Coreia cresceu mais de 6% ao ano e os EUA cerca de 2%.

**Nuance:** o efeito de alcance é **condicional**. Ele só aparece entre países com instituições, poupança, educação e tecnologia comparáveis. Muitos países pobres não convergem porque falham nos outros determinantes (direitos de propriedade, estabilidade, saúde). Na literatura, isso se chama convergência condicional (além dos slides).

**Regra dos 70 (além dos slides, útil em cálculos):** uma variável que cresce x% ao ano dobra em aproximadamente 70/x anos. A 1% ao ano, a renda dobra em 70 anos; a 7%, em 10 anos.

### 7. Políticas públicas para elevar a produtividade

**a) Investimento estrangeiro.** Duas formas:

- **Direto (IED):** capital possuído e **operado** por entidade estrangeira (ex.: uma montadora estrangeira constrói fábrica no Brasil).
- **De portfólio:** financiado com dinheiro estrangeiro, mas **operado por residentes** (ex.: estrangeiro compra ações de empresa brasileira, que usa os recursos para investir).

Ambos aumentam o estoque de capital, difundem tecnologias e elevam produtividade e salários. São especialmente úteis para países pobres que não geram poupança doméstica suficiente. **Nuance (Mankiw):** parte do retorno vai para os donos estrangeiros, por isso o investimento estrangeiro eleva mais o PIB do que o PNB. Organismos como Banco Mundial e FMI ajudam a canalizar esse capital.

**b) Educação (capital humano).** Existe um hiato salarial entre trabalhadores instruídos e não instruídos, o que mostra o retorno da educação. Como o capital físico, ela tem **custo de oportunidade**: quem estuda abre mão do salário que poderia ganhar. Países pobres enfrentam a **fuga de cérebros**: emigração dos mais instruídos para países ricos, o que reduz H/L no país de origem. **(Além dos slides)** A educação pode gerar externalidades positivas (uma pessoa instruída gera ideias que beneficiam outras), o que justifica o investimento público.

**c) Saúde e nutrição.** Coeteris paribus, trabalhadores saudáveis são mais produtivos (a saúde é uma forma de capital humano). Dois círculos:

- **Vicioso:** o país é pobre em parte porque a população não é saudável; a população não é saudável em parte porque é pobre.
- **Virtuoso:** políticas que aceleram o crescimento melhoram a saúde, que por sua vez promove o crescimento.

**d) Direitos de propriedade e estabilidade política.** Direitos de propriedade = capacidade de exercer autoridade sobre os próprios recursos. São **requisito para o sistema de preços funcionar**: ninguém investe se não tem garantia de que colherá o retorno. A instabilidade política (golpes, revoluções) ameaça esses direitos. Judiciário eficiente, funcionários honestos e constituição estável geram padrão de vida mais alto. Mecanismo: insegurança jurídica → menor retorno esperado do investimento → menos investimento (doméstico e estrangeiro) → menor K/L → menor produtividade.

**e) Livre comércio.**

- **Políticas voltadas para dentro:** buscam elevar a produtividade evitando interação com o resto do mundo (substituição de importações, proteção à indústria nascente).
- **Políticas voltadas para fora:** eliminam restrições ao comércio e ao investimento estrangeiro e integram o país à economia mundial.

O comércio tem efeito **semelhante ao de uma nova tecnologia**: o país “transforma” o que produz bem (vantagem comparativa) no que produz mal. Evidência dos slides: países voltados para dentro em geral não cresceram; os voltados para fora cresceram. **Divergência (além dos slides):** defensores do argumento da indústria nascente e a tradição estruturalista latino-americana (CEPAL) defendem proteção temporária para setores estratégicos.

**f) Pesquisa e desenvolvimento.** O progresso tecnológico é a **principal razão** de o padrão de vida ser maior hoje do que há um século. O conhecimento é um **bem público** (não rival e, em grande parte, não exclusivo): uma ideia, uma vez descoberta, pode ser usada livremente por outros. Por isso o mercado tende a produzir menos P&D que o socialmente ótimo, o que justifica patentes, financiamento público e incentivos fiscais. **(Além dos slides)** Nos modelos de crescimento endógeno (Romer), o conhecimento não sofre rendimentos decrescentes, então políticas que estimulam P&D podem elevar a **taxa** de crescimento de forma permanente, e não só o nível.

**g) Crescimento populacional: três efeitos.**

1. **Expande o aproveitamento de recursos naturais** (pressiona N/L). Malthus previu que a população cresceria mais rápido que a produção de alimentos, condenando a humanidade à pobreza. A previsão falhou porque o progresso tecnológico (ex.: Revolução Verde) superou o efeito.
2. **Dilui o estoque de capital:** com L crescendo rápido, o mesmo K é dividido entre mais trabalhadores; K/L e H/L caem (escolas lotadas, menos educação por aluno). Por isso alguns países adotam políticas de controle populacional ou de incentivo à educação feminina, que reduz a natalidade.
3. **Promove o progresso tecnológico:** mais pessoas = mais cientistas e inventores (tese associada a Michael Kremer).

Logo, o efeito líquido do crescimento populacional sobre o padrão de vida é **ambíguo**: os efeitos 1 e 2 são negativos, o 3 é positivo.

### 8. Conclusão da aula

No longo prazo, o padrão de vida é determinado pela produtividade. As políticas que afetam os determinantes da produtividade hoje afetam o padrão de vida da **próxima geração**.

## Parte 1.B — Aula 07: Desemprego

A ideia central da aula: **a taxa de desemprego nunca chega a zero; ela flutua em torno de uma taxa natural**, explicada por dois fenômenos de longo prazo: o tempo de procura de emprego (desemprego friccional) e a falta de vagas em alguns mercados, muitas vezes porque o salário fica acima do equilíbrio (desemprego estrutural).

### 1. Quem é desempregado? A classificação da população

Desempregado (no IBGE, **desocupado**) = pessoa em **idade de trabalhar (14 anos ou mais, no IBGE)** que **não está trabalhando, está disponível e tentou encontrar trabalho** no período de referência. As três condições são cumulativas.

- **Empregado (ocupado):** assalariados, autônomos, quem trabalha em negócio familiar e também os **temporariamente afastados** (férias, doença, outras adversidades).
- **Fora da força de trabalho:** estudantes em tempo integral, aposentados, donas de casa e outros que não se encaixam acima, inclusive os **desalentados**.

&#32;&#32;&#32;

Exemplos dos slides (PNAD Contínua): um universitário que só estuda e uma dona de casa que não trabalha fora estão **fora da força de trabalho**; uma empreendedora com negócio próprio está **ocupada**, mesmo sem “emprego” no sentido Toda pessoa da PIA cai em exatamente uma das quatro caixas de baixo. Quem não procura trabalho, mesmo querendo, fica fora do numerador e do denominador da taxa de desemprego.

de carteira assinada.

Pegadinhas de classificação:

- “Não tem emprego” ≠ “desempregado”. Sem procura ativa, a pessoa está fora da força de trabalho.
- Quem está de férias ou licença médica continua **ocupado**.
- O autônomo informal (vendedor ambulante, motorista de aplicativo) é **ocupado**.

### 2. As fórmulas

**Força de trabalho (FT)** = número total de trabalhadores, empregados (E) mais desempregados (D):

```latex
FT = E + D
```

**Taxa de desemprego (u)** = percentual da **força de trabalho** que está sem emprego:

&#32;

**Taxa de participação na força de trabalho (tp)** = percentual da **população adulta (PA)** que está na força de trabalho:

```latex
tp = \frac{FT}{PA} \times 100, \qquad PA = E + D + \text{Fora da FT}
```

**Erro clássico:** dividir D pela população adulta. O denominador de u é a **FT**, não a PA.

**Como os eventos mexem nas taxas (raciocínio-padrão).** Pergunte sempre: o evento muda D? muda FT? muda PA? Depois aplique as fórmulas.

| Transição | D | FT | PA | u | tp |
| --- | --- | --- | --- | --- | --- |
| Desempregado consegue emprego | − | = | = | ↓ | = |
| &#32;Fora da FT → empregado | = | + | = | ↓ | ↑ |
| Desempregado desiste (desalento) | − | − | = | ↓ | ↓ |
| Empregado sai da FT | = | − | = | ↑ | ↓ |
| Fora da FT → começa a procurar | + | + | = | ↑ | ↑ |
| Novo adulto sem interesse em trabalhar | = | = | + | = | ↓ |
| Morre alguém fora da FT | = | = | − | = | ↑ |
| Morre alguém empregado | = | − | − | ↑ | ↓ |

Por que u sobe quando um empregado sai da FT? Porque D fica igual e o denominador FT diminui. Por que tp cai quando morre um empregado, se FT e PA caem juntos? Porque tp < 1: (FT − 1)/(PA − 1) < FT/PA sempre que FT < PA.

### 3. Conceitos complementares

- **Taxa natural de desemprego:** a taxa normal em torno da qual o desemprego flutua; existe mesmo no longo prazo, com a economia em equilíbrio.
- **Desemprego cíclico:** o **desvio** do desemprego em relação à taxa natural; sobe nas recessões e cai nas expansões. É assunto do curto prazo (flutuações econômicas).

```latex
u_{\text{observada}} = u_{\text{natural}} + u_{\text{cíclica}}, \qquad u_{\text{natural}} = u_{\text{friccional}} + u_{\text{estrutural}}
```

- **Trabalhadores desalentados:** gostariam de trabalhar, mas **desistiram de procurar**. Não entram em D nem em FT, então **a taxa de desemprego os exclui**.

“Natural” não significa desejável nem constante: ela pode mudar com políticas (salário mínimo, seguro-desemprego, sindicatos, qualificação) e com a demografia.

### 4. Limitações da taxa de desemprego

É uma medida útil, porém imperfeita:

1. **Exclui os desalentados.** Numa recessão longa, desempregados desistem de procurar e u **cai**, embora o mercado de trabalho tenha piorado.
2. **Não diferencia meio período de período integral**, nem quem trabalha meio período por não achar vaga integral (no IBGE, **subocupados por insuficiência de horas**).
3. **Respostas equivocadas:** alguém diz que procura emprego só para manter um benefício, ou trabalha na informalidade e se declara desempregado.

Por isso o IBGE também divulga a **taxa composta de subutilização da força de trabalho**, que soma desocupados, subocupados por insuficiência de horas e a força de trabalho potencial, na qual entram os desalentados (além dos slides).

### 5. Duração do desemprego: o paradoxo

**A maioria dos períodos de desemprego é curta, mas a maior parte do desemprego observado num dado momento é de longo prazo.** As duas frases são verdadeiras ao mesmo tempo.

Exemplo numérico (além dos slides): num ano, 52 pessoas ficam desempregadas por 1 semana cada (uma por semana) e 1 pessoa fica desempregada o ano inteiro. Dos 53 episódios, 52 (98%) são curtos. Mas, em qualquer semana, há 2 desempregados (o “da semana” e o de longo prazo), e metade do desemprego observado é de longo prazo. Somando semanas: 52 semanas de desemprego curto contra 52 de longo, ou seja, 50% do total.

Implicação de política: o problema está concentrado nos **relativamente poucos trabalhadores que ficam desempregados por longos períodos**; políticas devem mirá-los.

### 6. Por que sempre há desempregados?

|  | Desemprego friccional | Desemprego estrutural |
| --- | --- | --- |
| Definição | Tempo que os trabalhadores levam para encontrar o emprego que melhor se adapta às suas preferências e habilidades | O número de vagas em alguns mercados é insuficiente para empregar todos que querem trabalhar |
| Duração típica | Explica períodos **curtos** | Explica períodos **longos** |
| Causa | Informação imperfeita e heterogeneidade de vagas e trabalhadores; **mudanças setoriais** (demanda migra de um setor ou região para outro) | Quantidade ofertada de trabalho > quantidade demandada, porque o **salário está acima do equilíbrio** (salário mínimo, sindicatos, salários de eficiência) |
| É inevitável? | Sim, numa economia dinâmica; parte é até eficiente (um bom match) | Não necessariamente; resulta de rigidez salarial |
| Políticas | Agências de emprego, treinamento, seguro-desemprego (que, porém, o aumenta) | Rever pisos salariais, regras de negociação |

**Nuance:** o Mankiw aponta que o desemprego por **descompasso de qualificações** (vagas exigem habilidades que os desempregados não têm) é às vezes chamado de estrutural em outros livros. Nos slides, estrutural = **vagas insuficientes** por salário acima do equilíbrio. Siga a definição dos slides na prova.

### 7. Políticas públicas e procura de emprego (atacam o friccional)

- **Agências públicas de emprego** (no Brasil, o SINE): dão informação sobre vagas e reduzem o tempo de procura.
- **Programas públicos de treinamento:** facilitam a transição entre setores em declínio e em expansão e ajudam grupos desamparados a sair da pobreza.

Debate: os **defensores** dizem que esses programas tornam a economia mais eficiente e reduzem as desigualdades de uma economia em mudança constante. Os **críticos** dizem que o governo não deve se envolver na procura de emprego, pois o mercado (agências privadas, anúncios, redes) faz o ajuste melhor.

### 8. Seguro-desemprego

Programa que **protege parcialmente a renda** de quem perde o emprego. Efeitos:

- **Positivos:** reduz a incerteza de renda e dá mais tempo para procurar, o que pode gerar **melhores matches** (emprego mais adequado às habilidades, maior produtividade).
- **Negativo (incentivos):** como o benefício cessa quando a pessoa arruma emprego, o desempregado tem menos incentivo para procurar ou aceitar vagas pouco atraentes. Resultado: **aumenta o desemprego friccional** e a duração do desemprego.

Pegadinha: dizer que o seguro-desemprego aumenta o desemprego **não** significa que ele seja uma má política. Ele cumpre seu objetivo de reduzir a incerteza; há um trade-off entre seguro e incentivo.

### 9. Legislação do salário mínimo (desemprego estrutural)

Se o salário mínimo (Wm) for fixado **acima** do salário de equilíbrio (We):

![esquema ilustrativo · mesmas curvas do exercício M8 (We = 10, Wm = 12)](img/aula07-salario-minimo.png)

Passo a passo do gráfico:

1. Sem intervenção, oferta e demanda se cruzam em (We, Le): não há excedente de mão de obra.
2. Com Wm > We, as empresas contratam menos: a quantidade demandada cai para Ld (movimento **ao longo** da curva de demanda).
3. Mais pessoas querem trabalhar a esse salário: a quantidade ofertada sobe para Ls (movimento **ao longo** da oferta).
4. O **excedente de mão de obra (Ls − Ld) = desemprego**. Ele tem duas fontes: (Le − Ld) trabalhadores que perdem o emprego e (Ls − Le) novos entrantes atraídos pelo salário maior.

Nuances:

- Se Wm ≤ We, o mínimo **não tem efeito** (não é restritivo).
- O mínimo afeta sobretudo os **menos qualificados e mais jovens**, cujo salário de equilíbrio é baixo; para a maioria dos trabalhadores ele não é restritivo.
- **Divergência (além dos slides):** estudos empíricos (Card e Krueger, 1994) encontraram efeitos pequenos ou nulos do aumento do mínimo sobre o emprego. Uma explicação é o **monopsônio** (empregador com poder de mercado): nesse caso um mínimo moderado pode até elevar o emprego. O modelo competitivo dos slides assume mercado de trabalho competitivo.

O slide “Piso salarial” aplica a mesma lógica a qualquer salário fixado acima do equilíbrio, seja por lei, por sindicato ou por acordo.

### 10. Sindicatos e negociação coletiva

- **Sindicato:** associação de trabalhadores que negocia salários e condições de trabalho com os empregadores.
- **Negociação coletiva:** processo pelo qual sindicatos e empresas chegam a um acordo; sem acordo, o sindicato pode organizar uma **greve**.

Mecanismo do desemprego: o sindicato funciona como um **cartel** de vendedores de trabalho. Ao elevar o salário acima do equilíbrio, **aumenta a quantidade ofertada e reduz a quantidade demandada**, gerando desemprego (mesmo gráfico do salário mínimo).

Distribuição:

- **Insiders** (continuam empregados) ficam em melhor situação: recebem os salários altos.
- **Outsiders** (fora) são prejudicados: não conseguem os empregos sindicalizados. Eles ficam desempregados esperando uma vaga sindicalizada ou migram para o setor não sindicalizado, aumentando a oferta ali e **derrubando os salários** desse setor.

**Sindicatos são bons ou ruins?**

| Críticos | Defensores |
| --- | --- |
| São cartéis: elevam o salário acima do equilíbrio, causam desemprego e/ou reduzem os salários no restante da economia | Contrabalançam o **poder de mercado de grandes empresas** (monopsônio), que de outro modo pagariam abaixo do valor do produto marginal |
| Geram ineficiência e desigualdade entre insiders e outsiders | Ajudam as empresas a **responder melhor às preocupações dos trabalhadores** (canal de voz), o que pode reduzir rotatividade e elevar a produtividade |

### 11. Salários de eficiência (além dos slides, completa o capítulo do Mankiw)

A terceira fonte de salário acima do equilíbrio: a **própria empresa** escolhe pagar mais porque isso aumenta a eficiência do trabalhador. Quatro razões: (1) **saúde** (em países pobres, salário maior permite nutrição melhor); (2) **rotatividade** (menos demissões voluntárias, menos custo de treinar substitutos); (3) **qualidade** (atrai candidatos melhores, problema de seleção adversa); (4) **esforço** (perder um emprego bem pago custa caro, então o trabalhador se esforça mais, problema de risco moral). Exemplo histórico: Henry Ford, 1914, salário de US$ 5 por dia.

### 12. Escolas de pensamento

- ** ****Clássica/neoclássica:** com salários flexíveis, o mercado de trabalho se equilibra; o desemprego persistente vem de **rigidez** (mínimo, sindicatos) ou é friccional/voluntário. Política: flexibilizar.
- **Keynesiana:** o desemprego pode ser **involuntário** e cíclico, causado por **demanda agregada insuficiente**; cortar salários pode até piorar a situação, pois reduz a renda e o consumo. Política: estímulo fiscal e monetário.
- **Novo-keynesiana:** combina as duas, usando salários de eficiência e rigidez nominal para explicar por que os salários não caem.

Nesta aula o foco é o **longo prazo** (taxa natural); o cíclico fica para o estudo das flutuações.

## Parte 1.C — Aula 08: Poupança, Investimento e Sistema Financeiro

A ideia central da aula: **o sistema financeiro coordena a poupança de uns com o investimento de outros, e a taxa de juros real é o preço que equilibra a oferta de fundos (poupança nacional) e a demanda por fundos (investimento)**. Qualquer política que mexa na poupança ou no investimento passa por esse mercado e afeta, via acumulação de capital, o crescimento de longo prazo da Aula 06.

### 1. O sistema financeiro

**Sistema financeiro** = grupo de instituições que promove o encontro da poupança de uma pessoa com o investimento de outra. Tem dois ramos:

|  | Mercados financeiros | Intermediários financeiros |
| --- | --- | --- |
| Como o fundo chega ao tomador | **Diretamente** do poupador ao tomador | **Indiretamente**, via uma instituição no meio |
| Exemplos | Mercado de títulos (dívida), mercado de ações (propriedade) | Bancos, fundos mútuos (de investimento) |
| Quem assume o risco | O próprio poupador escolhe o emissor | O intermediário escolhe e diversifica |

### 2. Mercado de títulos (financiamento por dívida)

Um **título** é um certificado de dívida: o comprador **empresta** ao emissor e recebe juros, e o principal é devolvido no vencimento. O comprador é **credor**, não dono.

**Títulos públicos** (Tesouro Nacional, para financiar gastos e administrar a dívida pública):

- **Tesouro Selic:** pós-fixado, rende a taxa Selic.
- **Tesouro Prefixado:** taxa fixa conhecida no momento da compra.
- **Tesouro IPCA+:** paga a inflação (IPCA) mais uma taxa real; tem **proteção contra a inflação**.

**Títulos privados** (bancos e empresas, para captar recursos):

- **CDB:** emitido por bancos.
- **LCI e LCA:** emitidas por bancos, lastreadas em crédito imobiliário e do agronegócio; tradicionalmente isentas de IR para pessoa física (confira a regra vigente, pois a legislação tributária muda).
- **Debêntures:** emitidas por empresas (sociedades anônimas).

Nos dois casos o investidor empresta e recebe juros; a diferença é **quem é o devedor** (governo ou banco/empresa).

**Quatro características que determinam o juro de um título:**

| Característica | Regra | Por quê |
| --- | --- | --- |
| Prazo (maturidade) | Mais longo → juro **maior** | O credor fica mais tempo exposto; se precisar vender antes, pode ter perda. Exige compensação |
| Risco de crédito | Maior probabilidade de inadimplência → juro **maior** | Prêmio de risco. Títulos de emissores duvidosos são os *junk bonds* |
| Tratamento tributário | Isento de imposto → juro **menor** | O investidor aceita taxa bruta menor porque fica com tudo (nos EUA, títulos municipais; no Brasil, LCI/LCA) |
| Proteção contra inflação | Indexado → preserva o poder de compra; o nominal não | O indexado elimina o risco de inflação inesperada |

Pegadinha: “Título do governo federal paga mais que o de uma empresa” é falso em geral: o governo federal tem o menor risco de crédito da economia.

### 3. Mercado de ações (financiamento por capital próprio)

Uma **ação** representa **participação na propriedade** da empresa (*equity finance*). O acionista é **sócio**: participa dos lucros e dos riscos. Exemplos: Petrobras, Vale, Itaú. No Brasil, as ações são negociadas principalmente na **B3** (Brasil, Bolsa, Balcão).

|  | Título (dívida) | Ação (capital próprio) |
| --- | --- | --- |
| Relação com a empresa | Credor | Sócio (proprietário) |
| Remuneração | Juros combinados | Parte dos lucros (dividendos) + valorização |
| Risco | Menor: credores recebem antes em caso de falência | Maior, mas com retorno esperado maior |

**Mercado primário x secundário:** a empresa só recebe recursos na **emissão inicial** (ex.: IPO). Depois, as ações são compradas e vendidas **entre investidores**, sem que a empresa receba nada. O preço reflete a oferta e a demanda, que dependem da percepção de lucratividade futura (além dos slides: índices como o Ibovespa resumem os preços; o índice preço/lucro mede quanto se paga por real de lucro).

### 4. Intermediários financeiros

- **Bancos:** captam depósitos e emprestam, cobrando juros maiores do que pagam. Também facilitam trocas (depósitos funcionam como meio de pagamento).
- **Fundos mútuos:** vendem cotas ao público e usam os recursos para comprar uma **carteira de ações e títulos**. Principal vantagem: **diversificação** fácil e barata, mesmo com pouco dinheiro. Secundária: gestão profissional. **Não garantem retorno** e **não eliminam a flutuação** dos preços dos ativos.

### 5. Identidades contábeis

Uma **identidade** é verdadeira por definição das variáveis, sem depender de comportamento. Ela não diz o que causa o quê.

**Passo 1: o PIB pela ótica da despesa:**

```latex
Y = C + I + G + EL
```

**Passo 2: economia fechada** (sem comércio exterior, EL = 0):

```latex
Y = C + I + G \;\Rightarrow\; Y - C - G = I
```

**Passo 3: definir poupança nacional (S)** como o que sobra da renda depois do consumo e das compras do governo:

```latex
S = Y - C - G \;\Rightarrow\; S = I
```

Em economia fechada, **poupança = investimento** para a economia como um todo. Para um indivíduo não: alguém pode poupar sem investir (empresta) ou investir sem poupar (toma emprestado). O sistema financeiro faz a ponte.

**Passo 4: separar poupança privada e pública.** Seja T = impostos menos transferências. Somando e subtraindo T:

```latex
S = \underbrace{(Y - T - C)}_{\text{poupança privada}} + \underbrace{(T - G)}_{\text{poupança pública}}
```

- **Poupança privada (Y − T − C):** renda que fica com as famílias depois dos impostos e do consumo.
- **Poupança pública (T − G):** receita que fica com o governo depois dos gastos.
- **T > G → superávit orçamentário:** poupança pública positiva.
- **T < G → déficit orçamentário:** poupança pública **negativa** (despoupança).

**Economia aberta (além dos slides):** S = I + EL. Um país pode investir mais do que poupa se tiver déficit externo (EL < 0), financiado por capital estrangeiro. Isso conecta com o investimento estrangeiro da Aula 06.

**O significado das palavras:** em macro, **investimento** = compra de **novo capital** (equipamentos, prédios, estoques, imóveis novos). Comprar ações, títulos ou depositar na poupança é **poupança**, não investimento. Pegadinha clássica: “João investiu R$ 10 mil em ações da Vale” é, em macroeconomia, poupança. Investimento só ocorre quando alguém compra uma máquina, um prédio ou outro bem de capital novo.

### 6. O mercado de fundos disponíveis para empréstimos

Hipótese simplificadora: existe **um único mercado financeiro** e **uma única taxa de juros**, que é ao mesmo tempo o retorno da poupança e o custo do empréstimo. A taxa relevante é a **taxa de juros real** (descontada a inflação).

- **Oferta de fundos (O):** vem de quem tem renda extra para poupar e emprestar. **Fonte: poupança nacional** (privada + pública). Inclinação **positiva**: juro maior torna poupar mais atraente.
- **Demanda por fundos (D):** vem de famílias e empresas que querem tomar emprestado para investir. **Fonte: investimento.** Inclinação **negativa**: juro maior encarece projetos e menos deles são rentáveis.
- **Equilíbrio:** a taxa de juros se ajusta até que poupança = investimento. No exemplo dos slides, r = 5% e Q = 1.200 bilhões. Com juro acima do equilíbrio, há excesso de oferta de fundos e o juro cai; abaixo, há excesso de demanda e o juro sobe.

**Regra de ouro dos gráficos:** uma mudança na taxa de juros é **movimento ao longo** das curvas; só mudanças em outros fatores (impostos, expectativas, orçamento público) **deslocam** as curvas.

![números das figuras dos slides da Aula 08 (Políticas 1 e 2) e do Mankiw (Política 3)](img/aula08-fundos-emprestaveis-3-politicas.png)

Nos três painéis, só uma curva se desloca; a outra apenas registra o movimento ao longo dela. Leia sempre nesta ordem: qual curva mudou → para que lado → o que acontece com r → o que acontece com Q.

### 7. Política 1 — Incentivos à poupança

Exemplo: mudança na legislação tributária que reduz o imposto sobre os rendimentos da poupança (ou cria contas de aposentadoria com benefício fiscal).

Mecanismo: imposto menor sobre juros → retorno líquido da poupança sobe **a cada taxa de juros** → famílias poupam mais → **oferta desloca para a direita (O1 → O2)** → excesso de oferta no juro antigo → **juro de equilíbrio cai (5% → 4%)** → investimento aumenta (movimento ao longo de D) → **Q sobe (1.200 → 1.600 bilhões)** → mais acumulação de capital → crescimento.

Por que a demanda **não** se desloca? Porque a mudança tributária afeta a decisão de **poupar**, não o quanto as empresas querem investir a cada juro.

Debate (Mankiw): críticos dizem que o benefício fiscal favorece os ricos, que poupam mais, e que a poupança pode responder pouco à taxa de juros (efeito renda x efeito substituição).

### 8. Política 2 — Incentivos ao investimento

Exemplo: **crédito tributário para investimento** (desconto de imposto para empresas que compram capital novo).

Mecanismo: cada projeto fica mais lucrativo **a cada taxa de juros** → empresas querem tomar mais emprestado → **demanda desloca para a direita (D1 → D2)** → excesso de demanda no juro antigo → **juro sobe (5% → 6%)** → a poupança aumenta (movimento ao longo de O) → **Q sobe (1.200 → 1.400 bilhões)**.

Por que a oferta não se desloca? A política não muda quanto as famílias poupam a cada juro. A poupança sobe, mas por **movimento ao longo** de O, induzida pelo juro maior.

O mesmo deslocamento de D ocorre quando as empresas ficam **mais otimistas quanto à lucratividade do capital** (os “espíritos animais” de Keynes): juro sobe, Q sobe.

### 9. Política 3 — Déficits e superávits orçamentários

**Déficit (T < G):** a poupança pública fica negativa e reduz a poupança nacional.

Mecanismo: déficit → poupança nacional ↓ → **oferta de fundos desloca para a ESQUERDA** → juro de equilíbrio ↑ → empresas e famílias investem menos (movimento ao longo de D) → Q ↓ → menor acumulação de capital → **menor crescimento de longo prazo**. Na figura correspondente do Mankiw, o juro sobe de 5% para 6% e Q cai de 1.200 para 800 bilhões.

A queda do investimento causada pelo endividamento do governo chama-se **deslocamento (crowding out)**: o governo “expulsa” o investimento privado do mercado de fundos.

**Pegadinha central:** no modelo do Mankiw, o déficit desloca a **OFERTA** para a esquerda (reduz a poupança nacional), e **não** a demanda para a direita. A demanda representa só o investimento privado. O efeito sobre o juro (sobe) é o mesmo nas duas leituras, mas a prova pede a do livro.

**Crowding out parcial:** o investimento cai **menos** do que o déficit, porque o juro maior induz as famílias a poupar um pouco mais (movimento ao longo de O). O mesmo vale ao contrário para o superávit.

**Superávit (T > G):** poupança pública ↑ → oferta desloca para a direita → juro ↓ → investimento ↑ → mais acumulação de capital → crescimento mais rápido.

**Quais combinações fiscais reduzem inequivocamente a oferta?** Como poupança pública = T − G: **T ↓ e G ↑** reduzem T − G sem ambiguidade. T ↑ e G ↑ (ou T ↓ e G ↓) têm efeito ambíguo, que depende das magnitudes.

### 10. Hipóteses do modelo e divergências entre escolas

- **Hipóteses:** um único mercado e uma única taxa de juros; renda Y dada (pleno emprego, longo prazo); economia fechada; poupança sensível ao juro.
- **Visão clássica/neoclássica (a do modelo):** o juro é o preço que equilibra poupança e investimento; poupar mais é sempre bom para o crescimento.
- **Visão keynesiana:** a poupança depende sobretudo da **renda**, não do juro; o juro de curto prazo é determinado no **mercado monetário** (preferência pela liquidez). No curto prazo, um aumento da vontade de poupar reduz o consumo, a demanda e a renda, e a poupança total pode não subir: o **paradoxo da parcimônia**. Com desemprego, o déficit pode elevar a renda e até estimular o investimento (*crowding in*).
- **Equivalência ricardiana (Barro):** se as famílias anteciparem que o déficit de hoje será pago com impostos amanhã, aumentam a poupança privada no mesmo montante. A poupança nacional não muda, e **não há crowding out**. A evidência empírica é mista.
- **Economia aberta:** o déficit pode ser financiado por capital estrangeiro, o que atenua o crowding out doméstico, mas gera déficit externo (os “déficits gêmeos”).

## Parte 1.D — Como as três aulas se conectam

As três aulas descrevem a **economia real no longo prazo**: a Aula 08 explica como a poupança vira investimento, a Aula 06 explica como o investimento (em capital físico e humano) vira produtividade e padrão de vida, e a Aula 07 explica por que parte da força de trabalho fica sem produzir mesmo em equilíbrio.

![síntese das Aulas 06, 07 e 08](img/sintese-aulas-06-07-08.png)

A linha de cima é a Aula 08, a linha do meio (lida da direita para a esquerda) é a Aula 06, e as caixas de baixo mostram o que desloca a produtividade e o padrão de vida por fora da acumulação de capital.

Três cadeias que costumam cair juntas:

1. **Déficit público persistente:** T − G < 0 → poupança nacional ↓ → oferta de fundos desloca para a esquerda → r ↑ → I ↓ (crowding out) → K/L cresce menos → Y/L menor no futuro → padrão de vida da próxima geração menor.
2. **Incentivo fiscal à poupança:** oferta desloca para a direita → r ↓ → I ↑ → K/L ↑ → Y/L ↑, com crescimento acelerado só temporariamente (rendimentos decrescentes) e nível permanentemente mais alto.
3. **Rigidez salarial:** salário acima do equilíbrio → desemprego estrutural → menos trabalhadores produzindo → PIB abaixo do potencial; se a rigidez atinge os jovens menos qualificados, eles acumulam menos experiência, ou seja, menos capital humano (H/L), e o efeito alcança a produtividade futura.

| Tema | Visão clássica/neoclássica | Visão keynesiana e outras |
| --- | --- | --- |
| Crescimento | Solow: acumular K só eleva o nível; a taxa de longo prazo vem da tecnologia exógena | Crescimento endógeno (Romer): P&D e capital humano podem elevar a taxa permanentemente |
| Desemprego | Friccional + estrutural (rigidez); o mercado se ajusta | Desemprego involuntário por falta de demanda agregada; papel do estímulo |
| Poupança e juros | Juro equilibra S e I; poupar mais é bom | Poupança depende da renda; paradoxo da parcimônia no curto prazo |
| Déficit | Crowding out | Pode haver crowding in com desemprego; equivalência ricardiana anula o efeito |

## Parte 1.E — Temas cobrados na P2 de 2026.1 que não estão nas Aulas 06–08

A prova do período passado cobrou **valor presente**, **multiplicador monetário**, **Teoria Quantitativa da Moeda** e **efeito Fisher**. Nenhum desses temas aparece nos slides do projeto (Aulas 01 a 08). Eles seguem os capítulos do Mankiw sobre ferramentas de finanças, sistema monetário e crescimento monetário e inflação. Vale confirmar com a professora se entram na sua P2; estudar não custa, pois três das seis questões da prova anterior dependiam deles.

### 1. Valor presente e juros compostos

Um real hoje vale mais do que um real no futuro, porque pode ser aplicado e render juros. Com taxa r ao ano e n anos, em juros compostos:

```latex
VF = VP \,(1 + r)^n \qquad \Longleftrightarrow \qquad VP = \frac{VF}{(1 + r)^n}
```

- **Valor futuro (VF):** quanto uma quantia de hoje vale daqui a n anos.
- **Valor presente (VP):** quanto uma quantia futura vale hoje. Calculá-lo é **descontar** o valor futuro.
- **Regra de decisão:** entre pagamentos em datas diferentes, compare os valores presentes; o maior VP é o melhor.

Relações que caem em prova:

| Se… | VP | Por quê |
| --- | --- | --- |
| r sobe | Cai | Desconta-se mais forte: o futuro vale menos hoje |
| n sobe (pagamento mais distante) | Cai | Mais períodos de desconto |
| VF sobe | Sobe | Proporcional |

**Conexão com a Aula 08:** uma empresa só investe se o valor presente dos retornos do projeto superar o custo. Quando r sobe, o VP dos retornos cai e menos projetos valem a pena. Por isso a demanda por fundos para empréstimos tem inclinação negativa.

Exemplo: R$ 1.000 aplicados a 5% ao ano por 10 anos viram 1.000 × 1,05^10 ≈ R$ 1.628,89. Ao contrário, R$ 1.000 a receber daqui a 10 anos valem hoje 1.000 / 1,05^10 ≈ R$ 613,91.

### 2. Sistema monetário, bancos e o multiplicador

**Funções da moeda:** meio de troca, unidade de conta e reserva de valor. A moeda atual é **fiduciária** (sem valor intrínseco, aceita por decreto e confiança), diferente da moeda-mercadoria (ouro).

**Banco Central do Brasil** controla a oferta de moeda com três instrumentos clássicos:

1. **Operações de mercado aberto:** compra e venda de títulos públicos; é como o BC conduz a taxa Selic para a meta definida pelo Copom.
2. **Reservas compulsórias:** fração dos depósitos que os bancos são obrigados a manter no BC.
3. **Redesconto:** empréstimos do BC aos bancos; uma taxa maior desestimula os bancos a tomar reservas emprestadas.

**Sistema de reservas fracionárias.** Os bancos guardam só uma fração R dos depósitos e emprestam o resto. O dinheiro emprestado volta ao sistema como novo depósito, que é de novo parcialmente emprestado, e assim por diante. Com R = 10% e um depósito inicial de R$ 100:

```latex
100 + 90 + 81 + 72{,}9 + \dots = \frac{100}{1 - 0{,}9} = 1.000
```

**Multiplicador monetário** (caso simples do Mankiw):

```latex
m = \frac{1}{R} \qquad\qquad M = m \times \text{Reservas}
```

Hipóteses do caso simples: (1) os bancos não guardam reservas voluntárias além do compulsório; (2) o público não retém papel-moeda e deposita tudo. Se qualquer uma falha, parte do dinheiro “sai” da cadeia de empréstimos e o multiplicador efetivo fica **menor** que 1/R. Por isso 1/R dá a oferta **máxima**.

**Mecanismo do compulsório:** alíquota ↑ → cada depósito gera menos empréstimos → multiplicador ↓ → oferta de moeda ↓ → crédito mais escasso e caro → atividade e inflação ↓. É política **contracionista**; reduzir a alíquota é expansionista.

### 3. Teoria Quantitativa da Moeda (TQM)

A **equação quantitativa** é uma identidade:

```latex
M \times V = P \times Y
```

M = quantidade de moeda; V = velocidade de circulação (quantas vezes cada real é usado no ano); P = nível de preços; Y = produto real. P × Y é o PIB nominal.

A identidade vira **teoria** com duas hipóteses:

1. **V é relativamente estável** ao longo do tempo.
2. **Y é determinado por fatores reais** (trabalho, capital, recursos e tecnologia, ou seja, a produtividade da Aula 06), e não pela moeda. Isso é a **dicotomia clássica** e a **neutralidade monetária** no longo prazo.

Conclusão: com V e Y dados, um aumento de M se traduz em aumento **proporcional** de P. Em taxas de crescimento:

```latex
\%\Delta M + \%\Delta V = \%\Delta P + \%\Delta Y \;\Rightarrow\; \pi \approx \%\Delta M - \%\Delta Y \quad (V \text{ constante})
```

Crescimento rápido e persistente da moeda causa inflação alta e persistente; nos casos extremos, hiperinflação. Quando o governo financia gastos emitindo moeda, cobra o **imposto inflacionário**, que corrói o poder de compra de quem retém moeda.

**Divergência:** para os keynesianos, no curto prazo a moeda **não é neutra** (preços e salários são rígidos, e mais moeda pode elevar Y), e V pode variar bastante. A neutralidade vale como proposição de longo prazo.

### 4. Efeito Fisher

A taxa de juros **nominal** (i) é a contratada; a **real** (r) desconta a inflação:

```latex
i \approx r + \pi^e \qquad \text{(exata: } (1 + i) = (1 + r)(1 + \pi^e)\text{)}
```

No longo prazo, r é determinada pelo mercado de fundos para empréstimos (Aula 08): poupança e investimento, ou seja, fatores reais. Pela neutralidade, a moeda não a afeta. Logo, quando a inflação esperada sobe, a taxa nominal sobe **na mesma proporção (um para um)** e a taxa real **não muda**. Esse é o **efeito Fisher**.

Nuance: no curto prazo, uma inflação **inesperada** pega os contratos com i já fixado: a taxa real realizada cai, e há redistribuição de renda dos credores para os devedores.

### 5. Desemprego como indicador da atividade (cobrado na Q4)

A taxa de desemprego anda **na direção oposta** à atividade econômica. Nas expansões, as empresas produzem e contratam mais e o desemprego cíclico cai; nas recessões, ocorre o contrário. Essa relação inversa entre o crescimento do PIB e a variação do desemprego é a **Lei de Okun** (além dos slides). Comparar a taxa observada com a **taxa natural** indica se a economia está acima ou abaixo do seu potencial: desemprego acima da natural sugere ociosidade; desemprego abaixo dela sugere mercado aquecido e pressão inflacionária. As limitações da Aula 07 (desalentados, subocupação) pedem que o indicador seja lido junto com a participação e o nível de ocupação.

## Parte 2 — Resumo executivo para revisão rápida

### Fórmulas para memorizar

| Fórmula | O que mede | Cuidado |
| --- | --- | --- |
| Y = A F(L, K, H, N) | Função de produção | A sobe → curva inteira sobe |
| Y/L = A F(1, K/L, H/L, N/L) | Produtividade (por RCE, com x = 1/L) | Só vale com retornos constantes de escala |
| Dobra em ≈ 70/x anos | Regra dos 70 | x em % ao ano |
| FT = E + D | Força de trabalho | Desalentados não entram |
| u = D/FT × 100 | Taxa de desemprego | Denominador é FT, não PA |
| tp = FT/PA × 100 | Taxa de participação | PA = E + D + fora da FT |
| u = u natural + u cíclica | Decomposição do desemprego | Natural = friccional + estrutural |
| Y = C + I + G + EL | PIB (despesa) | Economia fechada: EL = 0 |
| S = Y − C − G = I | Poupança nacional = investimento | Identidade da economia, não do indivíduo |
| S = (Y − T − C) + (T − G) | Poupança privada + pública | T = impostos − transferências |
| S = I + EL | Economia aberta (além dos slides) | EL < 0 permite I > S |

### Relações diretas e inversas

| Se… | …então | Sinal |
| --- | --- | --- |
| K/L sobe (demais fixos) | Y/L sobe, mas cada vez menos | Direta, com rendimentos decrescentes |
| País mais pobre (k baixo) | Crescimento mais rápido, coeteris paribus | Inversa (efeito alcance) |
| Taxa de poupança sobe | Nível de Y/L sobe; taxa de crescimento sobe só no curto prazo | Direta (nível), transitória (taxa) |
| Salário acima do equilíbrio sobe | Desemprego estrutural sobe | Direta |
| Seguro-desemprego mais generoso | Desemprego friccional e duração sobem | Direta |
| Desalentados aumentam | u cai e tp cai | Inversa com u (ilusão) |
| Prazo do título / risco de crédito | Juro sobe | Direta |
| Isenção tributária do título | Juro cai | Inversa |
| Juro real sobe | Poupança (quantidade ofertada) sobe; investimento (quantidade demandada) cai | Direta com O; inversa com D |
| Déficit público sobe | O ←, r ↑, I ↓ (crowding out) | Inversa com I |

### Deslocamentos no mercado de fundos para empréstimos

| Choque | Curva que se desloca | Juro r | Quantidade Q (= S = I) |
| --- | --- | --- | --- |
| Incentivo fiscal à poupança | O → (direita) | ↓ | ↑ |
| Famílias decidem poupar mais (ex.: programa de TV) | O → | ↓ | ↑ |
| Crédito tributário ao investimento | D → | ↑ | ↑ |
| Otimismo empresarial | D → | ↑ | ↑ |
| Déficit orçamentário | O ← (esquerda) | ↑ | ↓ |
| Superávit orçamentário | O → | ↓ | ↑ |
| Crédito ao investimento financiado com déficit | D → e O ← | ↑ (certo) | Ambíguo |

### Classificações rápidas

| Situação | Classificação |
| --- | --- |
| Estudante em tempo integral, aposentado, dona de casa | Fora da FT |
| Quer trabalhar, mas parou de procurar | Desalentado (fora da FT) |
| De férias ou licença médica | Ocupado |
| Empreendedor, autônomo, negócio familiar | Ocupado |
| Procurou, está disponível e não trabalha | Desocupado (desempregado) |
| Procura breve, troca de emprego, mudança setorial | Desemprego friccional |
| Salário mínimo, sindicato, salário de eficiência | Desemprego estrutural |
| Recessão | Desemprego cíclico |
| Fábrica nova de multinacional | Investimento estrangeiro direto |
| Estrangeiro compra ações; empresa local investe | Investimento estrangeiro de portfólio |
| Comprar ações na B3 | Poupança (não é investimento em macro) |
| Comprar máquina nova, construir prédio | Investimento |

### Dez frases que valem pontos

1. No longo prazo, padrão de vida = produtividade.
2. Mais poupança muda o **nível**, não a **taxa** de crescimento de longo prazo.
3. Retornos constantes de escala e rendimentos decrescentes do capital convivem.
4. Conhecimento é bem público; capital humano não é.
5. Crescimento populacional tem efeito ambíguo (três canais).
6. A taxa de desemprego ignora desalentados e subocupados.
7. A maioria dos episódios é curta, mas a maior parte do desemprego observado é de longo prazo.
8. Salário acima do equilíbrio gera excedente de mão de obra; insiders ganham, outsiders perdem.
9. S = I é identidade; o juro real é o preço que a realiza no mercado de fundos.
10. Déficit reduz a oferta de fundos (não aumenta a demanda) e causa crowding out parcial.

## Parte 3 — Flashcards

Cubra a coluna da direita e responda em voz alta antes de conferir.

| # | Frente (pergunta) | Verso (resposta) |
| --- | --- | --- |
| 1 | O que é produtividade e por que ela determina o padrão de vida? | Quantidade de bens e serviços produzidos por unidade de trabalho. Como a renda da economia é igual à sua produção, só se consome muito por pessoa se se produz muito por pessoa. |
| 2 | Quais são os quatro determinantes da produtividade? | Capital físico por trabalhador (K/L), capital humano por trabalhador (H/L), recursos naturais por trabalhador (N/L) e conhecimento tecnológico (A). |
| 3 | Qual a diferença entre capital humano e conhecimento tecnológico? | Tecnologia é o que a sociedade sabe sobre como produzir (os “livros-texto”); capital humano é o quanto os trabalhadores absorveram desse saber por educação, treinamento e experiência. |
| 4 | Como se obtém Y/L = A F(1, K/L, H/L, N/L)? | Pela hipótese de retornos constantes de escala: xY = A F(xL, xK, xH, xN). Fazendo x = 1/L, divide-se tudo por L. |
| 5 | Retornos constantes de escala contradizem rendimentos decrescentes do capital? | Não. RCE: todos os insumos dobram e o produto dobra. Rendimentos decrescentes: só K aumenta, com os demais fixos, e cada unidade extra rende menos. |
| 6 | Pegadinha: uma taxa de poupança maior eleva permanentemente a taxa de crescimento? | Não. Eleva o crescimento só temporariamente; no longo prazo eleva o NÍVEL de produtividade e renda, por causa dos rendimentos decrescentes. |
| 7 | O que é o efeito de alcance e qual sua causa? | Países que partem pobres tendem a crescer mais rápido. Causa: rendimentos decrescentes, pois onde k é baixo cada unidade de capital gera muito produto. É condicional a instituições e políticas semelhantes. |
| 8 | Diferencie investimento estrangeiro direto e de portfólio. | Direto: capital possuído e operado por estrangeiro (fábrica de multinacional). Portfólio: financiado com dinheiro estrangeiro, mas operado por residentes (estrangeiro compra ações de empresa local). |
| 9 | Por que o conhecimento justifica política pública de P&D? | Porque é um bem público: uma vez criado, todos podem usar. Quem inventa não captura todo o benefício, então o mercado produz menos P&D que o socialmente ótimo. |
| 10 | Quais os três efeitos do crescimento populacional? | (1) Pressiona os recursos naturais (Malthus); (2) dilui o estoque de capital (K/L e H/L caem); (3) promove o progresso tecnológico (mais inventores). Efeito líquido ambíguo. |
| 11 | Fórmulas da taxa de desemprego e da taxa de participação. | u = D/FT × 100; tp = FT/PA × 100, com FT = E + D e PA = E + D + fora da FT. |
| 12 | Pegadinha: um desempregado desiste de procurar. O que acontece com u e tp? | Ele vira desalentado e sai da FT: D e FT caem 1, então u cai e tp cai. O desemprego “melhora” sem ninguém conseguir emprego. |
| 13 | Um empregado morre. O que acontece com u e tp? | FT e PA caem 1, D fica igual: u sobe (denominador menor). tp cai, porque (FT − 1)/(PA − 1) < FT/PA quando FT < PA. |
| 14 | Uma empreendedora com negócio próprio, uma dona de casa e um universitário que só estuda: como o IBGE classifica? | Empreendedora: ocupada. Dona de casa e universitário: fora da força de trabalho. Nenhum é desempregado. |
| 15 | Quais as três limitações da taxa de desemprego? | Exclui desalentados; não distingue meio período de integral (nem subocupados involuntários); há respostas equivocadas sobre a situação de trabalho. |
| 16 | “A maioria dos episódios de desemprego é curta” e “a maior parte do desemprego é de longo prazo”: contradição? | Não. Muitos episódios curtos convivem com poucos episódios longos que, por durarem muito, respondem pela maior parte do desemprego observado num momento. |
| 17 | Friccional x estrutural: definição e duração. | Friccional: tempo para achar o emprego adequado; períodos curtos. Estrutural: vagas insuficientes porque o salário está acima do equilíbrio; períodos longos. |
| 18 | Por que o seguro-desemprego aumenta o desemprego? | Porque o benefício cessa quando a pessoa se emprega: o desempregado tem menos incentivo para procurar e aceitar vagas pouco atraentes. Aumenta o friccional, mas reduz a incerteza e pode melhorar o match. |
| 19 | No gráfico do salário mínimo, de onde vem o desemprego? | Do excedente Ls − Ld: trabalhadores que perdem o emprego (Le − Ld) mais novos entrantes atraídos pelo salário maior (Ls − Le). Só ocorre se Wm > We. |
| 20 | Quem ganha e quem perde com um sindicato que eleva o salário? | Insiders (os que ficam empregados) ganham. Outsiders perdem: ficam desempregados ou vão para o setor não sindicalizado, derrubando os salários ali. |
| 21 | Título x ação: qual a relação do investidor com a empresa? | Detentor de título é credor (recebe juros). Acionista é sócio (participa de lucros e riscos). |
| 22 | Quatro fatores que elevam ou reduzem o juro de um título. | Prazo maior → juro maior; risco de crédito maior → juro maior; isenção tributária → juro menor; indexação à inflação protege o poder de compra. |
| 23 | Qual a principal vantagem de um fundo mútuo? | Diversificação fácil, mesmo com pouco dinheiro. Não garante retorno e não elimina a flutuação de preços. |
| 24 | Derive S = I numa economia fechada. | Y = C + I + G. Defina S = Y − C − G. Então S = I. |
| 25 | Pegadinha: comprar ações da Vale é investimento? | Em macroeconomia, não: é poupança. Investimento é a compra de capital novo (máquinas, prédios). |
| 26 | Pegadinha: o déficit público desloca qual curva no mercado de fundos? | A OFERTA para a esquerda, porque reduz a poupança nacional (T − G < 0). Juro sobe, investimento cai: crowding out. |
| 27 | Um crédito tributário ao investimento desloca qual curva e com qual efeito? | Demanda para a direita: juro sobe e a quantidade de fundos (poupança = investimento) sobe. A poupança aumenta por movimento ao longo da oferta. |
| 28 | Que combinação fiscal reduz inequivocamente a oferta de fundos? | Reduzir impostos e aumentar gastos: T ↓ e G ↑ reduzem T − G sem ambiguidade. |
| 29 | O que diz a equivalência ricardiana sobre o crowding out? | Se as famílias anteciparem impostos futuros para pagar o déficit, poupam mais hoje no mesmo montante; a poupança nacional não muda e não há crowding out. |

**Flashcards extras (temas da prova de 2026.1, Parte 1.E)**

| # | Frente (pergunta) | Verso (resposta) |
| --- | --- | --- |
| 30 | Fórmulas de valor futuro e valor presente. | VF = VP (1 + r)^n; VP = VF / (1 + r)^n. Entre pagamentos em datas diferentes, escolha o de maior VP. |
| 31 | O que acontece com o VP quando o juro sobe ou o prazo aumenta? | Cai nos dois casos: desconta-se mais forte ou por mais períodos. Por isso o investimento cai quando r sobe. |
| 32 | Multiplicador monetário simples e oferta máxima de moeda. | m = 1/R; M = m × reservas. Com R = 10% e reservas de 100: m = 10 e M = 1.000. |
| 33 | Pegadinha: por que 1/R é a oferta “máxima”? | Porque supõe que os bancos não guardam reservas voluntárias e que o público não retém papel-moeda. Se isso falha, o multiplicador efetivo é menor. |
| 34 | Efeito de elevar o compulsório. | O multiplicador cai, os bancos emprestam menos, a oferta de moeda cai: política contracionista (menos crédito, atividade e inflação). |
| 35 | Equação quantitativa e as duas hipóteses da TQM. | M × V = P × Y. Hipóteses: V estável e Y determinado por fatores reais (neutralidade). Então M ↑ eleva P na mesma proporção. |
| 36 | Inflação pela TQM em taxas de crescimento. | Com V constante: π ≈ %ΔM − %ΔY. |
| 37 | Efeito Fisher: o que acontece com i e r quando a inflação esperada sobe? | i ≈ r + πe. No longo prazo, i sobe um para um com πe e r não muda, pois é fixada por fatores reais (poupança e investimento). |
| 38 | Relação entre desemprego e atividade econômica. | Inversa: expansão reduz o desemprego cíclico, recessão o eleva (Lei de Okun). Desemprego acima da taxa natural indica ociosidade. |

## Parte 4 — Lista de exercícios

São 24 questões: 7 fáceis, 9 médias e 8 difíceis. As marcadas com **\[slides\]** são os exercícios e testes rápidos das aulas. Resolva tudo antes de abrir o gabarito.

### Nível fácil (fixação)

**F1. Verdadeiro ou falso? Justifique as falsas.**

1. Um país sem recursos naturais não pode atingir alto padrão de vida.
2. Com retornos constantes de escala, dobrar apenas o capital dobra a produção.
3. A educação tem custo de oportunidade, assim como o investimento em capital físico.
4. A taxa de desemprego é calculada como desempregados divididos pela população adulta.
5. Uma pessoa afastada do trabalho por doença está desempregada.
6. O desemprego estrutural explica períodos longos de desemprego.
7. Na emissão de ações, os compradores tornam-se credores da empresa.
8. Em uma economia fechada, a poupança nacional é igual ao investimento.

**F2. \[slides — Teste rápido 1\]** Lara quer lançar um jornal local, mas não possui os recursos. Ela pega emprestado $ 60 mil de seu amigo Carlos, a quem promete juros de 7%, e recebe outros $ 40 mil de seu amigo João, a quem promete 10% de seus lucros. O que melhor descreve a situação?

- a. Carlos é acionista, e Lara é detentora de títulos.
- b. Carlos é acionista, e João é detentor de títulos.
- c. João é acionista, e Lara é detentora de títulos.
- d. João é acionista, e Carlos é detentor de títulos.

**F3. \[slides — Teste rápido 2\]** Um título tende a pagar uma alta taxa de juros se for:

- a. um título de curto prazo, em vez de longo prazo.
- b. um título municipal isento de tributação federal.
- c. emitido pelo governo federal, em vez de por uma corporação.
- d. emitido por uma empresa de qualidade de crédito duvidosa.

**F4. \[slides — Teste rápido 3\]** A principal vantagem dos fundos mútuos é que eles fornecem:

- a. um retorno garantido pelo governo.
- b. uma maneira fácil de manter uma carteira diversificada.
- c. um ativo amplamente utilizado como meio de troca.
- d. uma forma de evitar flutuações nos preços de ações e títulos.

**F5. Classifique cada pessoa (metodologia PNAD Contínua) como ocupada, desocupada ou fora da força de trabalho:**

1. Maria, 35 anos, em licença-maternidade.
2. José, 60 anos, aposentado, não procura trabalho.
3. Ana, 22 anos, procura estágio há três meses e está disponível.
4. Pedro, 40 anos, motorista de aplicativo sem carteira assinada.
5. Lúcia, 45 anos, quer trabalhar, mas parou de procurar porque acha que não há vagas na cidade.
6. Carlos, 15 anos, só estuda e não procura trabalho.
7. Rita, 30 anos, dona de casa, começou a enviar currículos nesta semana e está disponível.

**F6. Classifique cada caso como desemprego friccional, estrutural ou cíclico:**

1. Uma engenheira pediu demissão e está avaliando três propostas antes de aceitar uma.
2. O sindicato dos portuários negociou um salário acima do equilíbrio, e muitos que querem trabalhar no porto não conseguem vaga.
3. O desemprego subiu durante a recessão de 2015–2016.
4. Com a migração da demanda de jornais impressos para mídia digital, gráficos demitidos procuram vagas em outros setores.
5. Jovens pouco qualificados não encontram vaga porque o salário mínimo está acima do salário de equilíbrio do seu mercado.

**F7. \[slides — Testes rápidos 6 e 7\]**

(a) Se um famoso programa de TV sobre finanças pessoais convencer as pessoas a economizar mais para a aposentadoria, a curva de \_\_\_\_ dos fundos emprestáveis se deslocará, impulsionando a taxa de juros de equilíbrio para \_\_\_\_. (a. oferta; cima — b. oferta; baixo — c. demanda; cima — d. demanda; baixo)

(b) Se a comunidade empresarial se tornar mais otimista em relação à lucratividade do capital, a curva de \_\_\_\_ dos fundos emprestáveis se deslocará, impulsionando a taxa de juros de equilíbrio para \_\_\_\_. (mesmas alternativas)

### Nível médio (aplicação e cálculo)

**M1. \[slides — Exercício 1, Aula 07\]** Em abril de 2020, na recessão da Covid-19, o Bureau of Labor Statistics anunciou que, entre os adultos estadunidenses, 133.320.000 estavam empregados, 23.038.000 desempregados e 103.538.000 fora da força de trabalho. Calcule: (a) a população adulta; (b) a força de trabalho; (c) a taxa de participação; (d) a taxa de desemprego.

**M2. \[slides — Exercício 2, Aula 07\]** Diga se cada evento aumenta, diminui ou não afeta a taxa de desemprego e a taxa de participação:

1. Depois de uma longa procura, Jon consegue um emprego.
2. Tyrion, estudante em tempo integral, termina a faculdade e imediatamente consegue emprego.
3. Após uma busca sem sucesso, Arya desiste de procurar e se aposenta.
4. Daenerys deixa o emprego para se tornar dona de casa.
5. Sansa faz aniversário, torna-se adulta, mas não tem interesse em trabalhar.
6. Jaime faz aniversário, torna-se adulto e começa a procurar emprego.
7. Cersei morre enquanto aproveitava a aposentadoria.
8. Jorah morre trabalhando longas horas no escritório.

**M3. \[slides — Teste rápido 4\]** Se o governo arrecada mais do que gasta e as famílias consomem mais do que recebem em renda após os impostos, então:

- a. a poupança privada e a pública são ambas positivas.
- b. a poupança privada e a pública são ambas negativas.
- c. a poupança privada é positiva, mas a pública é negativa.
- d. a poupança privada é negativa, mas a pública é positiva.

**M4. \[slides — Teste rápido 5\]** Uma economia fechada tem renda de $ 1.000, gastos do governo de $ 200, impostos de $ 150 e investimento de $ 250. Qual é a poupança privada? (a. $ 100 — b. $ 200 — c. $ 300 — d. $ 400)

**M5. \[slides — Teste rápido 8\]** Quais políticas reduziriam inequivocamente a oferta de fundos emprestáveis e causariam crowding out?

- a. aumento dos impostos e diminuição dos gastos do governo.
- b. diminuição dos impostos e aumento dos gastos do governo.
- c. aumento dos impostos e dos gastos do governo.
- d. diminuição dos impostos e dos gastos do governo.

**M6. Contas nacionais.** Numa economia fechada: Y = 10.000, C = 6.500, G = 2.000 e T (impostos menos transferências) = 1.800.

(a) Calcule a poupança privada, a pública e a nacional, e o investimento.

(b) O governo está em déficit ou superávit? De quanto?

(c) O governo eleva G em 300, mantendo Y, C e T. Recalcule a poupança pública, a nacional e o investimento. O que esse resultado ilustra?

**M7. Função de produção.** Seja Y = A K^(1/2) L^(1/2), com A = 1.

(a) Mostre que a função tem retornos constantes de escala.

(b) Escreva a produção por trabalhador y em função de k = K/L.

(c) Calcule y para k = 4, 16 e 28. Compare os ganhos de y nos dois aumentos de 12 unidades de k. Que propriedade isso ilustra?

(d) Se A dobrar, o que acontece com y para qualquer k? Represente graficamente.

(e) Pela regra dos 70, em quantos anos dobra uma renda per capita que cresce 2% ao ano? E 3,5% ao ano?

**M8. Salário mínimo.** No mercado de trabalho não qualificado, a demanda é Ld = 1.000 − 50w e a oferta é Ls = 200 + 30w (w em R$ por hora; L em milhares de trabalhadores).

(a) Encontre o salário e o emprego de equilíbrio.

(b) O governo fixa um mínimo de R$ 12. Calcule o emprego, a oferta e o desemprego. Decomponha o desemprego entre quem perdeu o emprego e quem entrou no mercado.

(c) E se o mínimo fosse R$ 8?

**M9. Mercado de fundos (algébrico).** A poupança nacional é S = 700 + 100r e o investimento é I = 1.700 − 100r (r em % ao ano; valores em R$ bilhões). Inicialmente o orçamento está equilibrado (T = G).

(a) Calcule r e Q de equilíbrio.

(b) Um incentivo fiscal faz as famílias pouparem 200 a mais a cada taxa de juros. Novo equilíbrio?

(c) Partindo de (a), o governo passa a ter déficit de 200. Novo equilíbrio? Quanto cai o investimento? Quanto varia a poupança privada? Explique por que o crowding out é parcial.

(d) Partindo de (a), um crédito tributário faz as empresas quererem investir 200 a mais a cada taxa de juros. Novo equilíbrio?

### Nível difícil (análise crítica e cenários)

**D1. Poupança e crescimento.** Um país pobre eleva sua taxa de poupança de 10% para 30% do PIB e mantém esse patamar. Um ministro promete que “o PIB per capita passará a crescer 3 pontos percentuais a mais por ano, para sempre”. Avalie a promessa usando rendimentos decrescentes e o efeito de alcance. Que políticas poderiam sustentar crescimento mais alto por mais tempo?

**D2. Pacote fiscal combinado.** Usando as funções de M9, o governo cria um crédito tributário que eleva a demanda por investimento em 200 a cada juro e o financia com um déficit de 200. Calcule o novo equilíbrio. Em geral (sem os números), o que se pode afirmar sem ambiguidade sobre r e sobre Q? O pacote atinge o objetivo de elevar o investimento?

**D3. A ilusão do desemprego em queda.** Período 1: 900 ocupados, 100 desocupados, 1.000 fora da força de trabalho. Do período 1 para o 2: 10 ocupados perdem o emprego e passam a procurar; 30 desocupados desistem de procurar (desalento). A população adulta não muda.

(a) Calcule u, tp e o nível de ocupação (E/PA) nos dois períodos.

(b) Um jornal noticia: “Desemprego cai e mercado de trabalho melhora”. Avalie a manchete.

(c) Que indicador do IBGE capta melhor essa piora?

**D4. Seguro-desemprego mais generoso.** O governo dobra o número de parcelas do seguro-desemprego. Analise os efeitos sobre: (a) o desemprego friccional e a duração média; (b) a qualidade do match e a produtividade; (c) a taxa de desemprego medida (pense em quem declara procurar só para manter o benefício); (d) o bem-estar. Conclua se “aumentar o desemprego” torna a política ruim.

**D5. Sindicatos em dois setores.** Uma economia tem um setor A, sindicalizado, e um setor B, competitivo. O sindicato de A consegue um salário acima do equilíbrio. Analise o emprego em A, o salário e o emprego em B e o desemprego total em dois casos: (i) os outsiders migram para B; (ii) os outsiders preferem esperar desempregados por uma vaga em A. Depois, apresente o argumento dos defensores dos sindicatos em mercados com grandes empregadores.

**D6. População e padrão de vida.** Um país tem população crescendo 3% ao ano. Analise os três canais pelos quais isso afeta Y/L, relacione cada canal a um termo de Y/L = A F(1, K/L, H/L, N/L) e diga em que condições o efeito líquido poderia ser positivo. Por que a previsão de Malthus falhou?

**D7. Déficit na recessão.** Com desemprego de 14%, um economista afirma: “O governo deve evitar déficits, porque eles sempre causam crowding out e reduzem o crescimento”. Avalie a afirmação sob três lentes: (a) o modelo de fundos para empréstimos; (b) a visão keynesiana; (c) a equivalência ricardiana. Que hipótese do modelo de fundos para empréstimos é a mais questionável nesse cenário?

**D8. Financiando uma fábrica.** A Empresa X precisa de R$ 500 milhões para construir uma fábrica e avalia emitir debêntures ou abrir capital (IPO) na B3.

(a) Que relação os investidores terão com a empresa em cada caso?

(b) Se a agência de rating rebaixar a nota de crédito da empresa antes da emissão, o que acontece com o juro das debêntures? E se elas forem de prazo mais longo?

(c) Depois do IPO, as ações sobem 40% na B3. A empresa recebe mais recursos com isso?

(d) Do ponto de vista macroeconômico, quais destas operações são investimento: a compra de debêntures pelos poupadores, a compra de ações no IPO, a revenda das ações na B3, a construção da fábrica?

## Parte 4 — Gabarito comentado

### Fácil

**F1.**

1. **Falso.** Recursos naturais ajudam, mas não são necessários: o Japão tem poucos e é rico, porque importa insumos e exporta manufaturados. O que decide é a produtividade (K/L, H/L, A).
2. **Falso.** RCE significa que dobrar **todos** os insumos dobra o produto. Dobrar só o capital aumenta o produto menos que o dobro (rendimentos decrescentes).
3. **Verdadeiro.** Quem estuda abre mão do salário que poderia ganhar, assim como investir em capital físico exige abrir mão de consumo.
4. **Falso.** u = D/FT × 100. Dividir pela população adulta é o erro clássico.
5. **Falso.** Afastados por doença ou férias são ocupados.
6. **Verdadeiro.** O friccional explica os períodos curtos; o estrutural, os longos.
7. **Falso.** Compradores de ações tornam-se **sócios** (acionistas). Credores são os compradores de títulos.
8. **Verdadeiro.** S = Y − C − G e Y = C + I + G implicam S = I.

**F2. Resposta: d.** Carlos emprestou com juros fixos (7%): é credor, ou seja, detentor de títulos. João recebe uma fração dos lucros: é sócio, ou seja, acionista. (a) e (b) invertem os papéis. (c) erra porque Lara é a tomadora (emissora), não detentora.

**F3. Resposta: d.** Maior risco de crédito exige prêmio de risco. (a) Errada: prazo **curto** paga juro menor. (b) Errada: a isenção permite pagar juro **menor**. (c) Errada: o governo federal é o emissor mais seguro e paga menos.

**F4. Resposta: b.** A vantagem é a diversificação. (a) Não há garantia de retorno. (c) Meio de troca é função da moeda (e, em parte, dos depósitos bancários). (d) A carteira continua sujeita às flutuações; a diversificação só reduz o risco específico de cada empresa.

**F5.**

1. Maria: **ocupada** (afastamento temporário).
2. José: **fora da FT** (aposentado, não procura).
3. Ana: **desocupada** (não trabalha, procura e está disponível).
4. Pedro: **ocupado** (autônomo informal é ocupado; carteira assinada não importa).
5. Lúcia: **fora da FT**, como **desalentada** (quer trabalhar, mas não procura).
6. Carlos: **fora da FT**. Com 15 anos ele já está na idade de trabalhar do IBGE (14 anos ou mais), mas não procura.
7. Rita: **desocupada**. Ela deixou de ser dona de casa fora da FT ao procurar ativamente e estar disponível.

**F6.**

1. **Friccional:** tempo de busca pelo melhor match.
2. **Estrutural:** salário acima do equilíbrio fixado por sindicato.
3. **Cíclico:** desvio em relação à taxa natural durante a recessão.
4. **Friccional** (na classificação do Mankiw): mudanças setoriais na demanda geram desemprego enquanto os trabalhadores procuram vagas em outros setores. Alguns livros chamam isso de estrutural (descompasso de qualificações), então justifique na prova.
5. **Estrutural:** salário mínimo restritivo.

**F7.** (a) **b**: poupar mais desloca a **oferta** para a direita e o juro **cai**. (b) **c**: o otimismo eleva o investimento desejado a cada juro, a **demanda** se desloca para a direita e o juro **sobe**. Nas duas, a curva que não se desloca sofre apenas movimento ao longo dela.

### Médio

**M1.**

(a) PA = 133.320.000 + 23.038.000 + 103.538.000 = **259.896.000**.

(b) FT = 133.320.000 + 23.038.000 = **156.358.000**.

(c) tp = 156.358.000 / 259.896.000 × 100 ≈ **60,2%**.

(d) u = 23.038.000 / 156.358.000 × 100 ≈ **14,7%**.

**M2.** Use o raciocínio “muda D? FT? PA?”.

| Evento | D | FT | PA | u | tp |
| --- | --- | --- | --- | --- | --- |
| 1. Jon (desempregado → empregado) | − | = | = | Diminui | Não muda |
| 2. Tyrion (fora → empregado) | = | + | = | Diminui | Aumenta |
| 3. Arya (desempregada → fora) | − | − | = | Diminui | Diminui |
| 4. Daenerys (empregada → fora) | = | − | = | Aumenta | Diminui |
| 5. Sansa (novo adulto fora da FT) | = | = | + | Não muda | Diminui |
| 6. Jaime (novo adulto desempregado) | + | + | + | Aumenta | Aumenta |
| 7. Cersei (morre fora da FT) | = | = | − | Não muda | Aumenta |
| 8. Jorah (morre empregado) | = | − | − | Aumenta | Diminui |

Detalhes: em 3, u = (D − 1)/(FT − 1) cai porque D < FT. Em 6, tp = (FT + 1)/(PA + 1) sobe porque FT < PA. Em 8, D fica igual e FT cai, então u sobe; tp = (FT − 1)/(PA − 1) cai porque FT < PA.

**M3. Resposta: d.** Governo arrecada mais do que gasta: T > G, então poupança pública positiva. Famílias consomem mais do que a renda disponível: C > Y − T, então poupança privada negativa. As demais alternativas erram ao menos um dos sinais.

**M4. Resposta: c ($ 300).** Passo a passo: (1) economia fechada, então S = I = 250. (2) Poupança pública = T − G = 150 − 200 = −50. (3) Poupança privada = S − poupança pública = 250 − (−50) = 300. Conferência: C = Y − T − poupança privada = 1.000 − 150 − 300 = 550, e C + I + G = 550 + 250 + 200 = 1.000 = Y. A alternativa (a) $ 100 resulta de somar o déficit com o sinal errado (250 − 150); a (b) $ 200 confunde poupança privada com G.

**M5. Resposta: b.** Poupança pública = T − G. Com T ↓ e G ↑, ela cai inequivocamente, a oferta se desloca para a esquerda, o juro sobe e o investimento cai (crowding out). (a) faz o contrário (superávit maior, juro cai). (c) e (d) têm efeito ambíguo: depende de qual variação é maior.

**M6.**

(a) Poupança privada = Y − T − C = 10.000 − 1.800 − 6.500 = **1.700**. Poupança pública = T − G = 1.800 − 2.000 = **−200**. Poupança nacional = 1.700 − 200 = **1.500** (confira: Y − C − G = 10.000 − 6.500 − 2.000 = 1.500). Investimento = S = **1.500**.

(b) **Déficit de 200** (T < G).

(c) G = 2.300. Poupança pública = 1.800 − 2.300 = **−500**; poupança nacional = 1.700 − 500 = **1.200**; investimento = **1.200**. Conferência: C + I + G = 6.500 + 1.200 + 2.300 = 10.000. O investimento cai 300, exatamente o aumento do gasto: **crowding out**. Aqui ele é total porque fixamos Y, C e T (a poupança privada não reage). No modelo de fundos para empréstimos, o juro sobe e induz mais poupança privada, então o crowding out é parcial (veja M9c).

**M7.**

(a) Multiplicando K e L por x: (xK)^(1/2) (xL)^(1/2) = x^(1/2) x^(1/2) K^(1/2) L^(1/2) = x × Y. O produto se multiplica por x: **retornos constantes de escala**.

(b) Dividindo por L: y = K^(1/2) L^(1/2) / L = (K/L)^(1/2), ou seja, **y = k^(1/2) = √k**.

(c) k = 4 → y = 2; k = 16 → y = 4; k = 28 → y ≈ 5,29. O primeiro aumento de 12 unidades de k (4 → 16) eleva y em 2; o segundo (16 → 28), em apenas 1,29. Isso ilustra os **rendimentos decrescentes do capital** e explica o efeito alcance: o mesmo investimento rende mais onde k é baixo.

(d) Com A = 2, y = 2√k: y **dobra para qualquer k**. A curva inteira se desloca para cima (não é movimento ao longo dela). Esse é o único canal que sustenta crescimento contínuo no modelo.

(e) 70/2 = **35 anos**; 70/3,5 = **20 anos**. Uma diferença de 1,5 ponto percentual encurta em 15 anos o tempo para dobrar a renda.

**M8.**

(a) Igualando: 1.000 − 50w = 200 + 30w → 800 = 80w → **salário de equilíbrio = R$ 10**; emprego de equilíbrio = 1.000 − 500 = **500 mil trabalhadores**.

(b) Com w = 12: Ld = 1.000 − 600 = **400 mil** (emprego efetivo, pois quem contrata decide); Ls = 200 + 360 = **560 mil**. Desemprego = 560 − 400 = **160 mil**. Decomposição: 500 − 400 = **100 mil perderam o emprego**; 560 − 500 = **60 mil novos entrantes** atraídos pelo salário maior. Os 400 mil que continuam empregados ganham mais (são os “insiders”).

(c) R$ 8 < R$ 10: o mínimo **não é restritivo**. O mercado continua em w = 10 e L = 500, sem desemprego estrutural.

**M9.**

(a) 700 + 100r = 1.700 − 100r → 200r = 1.000 → **r = 5%**; Q = 700 + 500 = **1.200**.

(b) Nova oferta S = 900 + 100r. 900 + 100r = 1.700 − 100r → **r = 4%**; Q = **1.300**. A oferta se deslocou 200, mas Q subiu só 100, porque o juro menor reduziu parte da poupança adicional (movimento ao longo de O) enquanto o investimento subiu ao longo de D.

(c) O déficit de 200 reduz a poupança nacional a cada juro: S = 500 + 100r. 500 + 100r = 1.700 − 100r → **r = 6%**; Q = I = **1.100**. O investimento cai **100** (de 1.200 para 1.100), metade do déficit. A poupança privada passa de 1.200 (= 700 + 100 × 5) para **1.300** (= 700 + 100 × 6), uma alta de 100. Leitura: dos 200 que o governo absorve, 100 vêm de menos investimento (crowding out) e 100 de mais poupança privada, induzida pelo juro maior. Por isso o crowding out é **parcial**.

(d) Nova demanda I = 1.900 − 100r. 700 + 100r = 1.900 − 100r → **r = 6%**; Q = **1.300**. Juro e quantidade sobem; a poupança aumenta ao longo da oferta.

### Difícil

**D1.** A promessa está **errada** quanto ao “para sempre”.

1. Mais poupança financia mais investimento, e k sobe. Como o país é pobre (k baixo, trecho íngreme da curva), o ganho inicial é grande: o crescimento acelera, e o efeito alcance reforça isso.
2. Com k mais alto, cada unidade adicional de capital rende menos (rendimentos decrescentes). O crescimento extra vai diminuindo.
3. No longo prazo, a economia atinge um **nível** permanentemente maior de Y/L, mas a **taxa** de crescimento volta a ser a determinada pelo progresso tecnológico.
4. Custo: o consumo presente cai (de 90% para 70% do PIB) em troca de consumo futuro maior.

Para crescer mais por mais tempo: P&D e difusão tecnológica (desloca a curva via A), educação e saúde (H/L), abertura ao comércio e ao investimento estrangeiro, e direitos de propriedade e estabilidade política (aumentam o retorno esperado do investimento). Na visão do crescimento endógeno, políticas de conhecimento podem até elevar a taxa de crescimento de forma permanente.

**D2.** Demanda: I = 1.900 − 100r. Oferta com déficit: S = 500 + 100r. Equilíbrio: 500 + 100r = 1.900 − 100r → **r = 7%**, **Q = 1.200**.

Em geral: a demanda vai para a direita e a oferta para a esquerda. Os dois movimentos **elevam o juro**, então r sobe sem ambiguidade. Sobre Q, um movimento o eleva e o outro o reduz, então o efeito é **ambíguo** e depende das magnitudes e inclinações; aqui, com deslocamentos simétricos, Q fica igual.

O pacote **não** atinge o objetivo: o investimento termina em 1.200, igual ao início. Sem o déficit, o crédito levaria I a 1.300 (M9d); o financiamento por déficit desfez esse ganho via juro mais alto. Lição: o modo de financiar uma política importa tanto quanto a política.

**D3.**

(a)

|  | Período 1 | Período 2 |
| --- | --- | --- |
| Ocupados (E) | 900 | 890 |
| Desocupados (D) | 100 | 100 + 10 − 30 = 80 |
| Fora da FT | 1.000 | 1.030 |
| FT = E + D | 1.000 | 970 |
| PA | 2.000 | 2.000 |
| u = D/FT | 10,0% | 80/970 ≈ 8,2% |
| tp = FT/PA | 50,0% | 48,5% |
| Nível de ocupação E/PA | 45,0% | 44,5% |

(b) A manchete é **enganosa**. A taxa de desemprego caiu de 10% para cerca de 8,2%, mas o número de ocupados **caiu** (de 900 para 890), a participação caiu e 30 pessoas desistiram de procurar. A queda de u vem do **desalento**, que tira pessoas do numerador e do denominador, e não de contratações. É exatamente a primeira limitação da taxa de desemprego.

(c) O **nível de ocupação** (E/PA), o número de desalentados e a **taxa composta de subutilização** do IBGE, que inclui desalentados na força de trabalho potencial, mostram a piora.

**D4.**

(a) **Aumenta o desemprego friccional e a duração:** com o benefício por mais tempo, o custo de continuar procurando cai, e o desempregado fica mais seletivo, recusando vagas pouco atraentes. A taxa natural sobe.

(b) **Pode melhorar o match:** mais tempo de busca permite encontrar empregos mais adequados às habilidades, com maior produtividade e menor rotatividade futura. É o argumento a favor.

(c) **Pode inflar a taxa medida:** quem não procura de fato pode declarar que procura para manter o benefício (resposta equivocada), contando como desocupado em vez de fora da FT.

(d) **Bem-estar:** reduz a incerteza de renda, suaviza o consumo e protege contra a pobreza. Há um trade-off entre seguro e incentivo.

Conclusão: elevar o desemprego **não** torna a política ruim por si só. O objetivo do seguro é reduzir a incerteza, e isso ele cumpre; a avaliação depende de pesar o ganho de proteção e de matches melhores contra o custo do desemprego mais longo e do financiamento do programa.

**D5.**

Setor A: o salário acima do equilíbrio reduz a quantidade demandada de trabalho, e o **emprego em A cai**. Os insiders que ficam ganham mais.

(i) **Outsiders migram para B:** a oferta de trabalho em B aumenta (deslocamento para a direita), o **salário em B cai** e o **emprego em B sobe**. O desemprego total pode não subir muito, mas a economia fica com alocação ineficiente (trabalho demais em B, de menos em A) e com maior desigualdade salarial entre os setores.

(ii) **Outsiders esperam por vagas em A:** não entram em B, então o **desemprego estrutural sobe** (desemprego de espera), e o salário em B pouco muda.

Argumento dos defensores: em mercados com poucos e grandes empregadores (monopsônio), as empresas pagam abaixo do valor do produto marginal e empregam menos que o eficiente. O sindicato contrabalança esse poder e pode elevar salário **e** emprego. Além disso, dá voz aos trabalhadores e ajuda a empresa a responder às suas preocupações, o que pode reduzir rotatividade e elevar a produtividade.

**D6.**

1. **Recursos naturais** (termo N/L): mais gente divide os mesmos recursos, e N/L cai. Malthus previa pobreza permanente porque a população cresceria mais que a produção de alimentos.
2. **Diluição do capital** (termos K/L e H/L): o capital físico e o educacional são divididos entre mais trabalhadores; com 3% ao ano, uma parte grande do investimento só mantém K/L constante, e escolas lotadas reduzem a educação por aluno.
3. **Progresso tecnológico** (termo A): mais pessoas significa mais cientistas, inventores e ideias, e o conhecimento, como bem público, beneficia todos.

O efeito líquido pode ser positivo se o canal 3 dominar: alta poupança e investimento em educação (para compensar a diluição), instituições que estimulem a inovação e acesso a recursos via comércio.

Malthus falhou porque subestimou o progresso tecnológico (novas variedades, fertilizantes, mecanização: a Revolução Verde), que fez a produção de alimentos crescer mais rápido que a população.

**D7.**

(a) **Modelo de fundos para empréstimos:** déficit → poupança nacional ↓ → oferta ← → juro ↑ → investimento ↓ (crowding out) → menor acumulação de capital e menor crescimento. Nesse modelo a afirmação procede (com crowding out parcial, não total).

(b) **Visão keynesiana:** com 14% de desemprego a economia está abaixo do potencial. O gasto público eleva a demanda agregada e a renda; com renda maior, a poupança (que depende da renda) aumenta e as empresas, com mais vendas, investem mais. Pode haver **crowding in**. Além disso, o juro de curto prazo é fixado no mercado monetário, e o banco central pode mantê-lo baixo.

(c) **Equivalência ricardiana:** se as famílias anteciparem impostos futuros, aumentam a poupança privada no mesmo valor do déficit; a poupança nacional não muda e **não há crowding out** (mas também não há estímulo).

A hipótese mais questionável é a de **renda dada no pleno emprego** (o modelo é de longo prazo). Com desemprego alto, a renda não está fixa, e a palavra “sempre” torna a afirmação falsa. Na prova, mostre o resultado do modelo e depois aponte suas hipóteses.

**D8.**

(a) Debêntures: os investidores são **credores** e recebem juros, sem participar dos lucros. IPO: tornam-se **sócios** (financiamento por capital próprio), com direito a lucros e expostos ao risco.

(b) Rebaixamento: maior risco de crédito, então o mercado exige **juro maior** (prêmio de risco). Prazo mais longo também tende a exigir **juro maior**.

(c) **Não.** A empresa só recebe recursos na emissão inicial. A valorização na B3 ocorre em negociações entre investidores (mercado secundário). Indiretamente, ela facilita futuras emissões e sinaliza otimismo sobre os lucros.

(d) Apenas a **construção da fábrica** é investimento (compra de capital novo). Comprar debêntures, subscrever ações no IPO e revendê-las na B3 são operações financeiras: do lado dos poupadores, poupança canalizada pelo sistema financeiro; a revenda é mera troca de propriedade entre investidores.

## Parte 5 — P2 de 2026.1 resolvida

A prova tinha seis questões de 2,0 pontos, e o aluno devia responder cinco. As Q1, Q2 e Q4 usam as Aulas 06, 08 e 07; as Q3, Q5 e Q6 usam a Parte 1.E. Uma estratégia segura é fazer as três quantitativas mais diretas (Q2, Q4, Q5) e escolher duas entre Q1, Q3 e Q6.

### Questão 1 — Determinantes da produtividade

**Enunciado:** enumere e descreva quatro determinantes da produtividade e explique como o aumento da produtividade contribui para o crescimento de longo prazo.

**Resposta-modelo:**

1. **Capital físico por trabalhador (K/L):** estoque de equipamentos e estruturas usados na produção. É um fator produzido: resulta de investimento.
2. **Capital humano por trabalhador (H/L):** conhecimento e habilidades adquiridos por educação, treinamento e experiência. Também é produzido e tem custo de oportunidade.
3. **Recursos naturais por trabalhador (N/L):** insumos fornecidos pela natureza (terra, rios, minerais), renováveis ou não. Ajudam, mas não são indispensáveis (caso do Japão).
4. **Conhecimento tecnológico (A):** o que a sociedade sabe sobre as melhores formas de produzir. Difere do capital humano: tecnologia é o conhecimento disponível; capital humano é quanto dele os trabalhadores absorveram.

Tudo se resume em Y/L = A F(1, K/L, H/L, N/L), obtida da função de produção com retornos constantes de escala.

**Ligação com o crescimento:** como a renda de um país é igual à sua produção, o padrão de vida (renda por pessoa) só cresce se a produção por trabalhador crescer. O aumento da produtividade eleva a renda per capita, o consumo possível e, por sua vez, a capacidade de poupar e investir, realimentando o processo. Dois canais: (i) a acumulação de K/L e H/L, que eleva a produtividade mas com rendimentos decrescentes, então seu efeito sobre a **taxa** de crescimento é temporário e o efeito permanente é sobre o **nível**; (ii) o progresso tecnológico (A), que desloca a função de produção para cima e é a fonte do crescimento sustentado. Conclusão: no longo prazo, o padrão de vida é determinado pela produtividade, e políticas que a afetam (poupança, educação, P&D, direitos de propriedade, comércio) definem o padrão de vida das próximas gerações.

### Questão 2 — Poupança, investimento e juros

Dados: Y = 12.000; C = 7.400; T = 2.100; G = 1.900; I = 4.000 − 80r (r em %).

**a)** Poupança privada = Y − T − C = 12.000 − 2.100 − 7.400 = **2.500**. Poupança pública = T − G = 2.100 − 1.900 = **200** (superávit).

**b)** Poupança nacional S = 2.500 + 200 = **2.700** (confira: Y − C − G = 12.000 − 7.400 − 1.900 = 2.700). Em economia fechada, I = S = **2.700**. Conferência: C + I + G = 7.400 + 2.700 + 1.900 = 12.000 = Y.

**c)** No equilíbrio do mercado de fundos, I(r) = S: 4.000 − 80r = 2.700 → 80r = 1.300 → **r = 16,25%**.

**d)** Com G = 2.300, a poupança pública passa de superávit a **déficit** (T − G cai 400), e a **poupança nacional cai** na mesma medida, pois Y, C e T estão constantes. A **oferta de fundos se desloca para a esquerda**: no juro antigo, a demanda por fundos supera a oferta, e a **taxa de juros real sobe**. Com juro maior, menos projetos são rentáveis e o **investimento cai** (movimento ao longo da curva de investimento). É o **crowding out**. Observação para valorizar a resposta: como aqui a poupança não depende do juro (C fixo), o investimento cai exatamente o aumento de G (crowding out total). Se a poupança privada reagisse ao juro, a queda seria parcial. (Só para conferir, sem precisar escrever na prova: S = 2.300, r = 21,25%, I = 2.300.)

### Questão 3 — Valor presente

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

### Questão 4 — Taxa de desocupação

Dados (em milhões): abaixo da idade de trabalhar 38,248; ocupados 101,976; desocupados 6,579; fora da força de trabalho 66,525.

**a)** Força de trabalho = 101,976 + 6,579 = **108,555 milhões**.

```latex
u = \frac{6{,}579}{108{,}555} \times 100 \approx 6{,}06\%
```

**Pegadinha:** os 38,248 milhões abaixo da idade de trabalhar **não entram em nenhuma conta**, nem na FT nem na PIA. Eles estão ali para testar se você sabe a definição. Se a prova pedisse mais: PIA = 101,976 + 6,579 + 66,525 = 175,080 milhões; taxa de participação = 108,555 / 175,080 ≈ 62,0%; nível de ocupação = 101,976 / 175,080 ≈ 58,2%.

**b) Resposta-modelo:** a taxa de desemprego é um termômetro do nível de atividade, com relação inversa. Quando a economia cresce, as empresas produzem mais, demandam mais trabalho e o desemprego cai; nas recessões, a produção cai, há demissões e o desemprego sobe. Essa é a parcela **cíclica** do desemprego, o desvio em relação à **taxa natural** (friccional + estrutural), que existe mesmo com a economia em equilíbrio. Uma taxa de cerca de 6% é baixa para o padrão brasileiro recente (na PNAD Contínua, chegou a cerca de 14% a 15% em 2020–2021) e sugere economia aquecida, operando perto ou acima do potencial, o que pode gerar pressão sobre salários e inflação. Ressalvas: o indicador exclui desalentados, não capta a subocupação por insuficiência de horas e pode ter respostas imprecisas; por isso deve ser lido junto com a taxa de participação, o nível de ocupação e a taxa de subutilização.

### Questão 5 — Multiplicador monetário

Reservas = R$ 100; sem reservas voluntárias; público deposita todo o dinheiro.

**a)** R = 10% → m = 1/0,10 = **10**. Oferta máxima de moeda = 10 × 100 = **R$ 1.000**.

**b)** R = 20% → m = 1/0,20 = **5**. Oferta máxima = 5 × 100 = **R$ 500**.

**Por que a oferta muda:** no sistema de reservas fracionárias, cada depósito permite empréstimos iguais à parte não retida, e esses empréstimos voltam como novos depósitos. Com alíquota de 20%, os bancos só podem emprestar 80% de cada depósito (antes, 90%): a cadeia de criação de moeda encolhe, e a mesma base de R$ 100 sustenta apenas R$ 500 em depósitos (antes, R$ 1.000). A oferta de moeda cai pela metade. É uma política **contracionista**: reduz a liquidez e o crédito, tende a elevar os juros e a desacelerar a atividade e a inflação. Vale citar que, sem as hipóteses do enunciado (reservas voluntárias, papel-moeda retido), o multiplicador efetivo seria menor que 1/R.

### Questão 6 — TQM e efeito Fisher

**a) Resposta-modelo:** a Teoria Quantitativa parte da identidade M × V = P × Y. Supondo a velocidade V estável e o produto real Y determinado por fatores reais (trabalho, capital, recursos e tecnologia, independentes da moeda no longo prazo), um aumento persistente de M só pode se refletir em P. Assim, o nível geral de preços sobe **na mesma proporção** do aumento da moeda, e o crescimento rápido e contínuo da moeda gera inflação alta e persistente: π ≈ %ΔM − %ΔY. A moeda é **neutra** no longo prazo (dicotomia clássica): afeta variáveis nominais, não as reais.

**b) Resposta-modelo:** pela equação de Fisher, i ≈ r + πe. No longo prazo, a taxa real r é determinada pela oferta e demanda de fundos para empréstimos (poupança e investimento) e, pela neutralidade da moeda, não é afetada pela inflação. Portanto, um aumento da inflação esperada eleva a **taxa nominal um para um** (os credores exigem compensação pela perda de poder de compra), enquanto a **taxa real permanece inalterada**. Exemplo: com r = 4% e πe subindo de 3% para 8%, i passa de cerca de 7% para cerca de 12%. Ressalva: no curto prazo, inflação não antecipada reduz a taxa real efetiva e redistribui renda dos credores para os devedores.
