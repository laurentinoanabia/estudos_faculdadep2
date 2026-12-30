# Guia de estudo – Projeto TPAE II (Equipe 01)

3 de dez. de 2026

Tudo aqui vem do relatório preliminar v2, do repositório e das tabelas da análise. Onde algo não está registrado, o guia avisa.

## 1. O projeto em 1 minuto

**Demanda:** o CORECON-PB apresentou uma lista de demandas; a nossa é um **glossário econômico de fácil entendimento** para quem busca informação sobre economia e finanças pessoais na internet. Contexto: endividamento alto das famílias e o programa "PB sem dívidas", que o Conselho apoia.

**Problema:** escolher quais termos e temas priorizar no glossário, e como explicá-los, sem depender só da intuição da equipe. Para isso precisávamos de um diagnóstico do público.

**O que fizemos:** um questionário no Google Forms com graduandos (29 perguntas, 5 blocos), respondido por **60 estudantes de 28/10 a 15/11/2026**, analisado em Python. Os resultados orientaram o site **Glossário da Economia** (122 verbetes).

**Pergunta:** quanto os estudantes de graduação sabem e aplicam de educação financeira (em especial reserva de emergência), e qual o contexto e o nível de conhecimento financeiro de suas famílias?

**Achado central:** eles **sabem** (escore médio 3,42 de 4; 90% definem reserva corretamente), mas **praticam pouco** (só 23,3% têm reserva de 3 meses ou mais; 15% planejam sempre os gastos). Saber não está associado a ter reserva; os hábitos (poupar, planejar) e a família, sim. Economia não acerta mais que os outros cursos.

**Consequência para o site:** priorizar conteúdo aplicado (dimensionar e guardar a reserva, custo das dívidas, orçamento) e os temas mais pedidos (investimentos, inflação e Selic).

**Frase-chave para provas orais:** tudo é **associação, não causa**. Amostra pequena e por conveniência, que não representa a população.

## 2. Origem e evolução do trabalho

O projeto mudou de rumo duas vezes antes de chegar ao formato atual. Saber contar essa história mostra que vocês entendem por que a pesquisa existe.

| Quando | O que aconteceu |
| --- | --- |
| Entrega 1 (09/09) | Prospecção de demandantes em reciclagem: Emlur (Recicla JP), Ascare-JP e Semear Sustentabilidade. Emlur foi a mais promissora. |
| Entrega 2 (21/09) | Escuta da demanda. Demandante definido: **CORECON-PB**. A memória da reunião não foi registrada no repositório. |
| Entrega 3 (01/10) | Problema e plano: educação financeira voluntária em **escolas** de João Pessoa (Censo Escolar, PISA etc.). |
| 22/10 | Mudança de rumo: a partir da lista de demandas do Conselho, o projeto vira um **glossário de termos da economia** para a população, em apoio ao "PB sem dívidas". O material das escolas ficou arquivado. |
| 27/10 | A equipe soma ao glossário uma **pesquisa com graduandos**, para decidir quais termos priorizar. |
| Entrega 4 (27/10) | Repositório no GitHub, plano de dados e questionário. |
| Entrega 5 (27/10 e 05/11) | Notebook de obtenção, limpeza e tratamento, testado com dados sintéticos, porque a coleta ainda estava aberta. |
| 28/10 a 15/11 | Coleta: 60 respostas. |
| 25/11 | Tratamento com os dados reais, análise (escore 0–4), site publicado no GitHub Pages e painel "Pesquisa". |
| Entrega 6 (26/11) | Relatório técnico preliminar (versão v2, arquivo E07\_equipe01\_preliminar). |
| 15/12 | Entrega final, com banca no CORECON-PB. |

**Autoria:** o trabalho surgiu da demanda do CORECON-PB, mas a pesquisa e o site são **de autoria da equipe, sem chancela do Conselho**. O formulário dizia "em parceria com o CORECON-PB"; o relatório registra esse fato como aconteceu.

**Equipe:** Ana Beatriz Laurentino, Arthur Almeida e Gabriel Pinheiro. Professor: Aléssio. Eixo do CORECON-PB na capa: "Paraíba sem dívidas".

## 3. Problema, pergunta, objetivos e hipóteses

