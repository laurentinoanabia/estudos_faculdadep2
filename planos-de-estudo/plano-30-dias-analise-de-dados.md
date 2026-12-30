# Plano de Estudos de 30 Dias — Análise de Dados

16 de nov. de 2026

## A. Meu objetivo

Em 30 horas (1h por dia), o objetivo é sair do zero para conseguir responder uma pergunta econômica simples com dados: baixar uma série pública, limpar, resumir, consultar e mostrar o resultado em um dashboard. Não é dominar cinco ferramentas, e sim entender o que cada uma faz e como elas se encaixam.

**Ao final do dia 30, você deve conseguir:**

- Organizar, limpar e resumir uma base em Excel/Google Sheets com fórmulas, PROCX e tabela dinâmica.
- Escrever consultas SQL com SELECT, WHERE, ORDER BY, GROUP BY, agregações e um JOIN simples.
- Calcular e interpretar média, mediana, desvio padrão, variação percentual e correlação, sabendo que correlação não é causalidade.
- Ler e escrever um script curto de Python: variáveis, listas, dicionários, if, for, funções e um primeiro uso de pandas.
- Montar um dashboard inicial no Power BI com Power Query, um relacionamento entre tabelas e uma medida DAX.
- Publicar o miniprojeto "IPCA × Selic" no GitHub, com uma conclusão escrita por você.

**Expectativa realista.** Em 30 horas você terá familiaridade, não fluência. Excel e SQL devem sair com base usável; estatística, Python e Power BI ficam em nível introdutório. É exatamente para isso que servem os próximos 30 dias.

**Como cada sessão funciona:** 15 min de teoria · 35 min de prática · 10 min de registro em um "diário de aprendizado" (um Google Doc ou arquivo no GitHub com: o que aprendi, uma dúvida, um erro que cometi).

## B. Cronograma semanal

Mantive sua distribuição em quatro semanas, com três ajustes de ordem. Cada semana termina com um dia de revisão e teste, e o projeto final começa a ser preparado já na Semana 1, com a mesma base de dados (IPCA e Selic) reaproveitada em todas as ferramentas.

| Semana | Dias | Foco | Entrega da semana |
| --- | --- | --- | --- |
| 1 · Fundamentos e planilhas | 1–7 | O que é análise de dados; fórmulas, limpeza, PROCX, tabela dinâmica e gráficos; estatística descritiva na planilha | Planilha "IPCA × Selic" com dados do Banco Central, limpa e resumida |
| 2 · SQL | 8–14 | Bancos de dados; SELECT, WHERE, ORDER BY, GROUP BY, agregações, JOIN | 5 perguntas econômicas respondidas com consultas SQL |
| 3 · Estatística aplicada e Python | 15–22 | Dispersão, distribuição, correlação; lógica, variáveis, listas, dicionários, if, for, funções, primeiro pandas | Notebook no Colab que lê a base e calcula indicadores |
| 4 · Power BI e projeto | 23–30 | Power Query, relacionamentos, visuais, DAX básico; montagem e publicação do projeto | Dashboard + repositório no GitHub com README e conclusões |

**Os três ajustes e por quê:**

1. **Estatística começa na Semana 1, não na 3.** Média, mediana e desvio padrão são mais fáceis de entender calculando na planilha, onde você vê cada número. Na Semana 3 você aprofunda (distribuição e correlação) já com intuição. Isso também conversa com Estatística Econômica I, que você está cursando.
2. **A Semana 2 fica inteira para SQL.** SQL é a ferramenta mais cobrada em vagas de estágio e júnior de dados. Sete horas dão base real; menos que isso vira "já vi", não "sei fazer".
3. **Uma única base de dados atravessa o mês.** Você baixa IPCA e Selic no dia 2 e usa essa mesma base no Excel, no SQL, no Python e no Power BI. Assim você vê na prática o que cada ferramenta faz de diferente, e o projeto final já está meio pronto no dia 23.

**Uma vantagem que você já tem:** você já tem conta no GitHub, já usou o Google Colab em TPAE II (os notebooks das tasks 07 e da aula 08 estão no seu Drive) e já leu código Python na Task 05. Então a Semana 3 não parte do zero absoluto: ela organiza e consolida algo que você já viu em aula.

## C. Cronograma diário

