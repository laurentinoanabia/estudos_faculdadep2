# Plano de férias: SQL e Power BI

12 de dez. de 2026

Em 7 semanas de 1 hora por dia, você termina as férias escrevendo SQL intermediário sem consulta e com um painel de Power BI sobre juros, inflação e Tesouro Direto, feito com dados públicos do Banco Central, do IBGE e do Tesouro. O plano começa em 21 de dez. de 2026, depois das provas e da banca do CORECON, e vai até 6 de fev. de 2027, com uma semana de reserva depois. Assumi que as aulas voltam em fevereiro; se voltarem antes, a semana 7 pode ser feita pela metade.

## Metas para o fim das férias

1. **SQL sem consulta:** escrever JOIN, GROUP BY com HAVING, CASE, CTE e funções de janela (LAG, RANK, média móvel). Prova: teste final da semana 4 com pelo menos 80% de acerto.
2. **Banco próprio:** um arquivo SQLite com 4 tabelas de dados reais e um `consultas.sql` com cerca de 25 consultas, cada uma com um comentário dizendo que pergunta econômica responde.
3. **Painel no Power BI:** 3 páginas (Juros e inflação, Tesouro Direto, Inflação por grupo), modelo estrela, tabela calendário e pelo menos 6 medidas DAX, 2 delas de inteligência de tempo.
4. **Portfólio:** um README do projeto com perguntas, fontes, prints e conclusões, e um rascunho de texto para o LinkedIn.

## Por que SQL antes do Power BI

O Power BI usa por baixo as mesmas ideias do SQL: chaves, relacionamentos, agregação e filtros. Quem já entende JOIN e GROUP BY monta o modelo estrela e escreve DAX bem mais rápido, porque um CALCULATE é, no fundo, um filtro em cima de uma agregação. Você também chega ao Power BI com as tabelas já limpas pelo SQL e gasta as horas no painel, não em faxina de dados.

Minha recomendação: deixe o curso de Python da DIO em pausa nessas 7 semanas, ou só para o fim de semana. Duas linguagens novas dividindo a mesma hora diária atrasam as duas.

## Como é cada sessão de 1 hora

- **10 min:** refazer de memória a consulta ou medida principal do dia anterior.
- **35 min:** o conteúdo do dia, com o recurso indicado.
- **15 min:** o exercício com dado real e 3 linhas no diário: o que aprendi, onde errei, uma dúvida.

São 6 sessões por semana, de segunda a sábado, e o domingo é livre. O sábado é sempre a avaliação da semana. Para avançar, cumpra pelo menos 80% dos critérios; se não der, use a segunda seguinte para refazer o que falhou. Nos feriados de 25/12 e 01/01, descanse e passe a sessão para o domingo.

## Os dados do projeto

| Tabela | Fonte | O que tem | Como baixar |
| --- | --- | --- | --- |
| `ipca_mensal` | Banco Central, SGS série 433 | IPCA, variação % no mês | `https://api.bcb.gov.br/dados/serie/bcdata.sgs.433/dados?formato=csv&dataInicial=01/01/2017&dataFinal=31/12/2026` |
| `selic_meta` | Banco Central, SGS série 432 | Meta da Selic definida pelo Copom, por dia | Mesma API com 432. Cada pedido aceita no máximo 10 anos |
| `ipca_grupos` | IBGE, SIDRA tabela 7060 | Índice geral e os 9 grupos: variação no mês (variável 63), acumulado em 12 meses (2265) e peso (66) | No SIDRA, marque períodos, grupos e variáveis e baixe em CSV |
| `tesouro_taxas` | Tesouro Transparente, "Taxas dos Títulos Ofertados pelo Tesouro Direto" | Taxa e preço unitário (PU) de compra e venda de cada título, por dia, desde dez/2004 | CSV no conjunto de dados; os metadados estão nas fontes |
| `dim_calendario` | Você cria na semana 4 | Uma linha por mês, com ano, trimestre e nome do mês | Consulta SQL |

Os arquivos chegam "sujos" de propósito. O Tesouro usa datas DD/MM/AAAA e números como 1.234,56, e o SGS costuma vir com ponto e vírgula e vírgula decimal. Limpar isso no SQL faz parte do treino.

## Ferramentas