**Problema:** um glossário longo demais perde o leitor, e um escrito só pela intuição da equipe pode explicar o que o público já sabe e esquecer o que ele precisa. Além disso, conhecer um conceito não significa aplicá-lo. Por isso era preciso medir **o que as pessoas sabem e o que fazem** antes de escolher os verbetes.

**Pergunta de pesquisa:** quanto os estudantes de graduação sabem e aplicam de educação financeira (em especial reserva de emergência), e qual o contexto e o nível de conhecimento financeiro de suas famílias?

**Objetivo geral:** diagnosticar conhecimentos e práticas de educação financeira de graduandos, com foco em reserva de emergência e no contexto familiar, para orientar a priorização dos conteúdos do Glossário da Economia.

**Objetivos específicos:**

1. Medir o acerto em conceitos básicos: reserva de emergência, inflação, juros compostos e diversificação.
2. Descrever práticas de orçamento, poupança, reserva e dívida.
3. Descrever o contexto financeiro da família, segundo o estudante, e sua associação com as práticas.
4. Identificar os temas e termos que os respondentes pedem para o glossário.

**Hipóteses de trabalho** (descritivas, sem pretensão causal) e o que aconteceu:

| Hipótese | Resultado |
| --- | --- |
| H1: a minoria tem reserva de emergência | Depende da definição. Confirmada para reserva completa (31,7%) e para 3 meses ou mais (23,3%); não para "alguma reserva" (73,3%). |
| H2: mais estudantes reconhecem o conceito do que o praticam | Compatível: 90% acertam a definição, 31,7% têm reserva completa. |
| H3: escore maior em Economia | Não confirmada: 3,44 contra 3,39 (p = 0,93). |
| H4: escore maior quando a família conversa sobre dinheiro | Não confirmada; a direção foi até a oposta (3,32 frequente, 3,39 às vezes, 3,75 nunca; p = 0,62). |

**Coerência:** problema (o que priorizar) → pergunta (saber × fazer × família) → objetivos (um por bloco do questionário) → resultado que vira decisão sobre o site.

## 4. Fundamentação teórica

A teoria tem três pernas, e cada uma justifica um bloco do questionário.

**1) Poupança por precaução (justifica a reserva, b1, b2, b7 e c2 a c4).** Poupar é trocar consumo de hoje por consumo futuro. Como a renda tem imprevistos (desemprego, doença) e o crédito de emergência é caro, há motivo para guardar dinheiro e evitar uma queda brusca do consumo. A **reserva de emergência** é a forma prática disso: dinheiro em aplicação de baixo risco e resgate rápido. Ela tem **custo de oportunidade** (rende menos), mas a alternativa, rotativo do cartão ou cheque especial, custa muito mais. Três saberes importam: o que é, quanto guardar e onde guardar (liquidez e risco).

**2) Letramento financeiro: saber × fazer (justifica b3, b4, b5 e o bloco C).**

- **Lusardi e Mitchell (2014):** letramento financeiro é uma forma de capital humano que influencia decisões de poupança, dívida e investimento. Criaram as "Big Three": juros compostos, inflação e diversificação. Usamos versões adaptadas (b3, b4, b5).
- **OCDE (OECD, 2022):** mede educação financeira em três dimensões, **conhecimento, comportamento e atitude**. Essa estrutura orientou o questionário e a decisão de analisar separadamente o que o estudante sabe e o que ele faz.

**3) Socialização financeira na família (justifica o bloco D).** Gudmunson e Danes (2011): hábitos com dinheiro são aprendidos em casa, pelo exemplo e pela conversa. **Andrade e Lucena (2018)**, na própria UFPB, aplicaram questionário a estudantes de cursos diferentes e acharam diferenças entre grupos, o que motivou comparar Economia com os demais cursos.

**Contexto (introdução):** Peic/CNC, outubro de 2026: 81,6% das famílias com dívidas, 29,3% com contas em atraso, 19,3% comprometendo mais da metade da renda. Lei nº 14.181/2021 (Lei do Superendividamento).

**As 7 referências do relatório v2:** Andrade e Lucena (2018); Brasil, Resolução CNS 510/2016; Brasil, Lei 14.181/2021; Gudmunson e Danes (2011); Lusardi e Mitchell (2014); OECD (2022); Rodrigues (2026), notícia da Paraíba Business sobre a Peic.