Cada linha vale para uma sessão de 1h (15 min teoria · 35 min prática · 10 min registro). Os dias 7, 14, 22 e 30 são de revisão e teste. Se um dia atrasar, não pule: empurre a sequência e use o dia de revisão para recuperar.

**Semana 1 — Fundamentos e planilhas (Google Sheets ou Excel)**

| Dia | Conteúdo | O que vou aprender | Atividade prática | Resultado esperado |
| --- | --- | --- | --- | --- |
| 1 | O que é análise de dados | O ciclo pergunta → dados → limpeza → análise → comunicação; variáveis quantitativas e qualitativas; o que faz um analista de dados e de BI | Criar o diário de aprendizado e um repositório "estudos-dados" no seu GitHub. Escrever 3 perguntas econômicas que você gostaria de responder com dados | Diário criado; 3 perguntas escritas (ex.: "a Selic alta reduziu a inflação?") |
| 2 | Coleta de dados públicos | O que é uma série temporal; o SGS do Banco Central; formato CSV; por que o separador é ";" e o decimal é "," | Baixar 3 séries de jan/2015 em diante: IPCA mensal (SGS 433), IPCA 12 meses (13522) e Selic mensal anualizada (4189). Importar no Sheets, uma aba por série | Três abas com dados brutos e a fonte anotada |
| 3 | Organização e limpeza | Formato "uma linha por observação"; tipos de dado (data, número, texto); erros comuns de importação | Corrigir datas e números; criar colunas Ano e Mês com ANO() e MÊS(); conferir se não falta nenhum mês | Base limpa e conferida |
| 4 | Fórmulas essenciais | SOMA, MÉDIA, MÁXIMO, MÍNIMO, SE, CONT.SE, SOMASE; referência relativa × absoluta (`$A$1`) | Contar meses com IPCA acima de 0,5%; criar coluna "Selic acima de 10%?" com SE | Aba "indicadores" com 5 cálculos comentados |
| 5 | PROCX / PROCV | Cruzar tabelas por uma chave (a data); por que PROCX é mais seguro que PROCV | Trazer Selic e IPCA 12m para a mesma tabela; calcular o juro real aproximado (Selic − IPCA 12m) | Uma tabela única: data, IPCA, IPCA 12m, Selic, juro real |
| 6 | Tabela dinâmica, gráficos e estatística descritiva | Média, mediana (MED), desvio padrão (DESVPAD) e o que cada um diz; gráfico de linha para séries no tempo | Tabela dinâmica com média e desvio padrão do IPCA por ano; gráfico de linha IPCA 12m × Selic | Resumo anual + 1 gráfico com título, eixos e fonte |
| 7 | Revisão e teste da Semana 1 | Consolidar | Fazer o teste da seção G; refazer sem consultar a fórmula que mais travou | Planilha "IPCA × Selic v1" salva no Drive |

**Semana 2 — SQL**

| Dia | Conteúdo | O que vou aprender | Atividade prática | Resultado esperado |
| --- | --- | --- | --- | --- |
| 8 | Bancos de dados e SELECT | Tabela, linha, coluna, chave primária; por que empresas guardam dados em bancos e não em planilhas; SELECT e FROM | SQLBolt: Introduction + Lesson 1 | Consultas que escolhem colunas |
| 9 | Filtros com WHERE | Operadores =, <>, >, <, BETWEEN, IN, LIKE; AND e OR | SQLBolt: Lessons 2 e 3 | Exercícios das lições concluídos |
| 10 | Ordenação e limite | ORDER BY, LIMIT, DISTINCT | SQLBolt: Lesson 4 + Review (Simple SELECT) | Revisão feita sem olhar a solução |
| 11 | Agregações | COUNT, SUM, AVG, MIN, MAX; GROUP BY; HAVING (o "WHERE dos grupos") | SQLBolt: Lessons 10 e 11 | Entender a diferença entre WHERE e HAVING |
| 12 | SQL na sua base | Importar um CSV para um banco SQLite | Exportar a tabela do dia 5 como CSV e importar no SQLite Online. Responder: IPCA médio por ano; 5 maiores IPCAs mensais; meses com Selic acima de 13% | 3 consultas salvas em um arquivo .sql |
| 13 | JOIN | INNER JOIN e LEFT JOIN; JOIN é o PROCX do SQL | SQLBolt: Lessons 6 e 7. Depois, separar IPCA e Selic em duas tabelas e juntá-las pela data | Consulta com JOIN que recria sua tabela única |
| 14 | Revisão e teste da Semana 2 | Consolidar | Teste da seção G; subir o arquivo .sql para o GitHub com comentários em português | 5 perguntas econômicas respondidas em SQL |