- **SQL:** o SQLite browser da ExtendsClass roda no navegador, sem instalar nada. Ele cria o banco, importa CSV, roda consultas e salva o arquivo .db pelo menu Database file > Save DB file. Salve o .db no Drive ao fim de cada sessão e não conte com o navegador guardando o trabalho. Se alguma função de janela der erro ali, o plano B é o Google Colab com o `sqlite3` do Python.
- **Power BI Desktop:** é gratuito, mas só roda em Windows 10 ou mais novo, não em macOS. Se na semana 5 você estiver usando um Mac, me avise que eu adapto as semanas 5 a 7.

## Teste diagnóstico (dia 1)

O plano de 30 dias de novembro já passava por SELECT, JOIN e CTE. Como não sei até onde você chegou, o dia 1 mede isso. Faça em 20 minutos, sem consulta, na tabela `ipca_mensal` (data, valor).

1. Os 10 maiores IPCAs mensais, do maior para o menor.
2. Os meses com deflação (valor menor que 0) desde 2017.
3. O IPCA médio por ano.
4. Os anos em que a média mensal passou de 0,4% (HAVING).
5. Quantos meses de deflação houve em cada ano.
6. Classificar cada mês em "alta" (0,5 ou mais), "moderada" (de 0 a 0,5) e "deflação" (abaixo de 0) com CASE e contar os meses de cada classe.
7. O mês de maior IPCA de cada ano.
8. Em uma frase: qual a diferença entre WHERE e HAVING?
9. Em uma frase: qual a diferença entre INNER JOIN e LEFT JOIN?
10. Uma CTE com as médias anuais que liste os anos acima da média da série toda.

Com 8 acertos ou mais, faça só o exercício com dado real dos dias 3 e 4 da semana 1 e use o tempo que sobrar para adiantar a leitura do tutorial de funções de janela. Com 7 ou menos, siga a semana 1 inteira.

## Cronograma

### Semana 1 (21 a 26/12): base e revisão de SQL

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Diagnóstico | Abrir o SQLite browser, baixar o IPCA (SGS 433) de 2017 a 2026, importar e fazer o teste diagnóstico | Nota do teste anotada no diário |
| 2 | Limpar na importação | Converter datas DD/MM/AAAA em AAAA-MM-DD com `substr`, trocar vírgula por ponto com `REPLACE` e criar a tabela limpa com `CREATE TABLE ... AS SELECT`. Repetir com a Selic meta (SGS 432) | `ipca_mensal` e `selic_meta` com datas ordenáveis e números de verdade |
| 3 | Filtros e ordenação | SQLBolt, lições 1 a 4. Meses de deflação; dias com Selic meta acima de 13%; o menor valor da meta e as datas em que vigorou | 4 consultas comentadas |
| 4 | Agregações | SQLBolt, lições 10 a 12. Selic meta média por ano; IPCA somado por ano; anos com IPCA mensal médio acima de 0,4% | Resultados conferidos com uma conta rápida na planilha |
| 5 | CASE (domingo, 27/12) | Classificar cada dia em juros altos (10% ou mais), intermediários (6% a 10%) e baixos (abaixo de 6%) e contar os dias de cada regime por ano | Tabela de regimes por ano |
| 6 | Avaliação 1 | Refazer sem consulta as questões 1, 3, 4, 6 e 8 do diagnóstico | 80% ou mais |

### Semana 2 (28/12 a 02/01): JOIN entre dados de frequências diferentes

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Chave e granularidade | Entender por que não dá para juntar uma série diária com uma mensal direto. Criar `selic_mensal` com a meta do último dia de cada mês (MAX da data por mês numa subconsulta e um JOIN) | Uma linha por mês |
| 2 | INNER e LEFT JOIN | SQLBolt, lições 6 a 8. Juntar `ipca_mensal` e `selic_mensal` por mês; contar as linhas sem par no LEFT JOIN e explicar por quê | IPCA e Selic lado a lado |
| 3 | Dados do Tesouro | Baixar o CSV do Tesouro Transparente, importar, converter datas e números como 1.234,56 (dois REPLACE em sequência) e manter de 2017 em diante | `tesouro_taxas` limpa |
| 4 | JOIN com o Tesouro | Taxa média mensal de compra do Tesouro Prefixado e do Tesouro IPCA+, por vencimento, ao lado da `selic_mensal`. Em que meses a taxa do Prefixado ficou acima da Selic meta? Anote uma hipótese para o porquê | Consulta com 3 colunas por mês e uma hipótese escrita |
| 5 | Inflação por grupo (domingo, 03/01) | Baixar do SIDRA 7060 a variação mensal (63) e o peso (66) do índice geral e dos 9 grupos, de 2020 a 2026, e importar em formato longo: mês, grupo, variável, valor | `ipca_grupos` carregada |
| 6 | Avaliação 2 | Sem consulta: montar a `selic_mensal`; JOIN de IPCA e Selic de 2025; INNER e LEFT em uma frase; taxa média anual do Tesouro IPCA+ por vencimento | 80% ou mais |