## 5. O questionário

**Como foi feito:** a equipe redigiu as perguntas (redação própria), seguindo a estrutura **conhecimento, comportamento e atitude** da OCDE e adaptando as Big Three de Lusardi e Mitchell. Rascunho em 27/10, publicado no Google Forms. São **29 perguntas fechadas, 8 páginas, todas obrigatórias, cerca de 8 minutos**, anônimo, com termo de consentimento na 1ª página.

| Bloco | O que mede | Perguntas |
| --- | --- | --- |
| A – Perfil | Quem respondeu | a1 curso, a2 período, a3 idade, a4 ocupação, a5 renda própria |
| B – Conhecimento | O que sabe | b1 definição de reserva, b2 quantos meses guardar, b7 onde guardar, b3 inflação, b4 juros compostos, b5 diversificação, b6 autoavaliação 1–5 |
| C – Prática | O que faz | c1 planeja gastos, c2 tem reserva, c3 quantos meses cobre, c4 onde guarda, c5 dívidas, c6 poupa todo mês |
| D – Família | Contexto em casa (relato do estudante) | d1 renda familiar, d2 conversam sobre dinheiro, d3 controlam orçamento, d4 têm reserva, d5 dívidas em atraso, d6 conhecimento da família 1–5, d7 onde teve contato com educação financeira |
| E – Glossário | O que o público quer | e1 temas (até 3), e3 termo prioritário, e2 usaria o glossário |

**Detalhes que costumam cair:**

- **Salto lógico:** c3 e c4 ficam numa página própria que só aparece para quem diz ter reserva (Sim ou Parcialmente). Por isso 16 pessoas não têm c3 e c4, por desenho.
- **"Não sei"** existe nas perguntas de conhecimento para mostrar onde falta informação; conta como erro.
- **"Prefiro não responder"** em renda e dívidas, por ética.
- **Gabaritos:** b1 = dinheiro de fácil acesso para imprevistos ou perda de renda; b3 = compra menos (rende 2%, preços sobem 5%); b4 = R$ 1.210 (R$ 1.000 a 10% ao mês por 2 meses; R$ 1.200 seria juros simples); b5 = risco maior; b7 = aplicação segura e de resgate rápido ("liquidez imediata" na versão 2).
- **b2 não tem gabarito:** as fontes oficiais consultadas não dão um número único de meses, então virou pergunta de opinião.

**Mudanças em relação ao rascunho:** entrou b7 (onde guardar); o termo (e3) deixou de ser texto livre e virou múltipla escolha com 7 termos, para evitar dado pessoal em resposta aberta; curso virou lista fechada mais "Outro".

**Mudança durante a coleta (importante):** entre 02/11 e 05/11 o formulário foi editado. Mudou o texto de a4, das alternativas a e c de b1 e das alternativas a, b e c de b7. **8 respostas são da versão 1 e 52 da versão 2.** Os distratores ficaram mais plausíveis e a opção certa de b7 ficou mais técnica. Por isso b7 saiu do escore principal.

**Lacuna:** os materiais não registram um pré-teste formal do questionário. 7 respostas chegaram antes de 01/11, mas o repositório marca "confirmar se foram pré-teste".

## 6. Público, coleta e ética

**Público-alvo da pesquisa:** estudantes de graduação maiores de 18 anos. Em 27/10 a equipe pensou só em Ciências Econômicas, mas o formulário aceitou outros cursos (Administração, Contábeis e "Outro"), o que permitiu comparar Economia com os demais. **Por que graduandos?** Público acessível no prazo da disciplina. O glossário, porém, é para a população em geral, e a equipe declara que graduandos não a representam.

**Unidade de análise:** o estudante; cada resposta é uma observação.

**Tipo de pesquisa:** descritiva e quantitativa, com dados primários (trilha B da disciplina), corte transversal.

**Amostragem:** por conveniência, não probabilística. Divulgação em turmas e canais de estudantes da UFPB, em João Pessoa. O formulário não pergunta a instituição. Não houve meta de respostas definida.

**Coleta:** Google Forms, de **28/10 a 15/11/2026**, **60 respostas**. Estava prevista de 01/11 a 20/11, mas a primeira chegou em 28/10 e não houve respostas depois de 15/11. **37 respostas (61,7%) vieram num só dia, 10/11**, o que sugere divulgação em turmas específicas. Base exportada em 25/11/2026.