**Semana 3 — Estatística aplicada e Python**

| Dia | Conteúdo | O que vou aprender | Atividade prática | Resultado esperado |
| --- | --- | --- | --- | --- |
| 15 | Distribuição dos dados | Histograma, quartis, assimetria, outliers; quando a mediana é melhor que a média | Histograma do IPCA mensal no Sheets; achar os meses "fora da curva" e pesquisar o que aconteceu (ex.: 2015, 2021–2022) | Gráfico + 3 linhas de interpretação econômica |
| 16 | Correlação | Coeficiente de Pearson (−1 a 1); dispersão; correlação não é causalidade; defasagem da política monetária | CORREL entre Selic e IPCA 12m no mesmo mês e com a Selic de 6 e 12 meses antes | Tabela com 3 correlações + parágrafo explicando os limites |
| 17 | Python 1: primeiros passos | O que é Python e o Colab; variáveis; tipos (int, float, str, bool); operações; print | Calcular o juro real pela fórmula de Fisher: (1 + Selic) / (1 + IPCA) − 1 | Primeiro notebook salvo |
| 18 | Python 2: listas e dicionários | Guardar muitos valores; acessar por posição e por chave | Lista com os 12 IPCAs mensais de 2025; dicionário {ano: IPCA anual} | Saber quando usar lista e quando usar dicionário |
| 19 | Python 3: if e for | Decisões e repetição | Percorrer a lista e classificar cada mês como "acima" ou "abaixo" de 0,5%; contar quantos | Laço que gera um pequeno relatório |
| 20 | Python 4: funções | Criar ferramentas reutilizáveis; parâmetros e return | Funções juro\_real(selic, ipca) e inflacao\_acumulada(lista) | Duas funções testadas com valores conhecidos |
| 21 | Introdução ao pandas | DataFrame; read\_csv com sep=";" e decimal=","; head, info, describe; filtro; groupby | Ler sua base limpa e recalcular a média anual do IPCA | Mesmo resultado do Excel e do SQL, agora em Python |
| 22 | Revisão e teste da Semana 3 | Consolidar | Teste da seção G; subir o notebook para o GitHub | Notebook comentado no repositório |

**Semana 4 — Power BI e projeto**

| Dia | Conteúdo | O que vou aprender | Atividade prática | Resultado esperado |
| --- | --- | --- | --- | --- |
| 23 | Introdução ao Power BI | O que é BI; Power BI Desktop × serviço; o fluxo obter → transformar → modelar → visualizar | Instalar o Power BI Desktop e importar sua base (CSV ou planilha) | Dados carregados no Power BI |
| 24 | Power Query | Etapas aplicadas; tipos de dado; criar colunas; por que a limpeza fica registrada e repetível | Refazer no Power Query a limpeza que você fez à mão no dia 3 | Consulta limpa com etapas nomeadas |
| 25 | Modelagem e relacionamentos | Tabela fato × dimensão; tabela calendário; relacionamento 1:N | Separar IPCA e Selic em duas tabelas e ligá-las a uma tabela Calendário | Modelo com 3 tabelas relacionadas |
| 26 | Visualização | Escolher o gráfico certo; cartões de KPI; segmentação (filtro) por ano | Gráfico de linha IPCA 12m × Selic; cartões com último IPCA, última Selic e juro real; filtro por ano | Primeira página do relatório |
| 27 | Introdução ao DAX | Medida × coluna calculada; AVERAGE, MAX, DIVIDE | Criar as medidas "IPCA médio", "Selic média" e "Juro real" | 3 medidas funcionando nos visuais |
| 28 | Projeto: análise | Transformar números em conclusões | Finalizar o dashboard e escrever 3 conclusões econômicas com uma limitação cada | Dashboard final + texto de conclusões |
| 29 | Projeto: publicação | Como um projeto de portfólio é apresentado | README no GitHub: pergunta, fontes, método, resultados, limitações, prints do dashboard; subir planilha, .sql, notebook e .pbix | Repositório público e organizado |
| 30 | Avaliação geral | Medir o que você realmente sabe | Teste final da seção G; autoavaliação de 1 a 5 em cada pilar | Prioridades dos próximos 30 dias definidas |