### Semana 3 (04 a 09/01): CTE e funções de janela

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Subconsulta e CTE | `WITH resumo_anual` (IPCA somado e Selic média por ano) e os anos acima da média da série | CTE funcionando |
| 2 | OVER e PARTITION BY | Tutorial de funções de janela: "Intro" e "SUM, COUNT, AVG". Média anual do IPCA ao lado de cada mês e a diferença de cada mês para a média do seu ano | Colunas novas sem GROUP BY |
| 3 | LAG e LEAD | Tutorial: "LAG and LEAD". Na `selic_meta` diária, as datas em que a meta mudou (valor diferente do LAG), o tamanho de cada mudança e quantas altas e cortes houve por ano | Lista das decisões do Copom que mudaram a meta |
| 4 | Janela móvel | Soma do IPCA dos últimos 12 meses com `ROWS BETWEEN 11 PRECEDING AND CURRENT ROW`; comparar com o acumulado oficial (SIDRA, variável 2265) e explicar a diferença | Diferença explicada em 2 frases (pista: juros compostos) |
| 5 | RANK e ROW\_NUMBER | Tutorial: "ROW\_NUMBER" e "RANK". O grupo com maior contribuição no IPCA de cada mês (variação × peso ÷ 100) e o último PU de cada mês de cada título | 2 consultas com ranking |
| 6 | Avaliação 3 | Sem consulta: uma consulta com LAG, uma média móvel, um RANK por partição e uma CTE | 80% ou mais |

### Semana 4 (11 a 16/01): o projeto em SQL

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Perguntas | Escrever as 5 perguntas do projeto (sugestões abaixo da tabela) | Perguntas no README |
| 2 | Tabelas finais | Criar `fato_juros_mensal` (mês, Selic, IPCA, IPCA 12 meses, juro real), `fato_tesouro_mensal`, `fato_ipca_grupo` e `dim_calendario`. Juro real = (1 + Selic) ÷ (1 + IPCA 12 meses) − 1 | 4 tabelas finais |
| 3 | Respostas | Uma consulta final por pergunta, comentada | 5 consultas e uma frase de conclusão para cada |
| 4 | Exportar | Exportar as 4 tabelas em CSV e salvar o .db e o `consultas.sql` no Drive | Arquivos no Drive |
| 5 | Teste final de SQL | 8 questões sem consulta: refazer 2 de cada avaliação | 80% ou mais: meta 1 cumprida |
| 6 | README, parte 1 | Fontes, perguntas e respostas | Rascunho do README |

Sugestões de perguntas: (1) Como andou o juro real ex-post desde 2017? (2) Quantas vezes, e de quanto, o Copom mudou a meta em cada ano? (3) Que grupo mais pesou no IPCA de 2026? (4) A taxa do Tesouro IPCA+ acompanhou a Selic? (5) Quanto o PU do Prefixado caiu nos meses em que a taxa subiu?

### Semana 5 (18 a 23/01): Power BI, Power Query e modelo

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Primeiro contato | Baixar o Power BI Desktop. Microsoft Learn, trilha "Introdução à análise de dados da Microsoft", módulo de introdução | Desktop aberto com uma tabela carregada |
| 2 | Obter dados | Importar os 4 CSVs; no Power Query, acertar os tipos de dados e a localidade Português (Brasil) para a vírgula decimal | Todas as colunas com o tipo certo |
| 3 | Transformar | Mesma trilha, módulos de limpeza e transformação: filtrar, renomear, criar colunas e despivotar a tabela de grupos se ela vier larga | Etapas aplicadas e nomeadas |
| 4 | Modelo estrela | Trilha "Modelar dados com o Power BI": fatos e dimensões. Ligar as 3 fatos à `dim_calendario` (um para muitos) | Modelo sem relação muitos para muitos |
| 5 | Tabela de datas | Marcar `dim_calendario` como tabela de datas e conferir os totais por ano com o SQL | Totais iguais aos do SQL |
| 6 | Avaliação 4 | Refazer o modelo do zero, num arquivo novo, sem consulta, em 40 minutos | Feito no tempo |

### Semana 6 (25 a 30/01): DAX