**Funil:** 60 exportadas → 0 duplicadas → 0 sem consentimento → **60 na base analítica**. Nenhuma perda, porque todas as perguntas eram obrigatórias.

**Perfil:** 53,3% Economia (32) e 46,7% demais cursos (28); 91,7% do 1º ao 4º período; 80% têm 18 a 20 anos; 70% só estudam; renda familiar mais frequente acima de 6 salários mínimos (43,3%), e 21,7% preferiram não informar. Ou seja: **amostra jovem, de calouros, e metade de Economia**.

**Ética:** anônimo e voluntário, termo de consentimento, corte de 18 anos, sem nome, e-mail, CPF ou matrícula. Enquadrado como pesquisa de opinião com participantes não identificados (Resolução CNS 510/2016, art. 1º, parágrafo único, I). Respostas individuais ficam **fora do repositório** (LGPD); só tabelas agregadas são publicadas, e contagens menores que 5 aparecem como "<5".

## 7. Metodologia

**Tratamento dos dados, passo a passo (em Python, com pandas):**

1. Ler a exportação CSV do Google Forms **sem edição manual**.
2. Excluir envios duplicados e quem não consentiu (nenhum caso).
3. Traduzir o **texto** de cada opção para um **código** do livro de códigos (o Forms exporta o texto, não a letra). As caixas de seleção vêm separadas por ";", o que exigiu ajuste no tradutor.
4. Identificar a **versão do formulário** (v1 ou v2) pelo texto das opções; as duas redações levam ao mesmo código.
5. Recodificar curso em "Ciências Econômicas" e "demais cursos", descartando o texto livre de "Outro".
6. Descartar o carimbo de data e hora depois de identificar a versão.
7. Gerar só tabelas agregadas, com "<5" para contagens pequenas.

**Os indicadores:**

| Indicador | Como se calcula |
| --- | --- |
| **Escore de conhecimento (principal)** | Acertos em b1, b3, b4 e b5, de **0 a 4**. "Não sei" conta como erro. |
| Big Three | Acertos em b3, b4 e b5, de 0 a 3. Comparável a Lusardi e Mitchell. |
| Nota de 0 a 6 (só sensibilidade) | Escore + b2 ("3 a 6 meses") + b7 (opção c). |
| Taxa de reserva | Quem tem reserva ÷ total (Sim; ou Sim + Parcial). |
| Reserva adequada | Reserva de 3 meses ou mais ÷ total. |
| Planejamento | Planeja sempre ÷ total. |
| Dívida | Tem ao menos uma dívida ÷ total. |
| Família × estudante | % com reserva por situação da família; razão de chances. |
| Demanda do glossário | % que escolhe cada tema ou termo. |

**Por que 0–4 e não 0–6?** Decisão da equipe em 25/11. **b2** saiu porque não há gabarito oficial para quantos meses guardar. **b7** saiu porque a redação mudou no meio da coleta, então 8 pessoas responderam uma pergunta diferente das outras 52. A nota de 0–6 (que a equipe tinha usado nos slides e documentos do Drive) virou só análise de sensibilidade.

**Testes estatísticos:**

- **Fisher (teste exato):** compara proporções entre grupos. Usado porque a amostra é pequena.
- **Mann-Whitney:** compara escores entre dois grupos (Economia × demais). Não paramétrico, porque o escore é discreto e concentrado no topo.
- **Kruskal-Wallis:** o mesmo para três grupos (família conversa: nunca, às vezes, frequentemente).
- **Correlação de Spearman:** associação entre variáveis ordinais (escore × reserva, hábitos × reserva).

Com n = 60 e muitos testes, os **valores-p são exploratórios e sem correção para comparações múltiplas**. Economia foi comparada com "demais cursos" juntos porque cada outro curso tinha poucos respondentes.

## 8. Notebook e códigos

Tudo roda em **Python** (pandas, matplotlib, scipy), versionado no GitHub (github.com/laurentinoanabia/TPAEII\_equipe01). A ideia central é **reprodutibilidade**: qualquer pessoa com a exportação do Forms roda os scripts e chega aos mesmos números.