**Atenção à Semana 4.** O Power BI Desktop só roda no Windows. Se o seu computador for Mac, use um computador do laboratório da UFPB nesses dias. Se não der, faça a mesma sequência no Looker Studio (gratuito, no navegador). A lógica de BI é a mesma, mas Power BI aparece em mais vagas.

## D/E. Materiais e referências

Um recurso principal por semana, mais um de apoio. A regra para manter o foco: você só abre o material de apoio quando travar no principal.

### 1. Materiais pessoais que você já tem

Busquei no Google Drive e no Gmail conectados (o e-mail do iCloud não está conectado, então não foi verificado). Não encontrei apostilas ou certificados de Excel, SQL ou Power BI. Encontrei estes materiais úteis:

| Material | Onde está | Quando usar | Como usar |
| --- | --- | --- | --- |
| [Notebook task07](https://colab.research.google.com/drive/1ynA2_2wlLtdyukV33XNbk3lq4fOJ6Wct) e [notebook aula08](https://colab.research.google.com/drive/18C3bnaRlR8W2ammJR2kh1enHrrE6Pj0v) (TPAE II) | Drive, pasta da disciplina | Semana 3, dias 17 e 21 | Reabra e marque cada linha que você já consegue explicar. Ao fim da semana, deve entender quase todas |
| Task 05 — "Do indicador ao código" (TPAE II) | SIGAA | Semana 3 | Mostra que você já lê Python guiado; o objetivo agora é escrever sozinha |
| Listas de exercícios de Estatística Econômica I | SIGAA | Dias 6, 15 e 16 | Refaça 2 ou 3 exercícios de média, desvio padrão ou correlação na planilha, em vez de na calculadora |
| Cópia de Monitor 2026 (Sala de Ações) | Drive | Dias 4–6 (opcional) | Segunda base para treinar: retornos semanais por setor, Ibovespa e CDI. Bom para tabela dinâmica e gráfico de barras |
| Plano de dados E04 e o repositório TPAEII\_equipe01 | Drive e GitHub | Dia 29 | Você já documentou dados e usou GitHub em equipe. Use essa estrutura como modelo do README |
| Guia Braskem, planilha Balanço Vertical Klabin, doc "Análise de balanço" | Drive | Próximos 30 dias | Base para o segundo projeto: um dashboard de indicadores de empresas |

**Duas decisões de foco a partir do seu e-mail:**

- **Fundação Bradesco:** há um curso seu na Escola Virtual com prazo de conclusão em 20/11/2026 (a matrícula registrada é em Análise de Balanços). Se faltar pouco, termine fora da 1h de dados. Se faltar muito, deixe expirar: o certificado vale pouco perto do plano.
- **DIO:** os e-mails recentes são ofertas do plano pago e lives. Não compre nada nem entre em imersões nestes 30 dias. Tudo o que o plano precisa é gratuito.

### 2. Materiais externos gratuitos, por semana

| Semana | Principal | Apoio | Por que este |
| --- | --- | --- | --- |
| 1 | Sua própria base do Banco Central: [SGS](https://www3.bcb.gov.br/sgspub/), séries [4189 (Selic mensal)](https://dadosabertos.bcb.gov.br/dataset/4189-taxa-de-juros---selic-acumulada-no-mes-anualizada-base-252) e 433/13522 (IPCA) | [Fundação Bradesco — Excel na Prática](https://www.ev.org.br/) (16h, iniciante; use só os módulos do dia) | Aprender planilha com dado econômico real fixa mais do que com exemplo genérico |
| 2 | [SQLBolt](https://sqlbolt.com/lesson/introduction): lições 1–4, review, 6–7 e 10–11 | [SQLite Online](https://sqliteonline.com/) para rodar SQL na sua base | Exercícios interativos curtos, em inglês simples, sem instalar nada |
| 3 | [Kaggle Learn — Python](https://www.kaggle.com/learn/python) e [Pandas](https://www.kaggle.com/learn/pandas) | [Curso em Vídeo — Python Mundo 1](https://www.youtube.com/watch?v=S9uPNppGsGo&list=PLHz_AreHm4dlKP6QQCekuIPky1CiwmdI6) (só a aula do tema travado) e [Estatística Introdutória — OpenStax, cap. 2](<https://query.libretexts.org/Idioma_Portugues/Livro%3A_Estatisticas_introdutorias_(OpenStax)/02%3A_Estat%C3%ADsticas_descritivas>) | Kaggle é prático e direto; o Mundo 1 tem cerca de 40h, então não dá para fazer inteiro agora |
| 4 | Microsoft Learn: [Introdução à criação com o Power BI](https://learn.microsoft.com/pt-br/training/modules/get-started-with-power-bi/) e a trilha [Preparar dados para análise](https://learn.microsoft.com/pt-br/training/paths/prepare-data-power-bi/) | [Microsoft Learn para Power BI](https://learn.microsoft.com/pt-br/training/powerplatform/power-bi) | Material oficial, em português, alinhado à certificação PL-300 no futuro |

**Como baixar os dados do Banco Central sem complicação (dia 2).** Cole no navegador o endereço abaixo, trocando o número da série (433, 13522 ou 4189). Ele baixa um CSV. Séries diárias, como a Selic meta (432), só aceitam janelas de até 10 anos; por isso o plano usa a Selic mensal (4189).

```
https://api.bcb.gov.br/dados/serie/bcdata.sgs.433/dados?formato=csv&dataInicial=01/01/2015&dataFinal=31/10/2026
```

### 3. Para depois dos 30 dias

- **SQL:** [Kaggle — Intro to SQL](https://www.kaggle.com/learn/intro-to-sql) e SQLBolt 12–18.
- **Python:** [python-bcb](https://wilsonfreitas.github.io/python-bcb/sgs.html), que baixa séries do SGS direto no pandas; livro *Python for Data Analysis*, de Wes McKinney.
- **Estatística:** Bussab & Morettin, *Estatística Básica*, que conversa com sua disciplina.
- **Power BI:** trilhas de modelagem e DAX do Microsoft Learn; a certificação PL-300 só faz sentido depois de 2 ou 3 projetos.
- **Dados:** SIDRA/IBGE (Pesquisa Mensal de Comércio para consumo) e Ipeadata, já no segundo mês.

## F. Projeto de encerramento: "Inflação e juros no Brasil, 2015–2026"

O projeto responde a uma pergunta só: **como a Selic e a inflação se moveram juntas desde 2015, e quanto foi o juro real em cada fase?** Ele é montado aos poucos ao longo do mês, então os dias 28 e 29 servem para finalizar, não para começar.

**Dados (todos do Banco Central, séries do SGS):** IPCA mensal (433), IPCA acumulado em 12 meses (13522) e Selic acumulada no mês anualizada (4189), de jan/2015 até o último mês disponível. O consumo fica para a versão 2, nos próximos 30 dias, com a Pesquisa Mensal de Comércio do IBGE. Três séries de uma única fonte já bastam para um primeiro projeto bem feito.

**O que cada ferramenta entrega:**

| Ferramenta | Dias | Entrega no projeto |
| --- | --- | --- |
| Planilha | 2–6 | Base limpa, juro real e resumo por ano |
| SQL | 12–13 | 5 perguntas respondidas por consulta (ex.: em que anos o juro real passou de 6%?) |
| Estatística | 15–16 | Meses atípicos e correlação com defasagem, com interpretação |
| Python | 21 | Notebook que lê a base e reproduz os números |
| Power BI | 23–28 | Dashboard de uma página: linha IPCA 12m × Selic, cartões de KPI e filtro por ano |

**Perguntas que o projeto deve responder:**

1. Em quais períodos a inflação ficou acima de 6% em 12 meses, e como a Selic reagiu?
2. Quanto tempo depois do início de um ciclo de alta da Selic a inflação começou a cair?
3. Em quais anos o juro real foi mais alto e mais baixo?

**Limites que você deve escrever no README.** Correlação não prova que a Selic causou a queda da inflação: choques de oferta, câmbio e política fiscal também atuam. O juro real calculado é ex-post (com a inflação que já aconteceu), não o juro real esperado pelo mercado. Reconhecer isso é justamente o que diferencia uma economista de quem só sabe a ferramenta.

**Estrutura do README (dia 29):** título · pergunta · fontes com códigos das séries · ferramentas · passo a passo · 3 conclusões com números · limitações · próximos passos · prints do dashboard.

## G. Avaliação do progresso

Cada semana fecha com um teste curto, um exercício sem consulta e uma lista de habilidades. As respostas não estão aqui de propósito: me envie as suas e eu corrijo e explico os erros. A regra para avançar: pelo menos 3 de 4 respostas certas e o exercício feito sem olhar material. Se não atingir, repita o dia mais fraco antes de seguir.

### Semana 1 (dia 7)

**Teste:**

1. Uma série de IPCA mensal tem média de 0,45% e mediana de 0,38%. O que isso sugere sobre a distribuição?
2. Por que PROCX costuma ser mais seguro que PROCV?
3. Qual a diferença entre `A1` e `$A$1` ao arrastar uma fórmula?
4. Selic de 15% e IPCA de 5% em 12 meses: qual o juro real aproximado e qual o exato (Fisher)?

**Exercício sem consulta:** em uma aba nova, refaça a tabela dinâmica de IPCA médio por ano e o gráfico IPCA 12m × Selic.

- [ ] Importar um CSV com separador ";" e decimal "," sem erro
- [ ] Usar SE, CONT.SE e PROCX
- [ ] Montar tabela dinâmica e gráfico de linha com título e fonte
- [ ] Explicar média, mediana e desvio padrão com um exemplo econômico

### Semana 2 (dia 14)

**Teste:**

1. Em que ordem o banco executa FROM, WHERE, GROUP BY, HAVING, SELECT e ORDER BY?
2. Quando usar HAVING em vez de WHERE?
3. Um LEFT JOIN entre meses e Selic retorna valores vazios. O que isso significa?
4. Escreva uma consulta que mostre o IPCA médio por ano, do maior para o menor.

**Exercício sem consulta:** responda em SQL "quantos meses por ano o IPCA mensal passou de 0,5%?"

- [ ] Escrever SELECT com WHERE, ORDER BY e LIMIT
- [ ] Agrupar com GROUP BY e filtrar grupos com HAVING
- [ ] Juntar duas tabelas com INNER e LEFT JOIN
- [ ] Importar um CSV próprio e consultá-lo

### Semana 3 (dia 22)

**Teste:**

1. Uma correlação de −0,6 entre Selic de 12 meses antes e IPCA de hoje prova que juros altos derrubam a inflação? Por quê?
2. Qual a diferença entre lista e dicionário em Python? Dê um exemplo econômico de cada.
3. O que `df.describe()` mostra, e qual desses números você já calculou no Excel?
4. Por que usar `decimal=","` ao ler os CSVs do Banco Central?

**Exercício sem consulta:** escreva uma função que receba uma lista de IPCAs mensais e devolva a inflação acumulada.

- [ ] Interpretar histograma, quartis e outliers
- [ ] Calcular e interpretar correlação, inclusive com defasagem
- [ ] Usar variáveis, listas, dicionários, if, for e funções
- [ ] Ler um CSV no pandas e calcular uma média por grupo

### Semana 4 e avaliação final (dia 30)

**Teste:**

1. Qual a diferença entre medida e coluna calculada no DAX?
2. Para que serve uma tabela Calendário?
3. Por que fazer a limpeza no Power Query em vez de editar a planilha à mão?
4. Explique em 2 minutos, para um recrutador, o que seu projeto mostra e quais são seus limites.

**Exercício sem consulta:** recrie a medida "Juro real" e um cartão de KPI.

- [ ] Importar, limpar e relacionar tabelas no Power BI
- [ ] Criar 3 medidas DAX simples
- [ ] Publicar um repositório com README claro
- [ ] Explicar como Excel, SQL, Python e Power BI se complementam

**Autoavaliação final:** dê uma nota de 1 a 5 para cada pilar (planilha, SQL, estatística, Python, Power BI). O pilar com a menor nota define o foco do próximo mês.

### Os próximos 30 dias (proposta inicial)

A recomendação padrão é **aprofundar SQL e Python/pandas** e fazer o **segundo projeto**, porque essas são as habilidades mais cobradas em vagas de estágio em dados. Vou ajustar com base nas suas notas do dia 30.

1. **Dias 31–40 — SQL intermediário:** subconsultas, CASE WHEN, funções de data e Kaggle Intro to SQL.
2. **Dias 41–50 — pandas de verdade:** merge, groupby, datas e gráficos; baixar séries com python-bcb.
3. **Dias 51–60 — Projeto 2:** dashboard de indicadores financeiros de empresas (aproveitando Klabin e Braskem do Sala de Ações) ou versão 2 do projeto atual com dados de consumo do IBGE.

Em paralelo, sem tirar tempo do estudo: atualizar o LinkedIn com o projeto e começar a acompanhar vagas de estágio em dados e BI.