Recurso da semana: trilha "Use DAX in semantic models", com 4 módulos.

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Medidas e colunas | Módulo 1. Medidas de Selic média, IPCA do mês e número de meses | 3 medidas |
| 2 | CALCULATE | Módulo 2. Taxa média do Tesouro IPCA+ de um só vencimento; IPCA de um só grupo | 2 medidas com filtro |
| 3 | Acumulados e juro real | IPCA acumulado no período com `PRODUCTX(..., 1 + ipca / 100) - 1`; juro real com `DIVIDE`. Conferir com o SQL | Números iguais aos do SQL |
| 4 | Inteligência de tempo | Módulo 3. IPCA acumulado no ano com `DATESYTD` e comparação com o ano anterior com `SAMEPERIODLASTYEAR` | 2 medidas de tempo |
| 5 | Organizar | Formato em %, pasta de medidas, nomes claros. Módulo 4 (cálculos visuais) se sobrar tempo | 6 ou mais medidas organizadas |
| 6 | Avaliação 5 | Escrever 4 medidas sem consulta e conferir com o SQL | 80% ou mais |

### Semana 7 (01 a 06/02): painel e portfólio

Recurso da semana: trilha "Criar visuais e relatórios do Power BI".

| Dia | Tema | O que fazer | Pronto quando |
| --- | --- | --- | --- |
| 1 | Esboço | Para cada pergunta, escolher o visual que a responde e rascunhar as 3 páginas no papel | Esboço pronto |
| 2 | Página Juros e inflação | Linha de Selic meta e IPCA 12 meses, linha do juro real, cartões e segmentação por ano | Página 1 |
| 3 | Página Tesouro Direto | Taxa de compra por título ao longo do tempo, filtro de vencimento e tabela do PU no fim de cada mês | Página 2 |
| 4 | Página Inflação por grupo | Barras de contribuição por grupo e matriz mês × grupo com formatação condicional | Página 3 |
| 5 | Revisão | Títulos que dizem a conclusão, cores consistentes, dicas de ferramenta e exportação em PDF | PDF do painel |
| 6 | Entrega | README final com prints e conclusões e rascunho do texto do LinkedIn | Metas 3 e 4 cumpridas |

### Semana de reserva (08 a 13/02)

Serve para repor dias perdidos. Se tudo estiver em dia, comece a trilha de DAX de novo pelos exercícios que errou ou descanse antes das aulas.

## Pontos em aberto

- **Volta às aulas:** assumi início de fevereiro; se for antes, a semana 7 pode ser encurtada.
- **Computador:** o Power BI Desktop exige Windows nas semanas 5 a 7.
- **Plano de novembro:** o teste diagnóstico decide quanto da semana 1 você precisa.

## Fontes (páginas lidas em 12/12/2026)

- [SQLBolt](https://sqlbolt.com/): lições interativas de SQL no navegador, em inglês
- [SQLite browser da ExtendsClass](https://extendsclass.com/sqlite-browser.html): banco SQLite no navegador, gratuito e sem instalação
- [Tutorial de funções de janela (Mode, hoje no site da ThoughtSpot)](https://www.thoughtspot.com/sql-tutorial/sql-window-functions): OVER, ROW\_NUMBER, RANK, NTILE, LAG e LEAD, em inglês
- [Microsoft Learn para Power BI](https://learn.microsoft.com/pt-br/training/powerplatform/power-bi): as trilhas de introdução, modelagem e visuais, em português
- [Use DAX in semantic models](https://learn.microsoft.com/training/paths/dax-power-bi): trilha de DAX com 4 módulos
- [Power BI Desktop: requisitos e instalação](https://learn.microsoft.com/power-bi/fundamentals/desktop-get-the-desktop): gratuito, Windows 10 ou mais novo
- [API do SGS do Banco Central](https://dadosabertos.bcb.gov.br/dataset/27803-sgs/resource/3b7dedb7-bd50-4e68-ade0-a6fa4e536bd8): formato do endereço em CSV e limite de 10 anos por pedido
- [IBGE: IPCA e tabelas do SIDRA](https://www.ibge.gov.br/en/np-statistics/economic/prices-and-costs/17129-extended-national-consumer-price-index.html): tabela 7060 e as variáveis 63, 66 e 2265
- [Tesouro Transparente: metadados das taxas do Tesouro Direto](https://www.tesourotransparente.gov.br/ckan/dataset/df56aa42-484a-4a59-8184-7676580c81e3/resource/1a8eb2e3-4902-4a38-a1eb-6410f23d90de/download/Taxa.pdf): colunas, formato e atualização diária desde dez/2004