**A ordem do fluxo:** exportação do Forms → tradutor 02a → notebook 03 (limpeza) → script 04 (análise) → tabelas e figuras → relatório e painel do site.

| Arquivo | O que faz |
| --- | --- |
| `notebooks/02a_formulario_google.py` | **Tradutor.** Converte o texto de cada opção do Forms em código (ex.: "b) Dinheiro guardado..." vira `b`). Reconhece as duas versões do formulário e o separador ";". Rótulo desconhecido vira `__desconhecido__`, e o texto livre de "Outro" nunca é guardado. |
| `notebooks/02_tratamento_questionario.py` | Funções de agregação usadas pelo notebook 03. |
| `notebooks/03_obtencao_limpeza_tratamento.ipynb` | **O notebook da Entrega 5** (Jupyter, 7 seções). Lê os dados originais e confere o hash sha256 (prova de que não foram editados), faz as etapas Q0 a Q8 (traduzir, duplicados, consentimento, tirar identificação, validar códigos, consistência lógica, ausências, escore, tabelas), roda os testes de integridade e exporta. Também trata o glossário do site. |
| `notebooks/04_analise_e06.py` (no Drive: `analise_e06.py`) | **Análise da Entrega 6.** Marca a versão do formulário, calcula escore 0–4, Big Three e nota 0–6, roda Fisher, Mann-Whitney, Kruskal-Wallis e Spearman e grava as tabelas T1 a T11 e as figuras 1 a 5. |
| `gerar_docx.py` | Gera o documento de apoio "E06 – Dados e resultados preliminares" (.docx) a partir da análise. |
| `gerar_relatorio.py` e `gerar_relatorio_v2.py` | Montam o relatório em Word já na formatação exigida (Times 12, 1,15, margens 2,5 cm, títulos acima e fontes abaixo) com as tabelas e figuras. A **v2** é a versão atual, com fundamentação enxuta e 7 referências. |
| `scripts/montar_painel_pesquisa.py` | Transforma as tabelas agregadas no `pesquisa.json` que alimenta a página "Pesquisa" do site. |
| `notebooks/01_validar_glossario.py` | Valida o glossário (campos obrigatórios, termos duplicados, links quebrados). |

**Na Entrega 5, sem dados reais ainda:** o notebook foi testado com uma **base sintética com defeitos plantados** (duplicados, sem consentimento, códigos inválidos, respostas inconsistentes) para provar que as regras de limpeza funcionavam.

**Com os dados reais (25/11):** 60 → 60 linhas, 0 códigos inválidos e **todos os testes de integridade OK**. Exemplos de testes: funil fecha (60 − 0 − 0 = 60), escore entre 0 e 4, ninguém sem reserva respondeu c3/c4, "nenhuma dívida" não aparece junto de outra dívida, ida e volta código → texto → código devolve a mesma tabela.

**Saídas:** tabelas T1 (funil) a T11 (hipóteses) em CSV e figuras: Fig. 1 acerto por item, Fig. 2 conceito × prática, Fig. 3 reserva da família × do estudante, Fig. 4 temas do glossário, Fig. 5 distribuição do escore.

**Histórico honesto:** a primeira análise da equipe (slides e documentos no Drive) foi feita fora do repositório e usava a nota de 0 a 6. A análise reprodutível do repositório reproduz aqueles números e adota 0 a 4 como principal.

## 9. Resultados: os números que você precisa saber

São quatro achados, na ordem do relatório.

**Achado 1. Os conceitos básicos são conhecidos; as lacunas estão nos juros compostos e na aplicação da reserva.**

| Item | Acerto |
| --- | --- |
| b1 Definição de reserva | 90,0% |
| b5 Diversificação | 90,0% |
| b3 Inflação | 86,7% |
| b4 Juros compostos | **75,0%** (menor) |
| b7 Onde guardar a reserva (fora do escore) | **70,0%** |

- Escore médio **3,42 de 4**; **63,3%** acertam os quatro.
- Em juros compostos, **21,7% marcaram R$ 1.200**, o valor de juros simples.
- Em b7, 16,7% escolheram investimento de longo prazo sem resgate.
- b2 (quantos meses): 45,0% dizem 3 a 6 meses e 48,3% mais de 6 meses.
- Para o site: explicar o que é reserva rende menos do que explicar quanto guardar, onde guardar e como os juros se acumulam numa dívida.

**Achado 2. Saber o que é reserva não acompanha tê-la.**

- 90% definem reserva, mas só **31,7%** têm reserva completa, 41,7% parcial e 26,7% nenhuma.
- **23,3%** têm reserva de 3 meses ou mais; **15%** planejam sempre os gastos; 53,3% poupam todo mês.
- Entre os 44 com alguma reserva: 68,2% cobrem menos de 3 meses; 63,6% usam renda fixa.
- Dívidas: **25%** no cartão de crédito; 31,7% têm ao menos uma dívida.
- Conhecimento não diferencia quem tem reserva: entre quem acerta tudo, 26,3% não têm reserva; entre os demais, 27,3%. Spearman escore × reserva **ρ = 0,01 (p = 0,913)**.
- Os hábitos andam juntos: poupar todo mês × reserva **ρ = 0,45 (p < 0,001)**; planejar × reserva **ρ = 0,38 (p = 0,003)**.
- Para o site: precisa de ferramentas de prática (orçamento, metas, simulação de dívida), não só definições. Não dá para dizer que planejar **causa** reserva: pode haver causa comum, como ter renda para poupar.

**Achado 3. Quem tem família com reserva relata ter reserva com mais frequência.**

- Segundo os estudantes: 70% das famílias controlam o orçamento, 65% têm reserva, mas 23,3% não sabem se a família tem reserva e 23,3% não sabem se ela tem dívidas em atraso.
- Família com reserva: **84,6%** dos estudantes têm alguma reserva. Família sem reserva ou "não sei": **52,4%**. Fisher **p = 0,013**, **razão de chances 5,0**.
- Família conversa sobre dinheiro com frequência: 84,2% poupam todo mês, contra 39,4% quando conversa às vezes (p = 0,002).
- **H4 não se confirma:** conversar em casa não está associado a escore maior (p = 0,616). A família se associa à **prática**, não ao **conhecimento**.

**Achado 4. Cursar Economia não está associado a mais acertos; há demanda por investimentos e orçamento.**

| Indicador | Economia (32) | Demais (28) | p |
| --- | --- | --- | --- |
| Escore 0–4 | 3,44 | 3,39 | 0,931 |
| Big Three 0–3 | 2,50 | 2,54 | 0,706 |
| Nota 0–6 | 4,81 | 4,29 | 0,144 |
| Autoavaliação 1–5 | 3,47 | 2,75 | **0,002** |
| Acerta onde guardar (b7) | 90,6% | 46,4% | **< 0,001** |
| Tem alguma dívida | 43,8% | 17,9% | 0,051 |

- Economia **se avalia melhor** e acerta mais onde guardar a reserva, mas não acerta mais os conceitos. Tem mais dívida, mas 7 dos 8 respondentes com 27 anos ou mais são de Economia, o que pode explicar parte disso.
- Glossário: **63,3%** usariam e 30% talvez. Internet e redes sociais são a fonte de contato mais citada (78,3%).
- Temas mais pedidos: **investimentos 66,7%**, inflação e Selic 41,7%, reserva e impostos 33,3% cada. Termo mais pedido: **orçamento pessoal 26,7%**, depois diversificação 21,7%.

**Lacuna:** a pergunta d6 (conhecimento da família de 1 a 5) foi tabulada, mas não aparece discutida no relatório v2.

## 10. Limitações, conclusões e próximos passos

**Conclusão (resposta à pergunta, para esta amostra):** os respondentes conhecem bem os conceitos básicos (escore 3,42 de 4), mas praticam menos (23,3% com reserva de 3 meses ou mais; 15% planejam sempre). As lacunas de conhecimento estão em juros compostos e em onde guardar a reserva. O contexto familiar relatado está associado às **práticas** do estudante, não ao seu **conhecimento**. Para o glossário: prioridade para conteúdo aplicado (dimensionar e guardar a reserva, custo das dívidas, orçamento) e para os temas mais pedidos (investimentos, inflação e Selic).

**Limitações (saiba listar):**

1. Amostra pequena (60) e por conveniência, concentrada em calouros e em Economia. Não representa os graduandos da UFPB nem a população paraibana, que é o público do glossário.
2. Formulário alterado durante a coleta (8 respostas v1, 52 v2).
3. Respostas autodeclaradas, sujeitas a viés de desejabilidade social.
4. Dados da família são o relato do estudante, não medidos com a família.
5. Efeito teto do escore: a maioria acerta tudo, o que reduz a capacidade de diferenciar grupos.
6. Corte transversal: um retrato num momento, que não permite inferir causa.
7. 61,7% das respostas num só dia, o que sugere concentração em poucas turmas.
8. Intenção de usar o glossário é declarada e tende a superestimar o uso real.
9. Muitos testes sem correção para comparações múltiplas: valores-p exploratórios.

**Próximos passos até 15/12 (do relatório):**

- Revisar o painel da página "Pesquisa" do site com os números finais.
- Validar com o professor o enquadramento ético e a forma de citar a demanda do CORECON-PB.
- Avaliar uma regressão logística da reserva do estudante com renda familiar, curso e idade, como análise exploratória.
- (Ideia para o futuro) uma segunda aplicação com versão única do formulário e mais respondentes fora de Economia. Atenção: a Ana tirou essa frase da versão editada no Drive, então confirme se ela ainda vale.

**Outras pendências registradas:** a revisão dos verbetes do site pela equipe (todos aparecem como "Em revisão") e o acesso do professor ao repositório.

## 11. O site: Glossário da Economia

**Endereço:** [laurentinoanabia.github.io/TPAEII\_equipe01](https://laurentinoanabia.github.io/TPAEII_equipe01/) (GitHub Pages; cada mudança na branch main atualiza o site).

**O que é:** a solução digital que responde à demanda do CORECON-PB. Uma plataforma de educação econômica e financeira em **linguagem simples**, para a população em geral, com acessibilidade (controle de tamanho da letra). É de autoria da equipe, **sem chancela nem identidade visual do Conselho**.

**O que tem:**

- **Glossário A–Z com 122 verbetes**, todos com fonte (oficial ou legal).
- **Enciclopédia** em níveis, do básico ao avançado.
- **10 simuladores**, como juros compostos, juros reais, inflação, Selic, investimentos, câmbio e calculadora de dívida.
- **9 trilhas** de aprendizagem, incluindo "Dívidas sob controle".
- **Quiz** (77 perguntas no arquivo do site).
- Página **"Pesquisa"**, com um painel dos resultados do questionário, só em percentuais (a equipe decidiu não mostrar o n nem contagens no site).
- Página **"Sobre"**, com a seção "A pesquisa" e a explicação da autoria.

**Como a pesquisa mudou o site (ligação pesquisa → produto):**

- O glossário passou de **6 para 122 verbetes**.
- Entraram verbetes que faltavam e que o questionário apontou: **investimentos, diversificação, juros compostos, renda fixa**.
- A versão inicial tinha 27 verbetes de investimentos contra 6 de dívidas e planejamento. A equipe criou 11 verbetes de dívidas e orçamento (superendividamento, renegociação, cheque especial, juros de mora, Registrato, Cadastro Positivo, consignado, comprometimento de renda, despesas fixas e variáveis, poupança, educação financeira), o verbete "Dívida barata e dívida cara" e a trilha "Dívidas sob controle".
- Por que internet: 78,3% dos respondentes tiveram contato com educação financeira pela internet e redes sociais.

**Como foi feito:** HTML em página única, que lê os dados de arquivos JSON (`data/glossario.json`, `trilhas.json`, `quiz.json`, `pesquisa.json`). Foi desenvolvido com apoio de IA a partir de prompts da equipe; há também uma versão em arquivo único que abre sem servidor.

**Pendência honesta:** nenhum verbete foi marcado como revisado pela equipe ainda.

## 12. Perguntas prováveis e respostas curtas

**Qual foi a demanda do CORECON-PB?** Um glossário econômico de fácil entendimento para quem busca informação sobre economia e finanças na internet, no contexto do "PB sem dívidas".

**Por que fazer uma pesquisa se a demanda era um glossário?** Para decidir com dados quais termos priorizar e como explicá-los, em vez de usar só a intuição da equipe, medindo o que o público sabe e o que faz.

**Qual é a pergunta de pesquisa?** Quanto os graduandos sabem e aplicam de educação financeira, em especial reserva de emergência, e qual o contexto e o conhecimento financeiro de suas famílias.

**Por que reserva de emergência?** É a forma prática da poupança por precaução e a principal proteção contra o crédito caro, ligada ao endividamento que o "PB sem dívidas" combate.

**Qual a base teórica?** Poupança por precaução; letramento financeiro de Lusardi e Mitchell (2014), com as Big Three; as três dimensões da OCDE (2022); e socialização financeira na família, de Gudmunson e Danes (2011).

**Como as perguntas foram escolhidas?** Pela estrutura conhecimento, comportamento e atitude da OCDE. Big Three adaptadas para inflação, juros e diversificação; perguntas próprias sobre reserva; um bloco de família pela teoria da socialização; e um bloco sobre o glossário para ouvir o público.

**Por que não é representativa?** Amostra por conveniência, 60 pessoas, maioria calouros e metade de Economia, 37 respostas num só dia. Os resultados descrevem quem respondeu.

**Por que o escore é de 0 a 4 e não 0 a 6?** b2 não tem gabarito oficial (quantos meses guardar) e b7 mudou de texto no meio da coleta. A nota 0–6 ficou como sensibilidade, e as conclusões não mudam.

**O que aconteceu com o formulário durante a coleta?** Foi editado entre 02/11 e 05/11: 8 respostas na versão 1 e 52 na versão 2. O script identifica a versão pelo texto e as duas levam ao mesmo código.

**Como garantiram a reprodutibilidade?** Scripts em Python no GitHub, leitura da exportação sem edição manual, hash do arquivo original, testes de integridade e livro de códigos. Quem rodar os scripts chega aos mesmos números.

**Para que serviu a base sintética?** Na Entrega 5 a coleta não tinha terminado. Ela tinha defeitos plantados para testar se as regras de limpeza funcionavam.

**Qual o principal resultado?** Sabem, mas não praticam: 90% definem reserva, mas só 23,3% têm reserva de 3 meses ou mais e 15% planejam sempre.

**Conhecimento está associado a ter reserva?** Não nesta amostra: Spearman ρ = 0,01 (p = 0,913). Os hábitos de poupar e planejar, sim.

**Economia sabe mais?** Não: escore 3,44 contra 3,39 (p = 0,93). Economia se autoavalia melhor (3,47 contra 2,75) e acerta mais onde guardar a reserva.

**E a família?** Família com reserva: 84,6% dos estudantes têm reserva, contra 52,4% (p = 0,013; razão de chances 5,0). Mas a família não se associa ao conhecimento (H4 rejeitada).

**Isso prova que a família causa o hábito?** Não. É associação: pode haver causa comum (renda, transferências) e os dois dados vêm do mesmo informante, num só momento.

**Qual o erro mais comum?** Juros compostos: 21,7% marcaram R$ 1.200, o resultado de juros simples. O certo é R$ 1.210.

**O que o público quer no glossário?** Investimentos (66,7%), inflação e Selic (41,7%), reserva e impostos (33,3%). Termo mais pedido: orçamento pessoal (26,7%). 63,3% usariam o glossário.

**Como a pesquisa mudou o site?** De 6 para 122 verbetes com fonte; entraram investimentos, diversificação, juros compostos e renda fixa; trilha de dívidas; simuladores para a prática; painel com os resultados.

**O site é do CORECON-PB?** Não. Nasceu da demanda do Conselho, mas é de autoria da equipe, sem chancela nem identidade visual dele.

**Quais testes usaram e por quê?** Fisher para proporções (amostra pequena), Mann-Whitney e Kruskal-Wallis para escores (não paramétricos) e Spearman para associação. Tudo exploratório.

**E a ética?** Anônimo, voluntário, consentimento, só maiores de 18, sem dados identificadores, "prefiro não responder" em renda e dívidas, só dados agregados publicados, Resolução CNS 510/2016 e LGPD.

**E se perguntarem como usamos IA?** O relatório declara o uso do Claude (Anthropic) em organizar o repositório, escrever e revisar o código, desenvolver o site e redigir o relatório, com as decisões metodológicas tomadas pela equipe e a responsabilidade do conteúdo sendo da equipe.

**O que falta até 15/12?** Revisar o painel do site, validar com o professor a ética e a citação do CORECON-PB, e avaliar uma regressão logística exploratória da reserva.
