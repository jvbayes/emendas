# Levantamento de bases — Emendas Parlamentares

## Portal da Transparência

Fonte:https://portaldatransparencia.gov.br/emendas e também:
https://portaldatransparencia.gov.br/dicionario-de-dados-emendas-parlamentares

### Por Emenda Parlamentar

Variáveis encontradas:
- Ano da emenda
- Tipo de emenda
- Autor
- Número da emenda
- Código da emenda
- Localidade do gasto
- Função
- Subfunção
- Programa
- Ação
- Plano Orçamentário
- Valor empenhado
- Valor liquidado
- Valor pago
- Restos a pagar

O Portal possui dados de emendas identificáveis a partir de 2014. O código da emenda pode ser usado para identificar a emenda.

### Por Favorecido

Permite consultar os favorecidos e os valores recebidos.
Variáveis/filtros encontrados:
- Período
- Favorecido
- Natureza jurídica
- Tipo de emenda
- UF
- Município
- Código da emenda
- Autor
- Valor recebido

### Por Documento

Permite observar a execução da despesa em nível mais detalhado.
Entre as informações disponíveis:
- Código da emenda
- Autor
- Ano
- Tipo
- Favorecido
- UF
- Município
- Localidade de aplicação
- Função
- Subfunção
- Programa
- Ação
- Natureza da despesa
- Valor do documento
- Convênio
- Fase da despesa

As fases observadas são principalmente empenho, liquidação e pagamento.

## Observação
Uma mesma emenda pode aparecer relacionada a mais de um município. Portanto, ainda não está definido qual será a unidade de observação da pesquisa.
Exemplo analisado: Emenda 202638970001 — 2026 — Acácio Favacho.
A emenda aparece relacionada a Calçoene, Tartarugalzinho e Porto Grande.

## SIOP — Sistema Integrado de Planejamento e Orçamento

### Fontes

- Dados Abertos do Orçamento: https://orcamento.dados.gov.br/siopdoc/doku.php/acesso_publico:dados_abertos
- Dados Abertos de Emendas Parlamentares: https://orcamento.dados.gov.br/siopdoc/doku.php/acesso_publico:emendas_parlamentares_dados_abertos
- Painel de Emendas Individuais: https://orcamento.dados.gov.br/siopdoc/doku.php/acesso_publico:emendas_individuais
- Editor SPARQL: https://www1.siop.planejamento.gov.br/sparql/

### Descrição da base

O Sistema Integrado de Planejamento e Orçamento (SIOP) disponibiliza informações sobre o orçamento federal, incluindo dados de elaboração e execução orçamentária e informações relacionadas às emendas parlamentares.

Os dados abertos do orçamento são disponibilizados em formato RDF e podem ser consultados por meio da linguagem SPARQL. O sistema também possui painéis que permitem visualizar informações agregadas sobre as emendas parlamentares, com filtros por exercício, resultado primário, órgão, autor e outras classificações.

### Período

A documentação disponibiliza dados orçamentários de diferentes exercícios, incluindo as Leis Orçamentárias Anuais (LOAs) de 2001 a 2026.

As emendas individuais, classificadas como Resultado Primário 6 (RP 6), estão disponíveis a partir de 2014. As emendas de bancada estadual, classificadas como RP 7, estão disponíveis a partir de 2017.

Neste levantamento, foram realizadas consultas exploratórias referentes ao exercício de 2015.

### Unidade de observação

A consulta SPARQL realizada utiliza como unidade de observação o item de despesa orçamentária.

O painel de emendas individuais permite visualizar informações agregadas por diferentes dimensões, como tipo de autor, região, unidade da Federação e partido.

Essas unidades não devem ser confundidas: um item de despesa não corresponde necessariamente a uma emenda individual, e os resultados agregados do painel não representam registros individualizados de cada emenda.

### Identificadores

Na consulta SPARQL, cada item de despesa possui um identificador próprio, apresentado como URI.

Exemplo:

`http://orcamento.dados.gov.br/id/2015/ItemDespesa/100003`

Esse identificador corresponde ao item de despesa, não ao código individual da emenda parlamentar.

O código individual da emenda e o número da emenda são informações distintas que ainda precisam ser relacionados aos registros extraídos do SIOP.

### Variáveis principais

- Exercício orçamentário;
- Data de atualização do registro;
- Esfera orçamentária;
- Código e descrição do órgão;
- Código e descrição da unidade orçamentária;
- Código e descrição da função;
- Código e descrição da subfunção;
- Código e descrição do programa;
- Código e descrição da ação orçamentária;
- Código e descrição do subtítulo ou localizador;
- Código e descrição do plano orçamentário;
- Código e descrição da fonte de recursos;
- Código e descrição da categoria econômica;
- Código e descrição do grupo de natureza da despesa (GND);
- Código e descrição da modalidade de aplicação;
- Código e descrição do identificador de uso;
- Código e descrição do resultado primário (RP);
- Código e descrição do elemento de despesa;
- Valor do Projeto de Lei Orçamentária (PLOA);
- Dotação inicial da LOA;
- Valor da lei mais créditos;
- Valor empenhado;
- Valor liquidado;
- Valor pago.

### Consulta exploratória via SPARQL

Foi utilizado o editor SPARQL do SIOP para consultar o grafo orçamentário referente ao exercício de 2015.

Inicialmente, foi realizada uma consulta geral para verificar a disponibilidade dos dados. Em seguida, foram executadas consultas para identificar a quantidade de itens de despesa e sua distribuição por código de resultado primário.

Os resultados obtidos foram:

| Indicador | Quantidade |
|---|---:|
| Total de itens de despesa no grafo de 2015 | 402.756 |
| Itens classificados como RP 0 | 3.596 |
| Itens classificados como RP 1 | 60.239 |
| Itens classificados como RP 2 | 307.061 |
| Itens classificados como RP 3 | 7.869 |
| Itens classificados como RP 6 | 23.991 |

Os 23.991 registros classificados como RP 6 correspondem a itens orçamentários identificados pela consulta, e não ao número de emendas parlamentares individuais.

Posteriormente, foi realizada uma extração dos itens classificados como RP 6, incluindo informações sobre classificação orçamentária e execução financeira.

Entre os registros encontrados, foram observadas despesas de diferentes órgãos, programas e ações, com localizadores referentes a estados e municípios, inclusive ao Piauí.

### Arquivo extraído

O resultado da consulta SPARQL foi exportado em formato CSV e salvo no repositório do projeto.

Arquivo:

`dados/brutos/siop_rp6_2015.csv`

O arquivo contém os registros extraídos da consulta de 2015, com identificadores dos itens de despesa, classificações orçamentárias e valores do orçamento e da execução.

O arquivo foi armazenado na pasta `dados/brutos`, preservando os dados originais para utilização posterior nas etapas de organização, tratamento e análise.

### Consulta ao painel de emendas individuais — 2015

Além da consulta SPARQL, foi explorado o painel de emendas individuais do SIOP, utilizando os seguintes filtros:

- Ano: 2015;
- Resultado Primário: RP 6 — Emendas Individuais.

O painel apresentou um valor total de R$ 9.663.342.341,00 para os filtros selecionados.

#### Distribuição por tipo de autor

| Tipo de autor | Valor |
|---|---:|
| Deputado Federal | R$ 8.357.374.941,00 |
| Senador | R$ 1.305.967.400,00 |
| Total | R$ 9.663.342.341,00 |

#### Distribuição por região

| Região | Valor |
|---|---:|
| Sudeste | R$ 3.117.258.542,00 |
| Nordeste | R$ 2.905.736.200,00 |
| Norte | R$ 1.403.915.300,00 |
| Sul | R$ 1.371.241.100,00 |
| Centro-Oeste | R$ 865.191.199,00 |
| Total | R$ 9.663.342.341,00 |

#### Distribuição por unidade da Federação

| UF | Valor |
|---|---:|
| SP | R$ 1.191.364.400,00 |
| MG | R$ 914.171.342,00 |
| RJ | R$ 799.503.000,00 |
| BA | R$ 685.632.600,00 |
| RS | R$ 538.691.700,00 |
| PR | R$ 522.382.000,00 |
| PE | R$ 457.060.000,00 |
| CE | R$ 408.102.700,00 |
| MA | R$ 342.816.300,00 |
| GO | R$ 326.492.000,00 |
| PA | R$ 326.492.000,00 |
| SC | R$ 310.167.400,00 |
| PB | R$ 244.868.400,00 |
| ES | R$ 212.219.800,00 |
| PI | R$ 212.219.800,00 |
| AL | R$ 195.895.200,00 |
| SE | R$ 179.570.600,00 |
| RN | R$ 179.570.600,00 |
| AM | R$ 179.570.600,00 |
| RR | R$ 179.570.600,00 |
| AC | R$ 179.570.600,00 |
| RO | R$ 179.570.600,00 |
| AP | R$ 179.570.600,00 |
| MS | R$ 179.570.600,00 |
| DF | R$ 179.570.599,00 |
| TO | R$ 179.570.300,00 |
| MT | R$ 179.558.000,00 |
| Total | R$ 9.663.342.341,00 |

O painel apresentou R$ 212.219.800,00 para o Piauí no exercício de 2015.

#### Distribuição por partido

Foi realizada uma consulta com filtro por partido, identificando o seguinte resultado para o DEM:

| Partido | Valor |
|---|---:|
| DEM | R$ 522.373.400,00 |

#### Detalhamento do DEM por tipo de autor

Com a aplicação de um filtro adicional por tipo de autor, foi obtido o seguinte resultado:

| Tipo de autor | Partido | Valor |
|---|---|---:|
| Deputado Federal | DEM | R$ 457.075.000,00 |
| Senadores | DEM | R$ 65.298.400,00 |
| Total | DEM | R$ 522.373.400,00 |

O valor atribuído aos senadores corresponde à diferença entre o total apresentado para o partido e o valor identificado para os deputados federais.

Esse detalhamento demonstra a possibilidade de explorar a distribuição agregada dos valores por partido e tipo de autor.

### O que acrescenta ao Portal da Transparência

O SIOP complementa as informações disponíveis no Portal da Transparência com dados da estrutura e da classificação orçamentária.

Enquanto o Portal permite consultar emendas, autores, códigos, favorecidos, documentos e valores de execução, o SIOP acrescenta informações sobre:

- Esfera e órgão orçamentário;
- Unidade orçamentária;
- Função e subfunção;
- Programa e ação;
- Plano orçamentário;
- Fonte de recursos;
- Categoria econômica;
- Grupo de natureza da despesa;
- Modalidade de aplicação;
- Resultado primário;
- Elemento de despesa;
- Valores do orçamento e da execução financeira.

O painel também permite observar distribuições agregadas por tipo de autor, região, UF e partido.

Essas informações podem contribuir para a análise da composição orçamentária e da distribuição territorial das emendas parlamentares.

### Possibilidade de cruzamento

O cruzamento entre o SIOP e o Portal da Transparência constitui uma possibilidade relevante para o desenvolvimento da pesquisa.

O Portal apresenta códigos de emenda, autoria e informações de execução. A extração exploratória do SIOP, por sua vez, retornou identificadores próprios dos itens de despesa, além de classificações orçamentárias, localizadores e valores.

Entretanto, o CSV extraído não apresentou diretamente o código individual da emenda nem o nome do parlamentar.

A documentação do SIOP informa que, desde 2015, o número da emenda passou a constar no PTRES, permitindo maior detalhamento das emendas RP 6 e RP 7 no SIAFI.

Será necessário verificar se esse campo está disponível em outra consulta ou base e se pode ser utilizado para relacionar os registros do SIOP aos códigos do Portal da Transparência.

Também poderão ser investigadas correspondências entre os registros por meio de:

- Exercício orçamentário;
- Código e descrição da ação;
- Função e subfunção;
- Órgão e unidade orçamentária;
- Subtítulo ou localizador;
- Classificação da despesa;
- Valores orçamentários e de execução.

Essas correspondências podem auxiliar na comparação das bases, mas não garantem, isoladamente, uma ligação única entre uma emenda e um item de despesa.

A relação entre os registros deverá ser testada antes da construção de uma base integrada.

### Utilidade para a pesquisa

O SIOP apresenta potencial para diferentes linhas de investigação relacionadas às emendas parlamentares, especialmente:

- Distribuição orçamentária das emendas por área de governo;
- Distribuição territorial dos recursos;
- Composição por órgão, programa e ação orçamentária;
- Comparação entre valores previstos e valores executados;
- Distribuição agregada por tipo de autor e partido;
- Comparação entre modalidades de emendas, conforme a disponibilidade dos dados;
- Investigação da relação entre emendas, execução orçamentária e características socioeconômicas das localidades.

A análise poderá ser complementada por indicadores do IBGE, dados fiscais do Siconfi e informações eleitorais do TSE, desde que sejam identificadas chaves de integração adequadas.

### Limitações e observações metodológicas

- Os dados abertos do orçamento são disponibilizados em formato RDF e exigem consultas SPARQL para determinadas extrações.
- A unidade de observação da extração realizada é o item de despesa, não a emenda parlamentar.
- Os 23.991 registros RP 6 identificados na consulta de 2015 representam itens orçamentários, e não emendas individuais distintas.
- O identificador URI do item de despesa não deve ser tratado como código da emenda.
- Uma mesma emenda pode estar associada a mais de um item orçamentário, documento, favorecido ou localidade.
- O painel apresenta resultados agregados, que não permitem identificar individualmente todas as emendas e seus respectivos documentos de execução.
- O indicador financeiro apresentado pelo painel precisa ser confirmado antes de comparações com valores de outras bases.
- Os valores empenhados, liquidados e pagos representam etapas distintas da execução orçamentária.
- A distribuição por UF e região não deve ser interpretada automaticamente como distribuição por município beneficiário.
- O cruzamento entre os registros do SIOP e do Portal da Transparência ainda não foi validado.
- Mudanças nas regras orçamentárias e nas classificações das emendas ao longo do tempo devem ser consideradas em estudos históricos.

### Situação do levantamento

Fonte consultada: sim.

Acesso ao SPARQL: testado.

Consulta geral ao exercício de 2015: realizada.

Identificação de itens RP 6: realizada, com 23.991 registros identificados.

Extração de dados: realizada e salva em `dados/brutos/siop_rp6_2015.csv`.

Consulta ao painel de emendas individuais: realizada para 2015 e RP 6.

Distribuições agregadas examinadas: tipo de autor, região, UF e partido.

Detalhamento por partido e tipo de autor: realizado para o DEM.

Cruzamento com o Portal da Transparência: ainda pendente.

### Próximas etapas

1. Verificar a disponibilidade do número individual da emenda ou do PTRES em consultas adicionais do SIOP.
2. Investigar a relação entre esses identificadores e os códigos de emenda do Portal da Transparência.
3. Verificar a possibilidade de obter registros individualizados do painel, além dos resultados agregados.
4. Documentar a cobertura, as variáveis e as chaves de integração identificadas.
5. Avaliar quais perguntas de pesquisa podem ser respondidas com as bases efetivamente compatíveis.

### Síntese

O SIOP foi identificado como uma fonte complementar ao Portal da Transparência, com informações sobre classificação orçamentária, execução financeira e distribuição agregada das emendas.

A consulta exploratória de 2015 e a extração dos itens RP 6 foram realizadas. O painel também foi utilizado para examinar valores agregados por tipo de autor, região, unidade da Federação e partido.

O principal ponto ainda pendente é identificar uma chave de ligação confiável entre os itens de despesa do SIOP e as emendas individualizadas no Portal da Transparência.

## Complemento do levantamento e teste de integração

### Registro de uma emenda individual para teste

Foi selecionada uma emenda de 2015 no Portal da Transparência para servir como caso de teste de integração com o SIOP e outras fontes.

| Campo | Informação |
|---|---|
| Código da emenda | 201527350020 |
| Ano | 2015 |
| Autor | Acelino Popó |
| Número da emenda | 20 |
| Tipo | Emenda Individual - Transferências com Finalidade Definida |
| Localidade da emenda | Muritiba - BA |
| Valor empenhado | R$ 500.000,00 |
| Valor liquidado | R$ 0,00 |
| Valor pago | R$ 0,00 |
| Restos a pagar pagos | R$ 500.000,00 |
| Função | 27 - Desporto e lazer |
| Subfunção | 812 - Desporto comunitário |
| Programa | 2035 - Esporte, Cidadania e Desenvolvimento |
| Ação | 5450 - Implantação e Modernização de Infraestrutura para Esporte Educacional, Recreativo e de Lazer |
| Plano orçamentário | 0000 - Despesas diversas |

O detalhamento da página informa 17 documentos relacionados e um convênio ou acordo relacionado. Os documentos ainda precisam ser abertos e examinados para identificar números de empenho, liquidação e pagamento e verificar sua relação com os registros do SIAFI.

O código 201527350020 pode ser decomposto, para fins de investigação, em exercício 2015, código de autor 2735 e número sequencial 0020. Essa decomposição deverá ser confirmada com o painel do SIOP e a documentação de identificação da emenda.

O valor pago de R$ 0,00 não significa necessariamente ausência de desembolso. A página também informa R$ 500.000,00 em restos a pagar pagos. Restos a pagar correspondem a despesas empenhadas em um exercício e pagas em exercícios posteriores. Portanto, as duas colunas precisam ser mantidas separadas.

Documento original da emenda disponibilizado pela Comissão Mista de Orçamento, linkado pelo Portal:
http://www.camara.gov.br/internet/comissao/index/mista/orca/orcamento/OR2015/emendas/despesa/ANDRELUF_AV_LOA_AUTOR2_2735.pdf#page=20

### Esclarecimento adicional sobre os dados do SIOP

A documentação do SIOP distingue três origens de informação no Cubo de Execução Orçamentária do BI: SIAFI, SIOP e EMENDAS. Cada origem possui nível de detalhamento e métricas próprias.

Para consultas individualizadas por número de emenda, a documentação indica a métrica "Emenda Aprovada (Dotação Atual)", da origem EMENDAS/SIOP. Para acompanhar a execução financeira por emenda RP 6 ou RP 7, podem ser utilizadas métricas de origem SIAFI, como autorizado, empenhado, empenhado liquidado e pago.

Isso explica uma limitação da extração SPARQL já realizada: o arquivo siop_rp6_2015.csv contém itens de despesa e suas classificações, mas não apresenta diretamente o código da emenda ou o parlamentar. O detalhamento por número de emenda deve ser procurado no painel de emendas ou no cubo/BI apropriado, e não presumido a partir do identificador URI do item.

O painel público de Emendas Parlamentares Individuais permite agrupar os resultados por autor, tipo de autor, partido, UF do autor, número da emenda, órgão, unidade orçamentária, ação orçamentária, localizador, GND e modalidade de aplicação.

A documentação também alerta que o número no final da URI de um item de despesa é um sequencial interno que pode mudar a cada atualização dos dados. Esse número não deve ser utilizado como identificador estável de uma programação ou de uma emenda.

Outro cuidado é que, na base orçamentária, dotações inicial e atualizada aparecem no elemento de despesa 00, enquanto PLOA e valores de execução aparecem nos elementos detalhados. Consultas que agrupam por elemento de despesa podem, portanto, apresentar essas medidas em linhas diferentes. Não se deve interpretar zeros isolados como ausência de orçamento ou de execução sem considerar essa estrutura.

### Bases complementares identificadas

#### Tesouro Transparente

Fonte:
https://www.tesourotransparente.gov.br/ckan/dataset/emendas-parlamentares-individuais-e-de-bancada

Disponibiliza um arquivo CSV sobre repasses de emendas parlamentares individuais e de bancada para estados, municípios e Distrito Federal.

Metadados consultados:
- Início da série: janeiro de 2015.
- Frequência de atualização: mensal.
- Formato: CSV.
- Tamanho observado do recurso: aproximadamente 68,5 MiB.
- Última atualização indicada no catálogo consultado: 11 de dezembro de 2026.

Unidade de observação: registros de repasses, conforme o dicionário de dados.

Utilidade: complementar a análise dos valores transferidos aos entes federativos e comparar informações de repasses com as registradas no Portal da Transparência.

Pendências: baixar o dicionário de dados, identificar a granularidade exata do registro e verificar quais campos permitem relacionar cada repasse à emenda, ao ente beneficiário e ao exercício.

#### Transferegov.br

Fonte:
https://api-publica.transferegov.gestao.gov.br/
Documentação geral:
https://www.gov.br/transferegov/pt-br/ferramentas-gestao/api-de-dados-abertos-transferegov.br

O novo portal de APIs disponibiliza dados estruturados de diferentes módulos. O módulo de Transferências Especiais é específico para emendas parlamentares individuais nessa modalidade e apresenta informações de emendas, pagamentos e execução, com filtros por localidade, parlamentar, ano e situação.

Unidade de observação: registros de emendas e de execução das transferências especiais, conforme os endpoints e seus modelos de dados.

Utilidade: estudar a modalidade de transferência especial, incluindo planos de ação, pagamentos e informações sobre a execução dos recursos nos entes beneficiários.

Limitação: não representa todas as emendas individuais. Seu escopo é o das transferências especiais, não devendo ser utilizado como substituto do Portal da Transparência para emendas com finalidade definida.

Pendências: examinar o modelo de dados, endpoints, cobertura temporal e identificadores disponíveis. A documentação informa que o ambiente de APIs foi atualizado em 2026; deve-se utilizar o novo portal, não presumir que os endereços antigos continuam sendo a referência principal.

#### Senado Federal - Siga Brasil

Fonte:
https://www12.senado.leg.br/orcamento/sigabrasil
Painel Emendas:
https://www9qs.senado.leg.br/extensions/Siga_Brasil_Emendas/Siga_Brasil_Emendas.html

O Siga Brasil integra informações do SIAFI e de outras bases de dados sobre planos e orçamentos públicos. O acesso público é disponibilizado por meio de painéis e relatórios.

O Painel Emendas permite acompanhar valores autorizados, emendas por autor e informações de favorecidos e pagamentos. A orientação pública do Senado identifica a coluna "Pago (inclui RP)" como valor efetivamente desembolsado, incluindo restos a pagar, e indica a coluna "Emenda (Número/Ano)" para identificar a emenda.

Unidade de observação: emenda, autor e registro de pagamento/favorecido, conforme a visualização selecionada.

Utilidade: fonte especialmente relevante para conferir a execução financeira e os beneficiários de emendas individualizadas, podendo complementar o Portal da Transparência.

Pendência: consultar a emenda 201527350020 e verificar se o Siga Brasil apresenta o pagamento de R$ 500.000,00 incluindo restos a pagar, além do município favorecido.

#### Câmara dos Deputados - Dados Abertos e documentos orçamentários

Fonte:
https://dadosabertos.camara.leg.br/swagger/api.html

A API de Dados Abertos permite consultar informações sobre deputados, proposições, autores e tramitações. A Câmara também disponibiliza arquivos para download de conjuntos de dados legislativos.

Unidade de observação: deputado, proposição e tramitação, conforme o conjunto de dados.

Utilidade: complementar informações sobre a trajetória legislativa dos parlamentares e consultar documentos originais da elaboração do orçamento. No caso de 2015, o próprio Portal da Transparência direciona para um documento da Comissão Mista de Orçamento relacionado à emenda selecionada.

Limitação: a API geral de proposições não deve ser tratada como uma base pronta de execução de emendas orçamentárias. Para estudar a execução financeira, devem ser priorizados Portal da Transparência, SIOP e Siga Brasil.

#### IBGE

Fonte:
https://www.ibge.gov.br/estatisticas/economicas/contas-nacionais/9088-produto-interno
SIDRA:
https://sidra.ibge.gov.br/

O IBGE disponibiliza indicadores demográficos e socioeconômicos. Entre as informações de interesse estão população municipal, PIB municipal e PIB per capita. A tabela SIDRA 5938 reúne informações do Produto Interno Bruto dos Municípios.

Unidade de observação: município e ano.

Identificador potencial: código IBGE do município.

Utilidade: permitir cálculos per capita e contextualizar a distribuição territorial das emendas em relação ao tamanho e às características econômicas dos municípios.

Pendência: selecionar indicadores e séries compatíveis com o período da análise e registrar as tabelas efetivamente utilizadas.

#### Siconfi - Tesouro Nacional

Fonte:
https://siconfi.tesouro.gov.br/
Painel Contas Públicas do Brasil:
https://siconfi.tesouro.gov.br/siconfi/pages/public/conteudo/conteudo.jsf?id=55903
Documentação da API:
https://apidatalake.tesouro.gov.br/docs/siconfi

O Siconfi reúne informações contábeis, fiscais e orçamentárias declaradas pelos entes subnacionais. Entre os demonstrativos de interesse estão:
- DCA - Declaração das Contas Anuais.
- RREO - Relatório Resumido da Execução Orçamentária.
- RGF - Relatório de Gestão Fiscal.
- MSC - Matriz de Saldos Contábeis.

A API de dados abertos permite consultas automatizadas e retorna dados em JSON, com paginação.

Unidade de observação: ente federativo, demonstrativo, período e conta/indicador.

Identificador potencial: código do ente e código IBGE, conforme o endpoint e o conjunto de dados utilizados.

Utilidade: construir indicadores de receitas, despesas, investimentos, transferências e situação fiscal dos municípios, permitindo examinar associações entre recebimento de emendas e características fiscais locais.

Pendência: selecionar demonstrativos e variáveis específicas, evitando combinar indicadores com periodicidades ou conceitos contábeis diferentes.

#### Tribunal Superior Eleitoral - TSE

Fonte:
https://dadosabertos.tse.jus.br/

O Portal de Dados Abertos do TSE disponibiliza informações sobre candidaturas, eleitorado e resultados eleitorais.

Unidade de observação: candidatura, eleição, partido e localidade eleitoral, conforme o conjunto de dados.

Variáveis de interesse:
- Identificador da candidatura;
- Nome do candidato;
- Partido;
- Cargo;
- Unidade da Federação;
- Município;
- Votação recebida;
- Ano da eleição.

Utilidade: complementar a análise de padrões territoriais e eleitorais de distribuição de emendas, permitindo investigar associações entre localidades contempladas e desempenho eleitoral de parlamentares.

Limitações: a vinculação entre parlamentar e candidatura exige harmonização de nomes, partidos, mandatos e eleições. A votação municipal de um candidato não equivale automaticamente à destinação de uma emenda para aquele município.

Pendência: verificar os arquivos de candidaturas e resultados da eleição correspondente ao mandato e ao exercício orçamentário estudado.

#### Instituto de Pesquisa Econômica Aplicada - Ipea

Fonte:
https://repositorio.ipea.gov.br/

O Ipea oferece estudos e publicações sobre emendas parlamentares, orçamento público, financiamento de políticas e desenvolvimento regional.

Entre os trabalhos identificados:
- Emendas parlamentares ao orçamento federal do Sistema Único de Saúde: 2014-2024.
- Emendas parlamentares e financiamento municipal do Sistema Único de Saúde: evidências de impacto de transferências federais (2013-2023).
- Repasses federais por emendas parlamentares: reconfiguração do financiamento municipal da saúde?

Unidade de observação: depende de cada estudo e de suas bases de origem.

Utilidade: fundamentação teórica, identificação de variáveis, compreensão de estratégias metodológicas e consulta a pesquisas anteriores.

Limitação: o repositório do Ipea é principalmente uma fonte de estudos e publicações, não substituindo as bases administrativas primárias de emendas.

#### Tribunal de Contas da União - TCU

Fonte:
https://www.tcu.gov.br/
Pesquisa de documentos:
https://pesquisa.apps.tcu.gov.br/

O TCU disponibiliza auditorias, acórdãos e fiscalizações relacionadas à transparência, rastreabilidade e execução de emendas parlamentares.

Utilidade: identificar limitações de rastreabilidade, critérios de fiscalização, problemas de transparência e aspectos institucionais que devem ser considerados no desenho da pesquisa.

Limitação: trata-se principalmente de uma fonte documental e institucional, e não de uma base longitudinal pronta de emendas por município.

Pendência: selecionar auditorias e acórdãos diretamente relacionados ao recorte e às modalidades de emendas estudadas.

### Matriz comparativa das bases

| Base | Unidade principal | Identificador ou chave potencial | Período identificado | Função no projeto | Situação |
|---|---|---|---|---|---|
| Portal da Transparência | Emenda, documento e favorecido | Código da emenda e identificador do documento | Emendas identificáveis desde 2014 na consulta explorada | Fonte principal de identificação e execução | Consultada |
| SIOP - dados abertos | Item de despesa | Códigos de classificação; PTRES em fonte apropriada | RP 6 desde 2014; RP 7 desde 2017; RP 8 desde 2020; RP 9 de 2020 a 2022, segundo a documentação SPARQL | Estrutura orçamentária e execução | Consulta e extração realizadas |
| SIOP - painel de emendas | Emenda e agregações | Autor e número da emenda | Conforme os exercícios disponíveis no painel | Detalhamento agregado por autor, número, ação e localizador | Painel consultado; teste individual pendente |
| SIOP - BI/SIAFI/EMENDAS | Emenda e execução financeira | Número da emenda/PTRES | Detalhamento de RP 6 desde 2015 e RP 7 posteriormente, conforme manual | Execução detalhada por emenda | Documentação identificada; acesso e extração pendentes |
| Siga Brasil | Emenda e pagamento/favorecido | Número/ano da emenda | Série a confirmar na consulta | Conferência de pagamento e beneficiário | Painel identificado |
| Tesouro Transparente | Repasse | Campos do dicionário a verificar | Janeiro de 2015 em diante | Repasses a estados, municípios e DF | Base identificada |
| Transferegov | Transferência especial/plano de ação/pagamento | Identificadores do modelo de dados a verificar | Cobertura a confirmar por endpoint | Acompanhamento das transferências especiais | API identificada |
| Câmara dos Deputados | Deputado, proposição e tramitação | Identificador parlamentar e da proposição | Proposições com cobertura ampla, especialmente a partir de 2001 | Contexto legislativo e autoria | API identificada |
| IBGE | Município/ano | Código IBGE | Depende do indicador | População, PIB e indicadores territoriais | Fonte identificada |
| Siconfi | Ente/conta/período | Código do ente e código IBGE, conforme conjunto | Depende do demonstrativo | Indicadores fiscais municipais | API identificada |
| TSE | Candidato/eleição/localidade | Identificador da candidatura e código da unidade eleitoral | Conforme eleições disponíveis | Dados eleitorais | Fonte identificada |
| Ipea | Estudo/publicação | Referência bibliográfica | Conforme publicação | Literatura e metodologia | Estudos identificados |
| TCU | Auditoria/acórdão/processo | Número do processo ou acórdão | Conforme documento | Controle, transparência e rastreabilidade | Fonte identificada |

### Avaliação preliminar e prioridade de utilização

Para evitar a coleta indiscriminada de dados, as fontes foram organizadas por função:

1. Fontes centrais: Portal da Transparência e SIOP. São as principais fontes para identificar emendas, autoria, classificação orçamentária e execução.
2. Fontes de validação e aprofundamento: Siga Brasil e Tesouro Transparente. Podem complementar informações de pagamento, beneficiários e repasses.
3. Fonte especializada por modalidade: Transferegov, especialmente para transferências especiais.
4. Fontes complementares para cruzamentos: IBGE, Siconfi e TSE.
5. Fontes documentais e metodológicas: Câmara dos Deputados, Ipea e TCU.

Não é necessário integrar todas as fontes ao mesmo tempo. A seleção deve depender da pergunta de pesquisa e da existência de identificadores compatíveis.

### Pendências para encerrar o mapeamento

1. No painel público do SIOP, filtrar o exercício 2015 e o autor Acelino Popó; agrupar por número da emenda, ação orçamentária e localizador; verificar se a emenda 20 aparece associada à ação 5450 e a Muritiba-BA.
2. Examinar os 17 documentos relacionados à emenda 201527350020 no Portal e identificar os números dos documentos de despesa.
3. Consultar o Siga Brasil para conferir o pagamento da emenda, especialmente a métrica "Pago (inclui RP)" e o município/UF do favorecido.
4. Examinar o dicionário do arquivo do Tesouro Transparente e o modelo de dados do Transferegov.
5. Registrar as chaves de integração que forem efetivamente confirmadas, sem presumir correspondência apenas por nome, valor ou localidade.

### Síntese do levantamento

O levantamento identificou fontes administrativas e institucionais capazes de descrever diferentes etapas do ciclo das emendas parlamentares: elaboração e classificação orçamentária, identificação da emenda e autoria, execução da despesa, transferência dos recursos, identificação dos favorecidos e contextualização dos municípios.

O Portal da Transparência e o SIOP foram efetivamente explorados. O SIOP forneceu uma extração de itens orçamentários RP 6 de 2015 e um painel de agregações por autor, região, UF e partido. O Portal forneceu um caso individual de 2015, a emenda 201527350020, que poderá ser utilizada como observação de teste.

A documentação do SIOP revelou que a extração de itens orçamentários por SPARQL e o detalhamento individual por emenda pertencem a estruturas distintas. O número da emenda pode ser consultado por meio do painel específico e de métricas da origem EMENDAS no BI, enquanto a execução financeira por emenda RP 6 pode ser detalhada com métricas de origem SIAFI.

O mapeamento das fontes está suficientemente desenvolvido para apresentar uma visão comparativa ao orientador. A etapa de integração ainda não está concluída: depende da confirmação da correspondência entre emenda, item orçamentário, documentos de despesa e pagamentos. As fontes complementares foram identificadas, mas nem todas tiveram seus dicionários e arquivos examinados.


### Consulta específica para testar a emenda 201527350020

Foi criada uma consulta SPARQL específica para procurar, no grafo orçamentário de 2015, itens que coincidam com a classificação apresentada pelo Portal da Transparência para a emenda de Acelino Popó.

Critérios utilizados:
- RP: 6;
- Função: 27 - Desporto e lazer;
- Subfunção: 812 - Desporto comunitário;
- Programa: 2035 - Esporte, Cidadania e Desenvolvimento;
- Ação: 5450 - Implantação e Modernização de Infraestrutura para Esporte Educacional, Recreativo e de Lazer;
- Localizador contendo "Muritiba".

Arquivo da consulta:
`scripts/consulta_siop_teste_emenda_201527350020.rq`

A consulta retorna os identificadores dos itens compatíveis, sua classificação orçamentária e os valores empenhados, liquidados e pagos.

Interpretação: essa busca é um teste de compatibilidade entre classificações e localidade. Mesmo que retorne registros, isso não comprova isoladamente que eles pertençam à emenda 201527350020. Para confirmar a ligação, é necessário obter o número da emenda no detalhamento apropriado do SIOP ou o identificador correspondente no PTRES/SIAFI.

O manual público do painel de emendas individuais informa que os resultados podem ser agrupados por autor, número da emenda, ação orçamentária e localizador. Já o manual do BI esclarece que a métrica "Emenda Aprovada (Dotação Atual)", da origem EMENDAS/SIOP, é a métrica adequada para detalhamento por número de emenda; as métricas gerais de dotação do SIOP não devem ser interpretadas como detalhamento por emenda.

### Resultado do teste de integração

Situação atual: consulta específica criada, mas ainda não executada no endpoint SPARQL. Portanto, não há resultado confirmado sobre a existência de itens de despesa com a combinação de função, subfunção, programa, ação e localizador da emenda 201527350020.

A próxima verificação é executar a consulta e, em paralelo, consultar o painel público do SIOP com ano 2015, autor Acelino Popó e agrupamentos por número da emenda, ação e localizador. Se o painel retornar a emenda número 20 com ação 5450 e localizador correspondente a Muritiba, teremos uma evidência de correspondência entre os dados agregados do painel e o registro do Portal. A confirmação da execução financeira deve ser feita em fonte que disponibilize os valores por emenda, como o cubo de emendas/SIAFI ou o Siga Brasil.


### Resultado do teste de correspondência: emenda 201527350020

Foi executada a consulta SPARQL registrada em `scripts/consulta_siop_teste_emenda_201527350020.rq`, utilizando os critérios de RP 6, função 27, subfunção 812, programa 2035, ação 5450 e localizador contendo "Muritiba".

A consulta retornou quatro itens de despesa:

| Item do SIOP | Órgão | UO | Modalidade de aplicação | Valor empenhado | Valor liquidado | Valor pago |
|---|---|---|---|---:|---:|---:|
| 210047 | 51000 - Ministério do Esporte | 51101 - Ministério do Esporte | 40 - Transferências a Municípios | R$ 487.500,00 | R$ 0,00 | R$ 0,00 |
| 297287 | 51000 - Ministério do Esporte | 51101 - Ministério do Esporte | 90 - Aplicações Diretas | R$ 12.500,00 | R$ 0,00 | R$ 0,00 |
| 370318 | 51000 - Ministério do Esporte | 51101 - Ministério do Esporte | 90 - Aplicações Diretas | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| 385917 | 51000 - Ministério do Esporte | 51101 - Ministério do Esporte | 40 - Transferências a Municípios | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| **Total** | | | | **R$ 500.000,00** | **R$ 0,00** | **R$ 0,00** |

Os quatro itens retornaram a mesma classificação funcional e programática:
- Função 27 - Desporto e Lazer;
- Subfunção 812 - Desporto Comunitário;
- Programa 2035;
- Ação 5450;
- Subtítulo 2195 - No Município de Muritiba - BA.

A soma dos valores empenhados nos quatro itens é R$ 500.000,00, igual ao valor empenhado informado para a emenda 201527350020 no Portal da Transparência. Os dois itens com valores positivos correspondem a R$ 487.500,00 na modalidade 40 (transferências a municípios) e R$ 12.500,00 na modalidade 90 (aplicações diretas).

Foi observada uma diferença na descrição textual do programa: o Portal apresenta "Esporte, Cidadania e Desenvolvimento", enquanto o SIOP apresenta "Esporte e Grandes Eventos Esportivos". O código do programa é 2035 em ambas as fontes. Para a comparação, deve-se preservar o código e registrar a descrição conforme cada base, sem assumir que os rótulos textuais são idênticos.

Interpretação do teste: a coincidência simultânea de exercício, RP, função, subfunção, código do programa, ação, localizador e valor empenhado constitui evidência forte de correspondência entre os registros do SIOP e a emenda examinada no Portal da Transparência.

Limitação: a consulta ainda não retornou o código individual da emenda nem o número do PTRES. Assim, a correspondência é altamente consistente, mas ainda não constitui uma confirmação por identificador único. É necessário validar o número da emenda 20 ou o PTRES em uma consulta do painel/BI do SIOP ou em registros de execução do SIAFI.

### Próxima verificação documental

A página da emenda no Portal da Transparência informa 17 documentos relacionados e um convênio ou acordo relacionado. O próximo passo é consultar os documentos de despesa para obter os números de empenho e demais identificadores e verificar se os valores e favorecidos são compatíveis com os itens encontrados no SIOP.

Também deve ser consultado o painel ou BI do SIOP com a origem EMENDAS e a métrica "Emenda Aprovada (Dotação Atual)" para verificar a emenda 201527350020 pelo número 20. Para execução, as métricas de origem SIAFI, como Empenhado, Empenhado Liquidado e Pago, devem ser selecionadas com o detalhamento por número da emenda. As métricas financeiras gerais de origem SIOP não são detalhadas por número individual de emenda.

Situação atual do cruzamento: correspondência por classificação orçamentária, localizador e valor empenhado encontrada; validação por código individual da emenda/PTRES e por documento de execução pendente.


### Verificação complementar no Siga Brasil — execução e favorecidos

Fonte institucional:
https://www12.senado.leg.br/orcamento/sigabrasil
Painel Emendas: https://www9qs.senado.leg.br/extensions/Siga_Brasil_Emendas/Siga_Brasil_Emendas.html

Orientação oficial para consulta de pagamentos:
https://www12.senado.leg.br/noticias/materias/2025/12/01/como-monitorar-os-pagamentos-das-emendas-parlamentares

O Senado orienta utilizar o Painel Emendas, na seção Fiscalização, para acompanhar a execução das emendas. O procedimento divulgado é:
1. Selecionar o ano na caixa "Emenda (ano)".
2. Pesquisar o parlamentar na caixa "Emendas por autor".
3. Consultar a coluna "Pago (inclui RP)", que representa o valor efetivamente desembolsado, incluindo restos a pagar.
4. Identificar a emenda pela coluna "Emenda (Número/Ano)".
5. Na caixa "Favorecido do pagamento", pesquisar a mesma emenda e consultar a coluna "Favorecido do Pagamento - Município/UF".

Aplicação ao caso de teste:
- Exercício: 2015.
- Autor: Acelino Popó.
- Emenda: 0020/2015 (código do Portal: 201527350020).
- Valor empenhado registrado no Portal: R$ 500.000,00.
- Valor pago no exercício apresentado pelo Portal: R$ 0,00.
- Restos a pagar pagos registrados pelo Portal: R$ 500.000,00.

A consulta ao Siga Brasil deve verificar se "Pago (inclui RP)" apresenta R$ 500.000,00 e identificar os favorecidos e respectivos valores. A informação é necessária para conferir a decomposição observada nos itens do SIOP: R$ 487.500,00 na modalidade 40 - Transferências a Municípios e R$ 12.500,00 na modalidade 90 - Aplicações Diretas.

O informativo metodológico do Siga Brasil sobre o Painel Favorecido Pagamento explica que o sistema procura vincular o favorecido da ordem bancária ao empenho e ao PTRES. O documento informa médias de efetividade de aproximadamente 99,6% na ligação entre favorecido e empenho e 99,8% na ligação entre favorecido e classificações orçamentárias, para 2015 a 2022. O próprio informativo ressalva que há casos em que a associação não é viável e que valores originados em diferentes registros do SIAFI podem divergir.

Portanto, o Siga Brasil é uma fonte de validação relevante, mas suas associações entre pagamento, favorecido e empenho também devem ser avaliadas considerando as regras e limitações documentadas.

Situação: fonte identificada e procedimento oficial documentado; consulta da emenda 0020/2015 e seus favorecidos ainda pendente.


### Consolidação do caso de teste: identificação confirmada em documento oficial

A consulta ao painel interativo do Siga Brasil não pôde ser concluída automaticamente nesta etapa. Em substituição, foram localizados dois documentos oficiais que permitem validar a identificação orçamentária da emenda e parte da execução do instrumento associado.

#### Relatório setorial da CMO — emendas individuais por autor

Fonte: Câmara dos Deputados / Comissão Mista de Planos, Orçamentos Públicos e Fiscalização:
https://www.camara.leg.br/internet/comissao/index/mista/orca/orcamento/or2015/rel_setor/setor04/RELATORIO_SETORIAL_04.PDF

O relatório setorial da proposta orçamentária de 2015 lista, sob o autor Acelino Popó (PRB), a emenda 27350020 com os seguintes campos:

| Campo | Informação no relatório |
|---|---|
| Emenda | 27350020 |
| Autor | Acelino Popó - PRB |
| Unidade orçamentária | 51101 - Ministério do Esporte |
| Funcional programática | 27.812.2035.5450.2195 |
| Localizador | No Município de Muritiba - BA |
| GND | 4 - Investimentos |
| Modalidade de aplicação | 40 - Municípios |
| Resultado primário | 6 |
| Valor aprovado | R$ 500.000,00 |
| Parecer | Pela aprovação |

A identificação corresponde ao código do Portal da Transparência `201527350020`: exercício 2015 + código do autor 2735 + sequencial da emenda 0020.

Esse documento confirma diretamente a identidade da emenda e a programação orçamentária aprovada. É uma evidência documental mais forte do que uma correspondência baseada somente em nome, município ou valor.

#### Diário Oficial da União — contrato de repasse e empenho

Fonte: Diário Oficial da União, Seção 3, edição de 7 de dezembro de 2015:
https://transparencia.mpf.mp.br/conteudo/diarios-e-boletins/diario-oficial-da-uniao-1/2015/dou3_2015_12_07.pdf#page=88

O extrato publicado registra:
- Convenente: Município de Muritiba - BA, CNPJ 13.828.504/0001-46;
- Contrato de Repasse: 1025443-39/2015/ME/CAIXA;
- Objeto: construção do Estádio de Futebol do Distrito de São José do Itaporã, em Muritiba/BA, primeira etapa;
- Valor de recursos da União: R$ 487.500,00;
- Unidade Gestora: 180006;
- Programa de Trabalho: 27812203554502195;
- Nota de empenho: 2015NE800349, de 11/11/2015;
- Contrapartida municipal: R$ 7.500,00;
- Data indicada no extrato: 02/12/2015.

A classificação do Programa de Trabalho no DOU coincide com a classificação funcional-programática da emenda 27350020 no relatório setorial e com a classificação da extração SPARQL do SIOP.

#### Comparação entre Portal, documento legislativo, DOU e SIOP

| Informação | Portal da Transparência | Relatório CMO | DOU | SIOP |
|---|---|---|---|---|
| Código/identificação | 201527350020 | 27350020 | Não informa o código da emenda; informa PT e NE | URI dos itens de despesa |
| Autor | Acelino Popó | Acelino Popó | Não indicado no extrato | Não aparece na extração |
| Município | Muritiba - BA | Muritiba - BA | Município de Muritiba - BA | Subtítulo 2195 - Muritiba - BA |
| Função/subfunção | 27/812 | 27/812 | Programa de Trabalho 27.812 | 27/812 |
| Programa | 2035 | 2035 | 2035 | 2035 |
| Ação | 5450 | 5450 | 5450 | 5450 |
| Localizador | Muritiba - BA | 2195 | 2195 | 2195 |
| Valor | R$ 500.000,00 empenhados | R$ 500.000,00 aprovados | R$ 487.500,00 de recursos da União no contrato de repasse | R$ 500.000,00 empenhados somando os dois itens positivos |

A consulta SPARQL havia retornado quatro itens compatíveis com a classificação e a localidade. Dois apresentaram valores empenhados positivos: R$ 487.500,00 na modalidade 40 (transferências a municípios) e R$ 12.500,00 na modalidade 90 (aplicações diretas). Os outros dois itens retornaram valores zerados.

A soma dos valores empenhados positivos na consulta do SIOP é R$ 500.000,00, coincidente com o valor empenhado da emenda no Portal e com o valor aprovado no relatório da CMO.

O DOU documenta especificamente o instrumento de repasse de R$ 487.500,00 ao Município de Muritiba. A associação dos R$ 12.500,00 do item de modalidade 90 ao pagamento registrado em favor da Caixa Econômica Federal é compatível com os dados apresentados em fontes secundárias que reproduzem registros do Portal, mas a ligação entre esse item individual do SIOP e o favorecido ainda precisa ser validada diretamente pelos documentos de despesa/SIAFI.

#### Interpretação metodológica

A identidade da emenda 201527350020 e sua ligação com a programação orçamentária do SIOP estão confirmadas por documento oficial da CMO, com coincidência de código sequencial, autor, unidade orçamentária, função, subfunção, programa, ação, localizador, RP e valor aprovado.

O DOU confirma adicionalmente o contrato de repasse, o município convenente, o objeto e a nota de empenho 2015NE800349, vinculados à programação 27812203554502195.

Assim, a integração entre Portal, documento legislativo e SIOP está confirmada para a identificação da programação e a correspondência do valor empenhado. Ainda não se deve afirmar que a consulta Siga Brasil foi validada, pois o painel interativo não foi extraído nesta etapa. Também não se deve considerar encerrada a identificação dos favorecidos dos dois componentes do valor total sem conferir os documentos de execução e pagamento.

### Situação atualizada do cruzamento

- Identidade da emenda Portal 201527350020 ↔ emenda orçamentária 27350020: confirmada pelo relatório oficial da CMO.
- Correspondência de função, subfunção, programa, ação e localizador: confirmada pelo relatório da CMO, pelo DOU e pelos itens retornados no SIOP.
- Valor aprovado de R$ 500.000,00: confirmado pelo relatório da CMO.
- Soma dos empenhos dos itens positivos do SIOP: R$ 500.000,00.
- Contrato de repasse de R$ 487.500,00 para Muritiba: confirmado pelo extrato do DOU.
- Nota de empenho do contrato: 2015NE800349, de 11/11/2015, informada no DOU.
- Pagamento total de R$ 500.000,00 incluindo restos a pagar: informado pelo Portal da Transparência.
- Consulta interativa do Siga Brasil e extração de favorecidos por número/ano da emenda: ainda não realizada.
- Associação específica do item SIOP de R$ 12.500,00 à Caixa: ainda depende de validação pelo documento de pagamento.

O caso de teste demonstrou que bases orçamentárias e documentos oficiais podem ser relacionados usando o código de emenda e a programação funcional, mas também mostrou a necessidade de manter distintas as unidades de observação: emenda parlamentar, programação orçamentária, item de despesa, nota de empenho, contrato de repasse e pagamento/favorecido.


## Fechamento do mapeamento: escopo, variáveis e uso de cada fonte

Esta seção consolida o levantamento em uma matriz operacional. "Fonte consultada" significa que a página, documentação ou consulta foi examinada. "Extração realizada" significa que um arquivo ou resultado foi efetivamente obtido. As duas situações não são equivalentes.

### Portal da Transparência — dados abertos e API

Além das consultas na interface web, o Portal oferece arquivos CSV de emendas e de documentos de despesa, com atualização diária indicada na página de Dados Abertos.

Páginas:
- Dados Abertos: https://portaldatransparencia.gov.br/download-de-dados
- Emendas Parlamentares: https://portaldatransparencia.gov.br/download-de-dados/emendas-parlamentares
- Documentos de Emendas: https://portaldatransparencia.gov.br/download-de-dados/emendas-parlamentares-documentos
- Swagger da API: https://api.portaldatransparencia.gov.br/swagger-ui/index.html

A documentação da API lista, entre outros, estes recursos:
- `GET /api-de-dados/emendas`: consulta emendas parlamentares;
- `GET /api-de-dados/emendas/documentos/{codigo}`: consulta documentos relacionados a uma emenda pelo código;
- `GET /api-de-dados/emendas/favorecido`: consulta emendas recebidas por favorecido;
- `GET /api-de-dados/emendas/convenios`: consulta a relação entre emendas e convênios;
- `GET /api-de-dados/emendas/transferencias-especiais/plano-de-trabalho`: consulta planos de trabalho de transferências especiais;
- `GET /api-de-dados/emendas/parcerias` e `/plano-de-trabalho`: consultas de parcerias e planos de trabalho.

A API exige observar os parâmetros e a autenticação descritos no Swagger. Os arquivos CSV e os endpoints permitem extrações reproduzíveis e são preferíveis a copiar tabelas manualmente.

Para o caso 201527350020, a existência de 17 documentos relacionados na página detalhada indica que a consulta de documentos deve ser uma das próximas extrações. O identificador de cada documento, a fase da despesa, a nota de empenho e o favorecido precisam ser preservados em tabela separada, pois uma emenda pode estar associada a vários documentos.

### Tesouro Transparente — delimitação exata do conjunto

Conjunto de dados:
https://www.tesourotransparente.gov.br/ckan/dataset/emendas-parlamentares-individuais-e-de-bancada

Recurso CSV:
https://www.tesourotransparente.gov.br/ckan/dataset/83e419da-1552-46bf-bfc3-05160b2c46c9/resource/66d69917-a5d8-4500-b4b2-ef1f5d062430/download/emendas-parlamentares.csv

Metadados:
https://www.tesourotransparente.gov.br/ckan/dataset/83e419da-1552-46bf-bfc3-05160b2c46c9/resource/cb87c4ee-7c3e-4e38-89ef-6413bc4cc45b/download/Metadados-Emendas.pdf

A série começa em janeiro de 2015, tem frequência mensal e permanece em atualização. A unidade de medida é R$ 1,00. O regime de apropriação é caixa e os dados são extraídos do SIAFI a partir de documentos do tipo Ordem Bancária (OB).

O dicionário lista as seguintes colunas:
1. Nome do ente;
2. UF;
3. Ano de referência;
4. Mês de referência;
5. Tipo de ente (estado ou município);
6. Número da Ordem Bancária (OB);
7. CNPJ do favorecido da Ordem Bancária;
8. Nome do favorecido da Ordem Bancária;
9. Tipo de emenda parlamentar (individual ou bancada);
10. Indicador de transferência especial;
11. Categoria econômica da despesa (capital ou corrente);
12. Valor repassado.

Limitação de cobertura: o conjunto contempla transferências de emendas individuais e de bancada para estados, municípios e Distrito Federal. A metodologia do dicionário filtra modalidades de aplicação de transferência a estados e municípios (30, 31, 32, 35, 36, 40, 41, 42, 45 e 46). Portanto, não representa toda a execução de cada emenda e não cobre, por exemplo, despesas classificadas como aplicações diretas (modalidade 90).

O conjunto não apresenta, nas 12 colunas descritas no dicionário, o código individual da emenda nem o nome do parlamentar. Assim, sua unidade é o registro de repasse/ordem bancária, e não a emenda individual. É particularmente útil para conferir pagamentos a entes federativos e favorecidos, mas o cruzamento com uma emenda específica dependerá da disponibilidade de número de OB, CNPJ, localidade e correspondência com documentos do Portal ou do SIAFI.

Para o caso de Muritiba, o conjunto pode ajudar a verificar a parcela transferida por ordem bancária, mas não deve ser usado para validar o componente de R$ 12.500,00 classificado no SIOP como modalidade 90.

### Siga Brasil — fonte de pagamento e favorecido

Página oficial:
https://www12.senado.leg.br/orcamento/sigabrasil

Painel Emendas:
https://www9qs.senado.leg.br/extensions/Siga_Brasil_Emendas/Siga_Brasil_Emendas.html

O Senado descreve o Painel Emendas como ferramenta pública para acompanhar o caminho do orçamento autorizado até os favorecidos do pagamento. O tutorial oficial indica que:
- "Emenda (ano)" seleciona o exercício;
- "Emendas por autor" permite localizar o parlamentar;
- "Pago (inclui RP)" representa o valor efetivamente desembolsado, incluindo restos a pagar;
- a coluna "Emenda (Número/Ano)" identifica a emenda;
- "Favorecido do pagamento" permite filtrar a mesma emenda e consultar município/UF do favorecido.

O informativo metodológico do Painel Favorecido Pagamento explica que os favorecidos da ordem bancária são vinculados ao empenho e ao PTRES por regras de associação. Para o período de 2015 a 2022, o documento informa efetividade média aproximada de 99,6% na ligação entre favorecido e empenho e 99,8% entre favorecido e classificação orçamentária. Essas médias são indicadores do tratamento metodológico do painel, não uma garantia de correspondência perfeita em cada registro. O próprio documento ressalva que existem casos sem associação viável e possíveis diferenças entre dados de pagamento e empenho.

Para o caso 0020/2015, o procedimento é selecionar 2015, localizar Acelino Popó, identificar a emenda 20 e consultar "Pago (inclui RP)". Depois, usar o mesmo número/ano no quadro "Favorecido do pagamento". A consulta específica não foi concluída nesta etapa; portanto, não há resultado de favorecido do Siga Brasil registrado como observado.

### Documentos oficiais do caso de teste e uma ressalva de classificação

O espelho da emenda disponibilizado pela Comissão Mista de Orçamento identifica a emenda 27350020, de Acelino Popó, modalidade individual, localidade Muritiba, funcional programática 27.812.2035.5450, subtítulo Muritiba-BA, GND 4, modalidade de aplicação 40, RP 6 e valor acrescido de R$ 500.000,00.

Fonte:
https://www.camara.leg.br/internet/comissao/index/mista/orca/orcamento/OR2015/emendas/despesa/ANDRELUF_AV_LOA_AUTOR2_2735.pdf#page=20

O extrato do Diário Oficial da União de 7 de dezembro de 2015 registra contrato de repasse 1025443-39/2015/ME/CAIXA, convenente Município de Muritiba, objeto de construção do estádio de futebol do Distrito de São José do Itaporã, recursos da União de R$ 487.500,00, Programa de Trabalho 27812203554502195 e nota de empenho 2015NE800349, de 11/11/2015. O extrato também registra contrapartida municipal de R$ 7.500,00.

Fonte:
https://transparencia.mpf.mp.br/conteudo/diarios-e-boletins/diario-oficial-da-uniao-1/2015/dou3_2015_12_07.pdf#page=88

Ressalva importante: o espelho original da emenda apresenta os R$ 500.000,00 inteiramente na modalidade 40 (transferências a municípios). Na consulta de execução do SIOP, porém, os itens positivos encontrados foram R$ 487.500,00 na modalidade 40 e R$ 12.500,00 na modalidade 90 (aplicações diretas). A soma coincide com R$ 500.000,00, mas a composição por modalidade mudou entre o orçamento aprovado e os registros executórios consultados. O contrato de repasse no DOU confirma a parcela de R$ 487.500,00 e sua nota de empenho; não confirma, por si só, a destinação específica dos R$ 12.500,00 do item de modalidade 90. Essa parcela deve permanecer como pendência até a verificação do documento de despesa correspondente.

O Portal registra R$ 0,00 no campo "Valor da Emenda (Pago)" e R$ 500.000,00 em "Restos a Pagar Pagos". Para interpretar a execução, deve-se distinguir pagamento do exercício e pagamento de restos a pagar. O Siga Brasil é uma fonte apropriada para conferir a coluna "Pago (inclui RP)", mas a consulta individual ainda não foi realizada.

### Matriz final de uso das fontes

| Fonte | Principal unidade observada | Campos ou chaves centrais | Uso indicado | Limitação central | Status |
|---|---|---|---|---|---|
| Portal da Transparência - emendas | Emenda | Código, autor, ano, tipo, localidade, ação e valores | Identificação e acompanhamento da emenda | Uma emenda pode se desdobrar em vários documentos e favorecidos | Consulta individual realizada; documentos ainda por extrair |
| Portal da Transparência - documentos | Documento de despesa | Código da emenda, NE/NS/OB, fase, favorecido e valor | Detalhar empenho, liquidação e pagamento | É necessário relacionar vários documentos à emenda | Interface e API identificadas; caso ainda por extrair integralmente |
| SIOP - RDF/SPARQL | Item de despesa | URI, RP, órgão, função, ação, localizador e valores | Classificação e execução orçamentária | A URI do item não é o código da emenda | Extração RP 6 de 2015 realizada |
| SIOP - painel/BI Emendas | Emenda e agregações | Ano, autor, número, ação, localizador e métrica | Valor aprovado/dotação por número da emenda | É necessário selecionar a origem/métrica apropriada | Painel agregado examinado; consulta BI individual pendente |
| SIAFI via SIOP BI | Empenho, liquidação e pagamento | PTRES, número da emenda, NE, valores executados | Execução financeira detalhada por RP 6/RP 7 | Métricas de origem SIAFI não são equivalentes às de origem SIOP | Manual examinado; extração pendente |
| Siga Brasil | Emenda, pagamento e favorecido | Emenda número/ano, autor, Pago (inclui RP), município/UF do favorecido | Validar pagamento e favorecidos | O painel usa regras de associação de favorecido, empenho e PTRES, com exceções | Método documentado; consulta do caso pendente |
| Tesouro Transparente | Ordem bancária/repasse | OB, CNPJ, nome do favorecido, ente, ano/mês, tipo e valor | Conferir transferências para estados e municípios | Não cobre todas as modalidades; não traz código individual da emenda nas colunas descritas | Metadados examinados; CSV ainda não processado |
| Transferegov - Transferências Especiais | Emenda/plano de ação/pagamento | Identificadores próprios do módulo, parlamentar, ente, ano, situação | Estudar emendas Pix | Escopo restrito a transferências especiais | API e modelo identificados; extração pendente |
| IBGE | Município/ano | Código IBGE, população, PIB e indicadores | Normalização territorial e cálculo per capita | Indicadores têm periodicidades e conceitos próprios | Fonte identificada |
| Siconfi | Ente/conta/período | Código do ente, conta contábil, exercício e período | Indicadores fiscais e orçamentários locais | Exige seleção e harmonização de demonstrativos | API identificada |
| TSE | Candidato/eleição/localidade | Identificador de candidatura, partido, município, votação | Contexto eleitoral | Correspondência parlamentar-candidato exige harmonização | Fonte identificada |
| Câmara dos Deputados | Emenda/proposição/deputado/documento | Código de autor, número da emenda, proposição e documentos | Autoria e processo de elaboração do orçamento | Nem todos os dados de tramitação equivalem à execução | Espelho da emenda 27350020 localizado |
| Ipea | Estudo/publicação | Referência bibliográfica, período e unidade do estudo | Fundamentação e métodos | Não substitui bases administrativas primárias | Estudos identificados |
| TCU | Auditoria/acórdão/processo | Número de processo, acórdão e objeto | Controle, transparência e rastreabilidade | Fonte documental, não painel longitudinal de emendas | Fonte identificada |

### Conclusão do mapeamento

O levantamento das fontes está concluído em nível exploratório e documental. Foram identificadas as bases centrais, as fontes de validação, as fontes especializadas por modalidade e as bases complementares para cruzamentos territoriais, fiscais e eleitorais.

O caso da emenda 201527350020 demonstrou uma estratégia viável de ligação entre registros: código de emenda no Portal, número individual no espelho da CMO, classificação funcional-programática e localizador no SIOP, e nota de empenho/contrato de repasse no Diário Oficial da União. A identidade da emenda e a correspondência da programação estão documentadas. A composição entre modalidades de aplicação e a identificação integral dos pagamentos e favorecidos ainda precisam ser aprofundadas em documentos específicos.

Para a etapa seguinte da iniciação científica, recomenda-se não ampliar indiscriminadamente o número de fontes. A prioridade deve ser construir uma base integrada a partir do Portal da Transparência e do SIOP, usando SIAFI/Siga Brasil para conferir a execução financeira e selecionando IBGE, Siconfi e TSE somente conforme a pergunta de pesquisa que vier a ser definida com o orientador.

O levantamento não constitui ainda uma avaliação causal do efeito das emendas sobre desenvolvimento, nem define a pergunta final da pesquisa. Ele estabelece a infraestrutura de dados, as unidades de observação, os identificadores possíveis e as limitações que devem orientar a formulação do problema de pesquisa.


### Detalhamento dos documentos relacionados à emenda 201527350020 — página 1 de 2

Em consulta à lista "Documentos relacionados (17)" da página da emenda no Portal da Transparência, foram transcritos os dez registros exibidos na primeira página.

Dados gerais da consulta:
- Código da emenda: 201527350020;
- Autor: Acelino Popó;
- Exercício da emenda: 2015;
- Localidade: Muritiba - BA;
- Total informado pelo Portal: R$ 500.000,00 empenhados;
- Restos a pagar pagos informados no resumo: R$ 500.000,00.

Registros observados na página 1:

| Data | Fase | Documento | Favorecido | Valor |
|---|---|---|---|---:|
| 10/11/2015 | Empenho | 2015NE800752 | Caixa Econômica Federal - CNPJ 00.360.305/0001-04 | R$ 12.500,00 |
| 11/11/2015 | Empenho | 2015NE800349 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 487.500,00 |
| 31/12/2015 | Liquidação | 2015NS008619 | Não informado | R$ 0,00 |
| 31/12/2015 | Liquidação | 2015NS006533 | Campo de favorecido sem identificação inequívoca na transcrição | R$ 0,00 |
| 15/09/2017 | Liquidação | 2017NS003102 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 0,00 |
| 29/11/2017 | Liquidação | 2017NS006301 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 0,00 |
| 29/11/2017 | Pagamento | 2017OB801495 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 243.750,00 |
| 29/11/2017 | Pagamento | 2017OB801496 | Município de Muritiba - CNPJ 13.828.504/0001-46 | -R$ 243.750,00 |
| 29/11/2017 | Pagamento | 2017OB801494 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 243.750,00 |
| 30/11/2017 | Liquidação | 2017NS003379 | Não informado | R$ 0,00 |

A primeira página evidencia dois empenhos originais que somam exatamente R$ 500.000,00:
- R$ 487.500,00 em favor do Município de Muritiba;
- R$ 12.500,00 em favor da Caixa Econômica Federal.

A ordem bancária 2017OB801496 aparece com valor negativo de R$ 243.750,00. Não se deve classificá-la automaticamente como estorno ou cancelamento sem abrir o documento e verificar sua natureza. Os registros positivos 2017OB801495 e 2017OB801494, combinados com o registro negativo, não bastam para reconstituir toda a movimentação financeira, pois ainda há a segunda página da lista e o detalhamento dos documentos.

A soma dos empenhos por favorecido coincide com o valor total empenhado no resumo do Portal. Isso também esclarece a decomposição encontrada no SIOP: R$ 487.500,00 na modalidade 40, associada à transferência ao município, e R$ 12.500,00 na modalidade 90, associada à Caixa Econômica Federal. Essa correspondência de valores e modalidades é uma evidência adicional de integração entre as fontes; os números dos documentos do Portal constituem a próxima chave para rastrear a execução no SIAFI.

### Pendências da consulta documental

A lista contém 17 documentos, mas esta transcrição cobre apenas os dez registros da página 1 de 2. Faltam:
1. Transcrever os sete documentos da página 2.
2. Abrir os documentos de empenho 2015NE800752 e 2015NE800349 para verificar a descrição detalhada, PTRES e campos de classificação.
3. Abrir as ordens bancárias 2017OB801495, 2017OB801496 e 2017OB801494 para identificar a natureza dos valores positivos e negativo.
4. Expandir o convênio ou acordo relacionado para registrar número, objeto, vigência, valor e situação.
5. Reconciliar os documentos com o total de R$ 500.000,00 em restos a pagar pagos informado no resumo da emenda.

Situação: primeira página dos documentos transcrita; os sete registros restantes e o convênio ainda não foram examinados.


### Detalhamento dos documentos relacionados à emenda 201527350020 — página 2 de 2

Foi consultada a segunda página da lista "Documentos relacionados (17)" no Portal da Transparência. Foram observados os sete registros abaixo.

| Data | Fase | Documento | Favorecido | Valor |
|---|---|---|---|---:|
| 11/12/2017 | Liquidação | 2017NL000064 | Não informado | R$ 0,00 |
| 02/01/2019 | Pagamento | 2019OB800015 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 146.250,00 |
| 02/05/2019 | Pagamento | 2019OB801043 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 4.875,00 |
| 05/06/2019 | Pagamento | 2019OB801341 | Município de Muritiba - CNPJ 13.828.504/0001-46 | R$ 92.625,00 |
| 29/07/2019 | Pagamento | 2019OB800243 | Caixa Econômica Federal - CNPJ 00.360.305/0001-04 | R$ 249.433,67 |
| 29/07/2019 | Pagamento | 2019DF800210 | Caixa Econômica Federal - CNPJ 00.360.305/0001-04 | R$ 18.918,85 |
| 29/07/2019 | Liquidação | 2019NS000994 | Caixa Econômica Federal - CNPJ 00.360.305/0001-04 | R$ 0,00 |

#### Somas meramente descritivas dos registros de pagamento exibidos

Os três registros de pagamento em favor do Município de Muritiba em 2019 somam R$ 243.750,00.

Os dois registros de pagamento em favor da Caixa Econômica Federal em 2019 somam R$ 268.352,52.

A soma nominal dos cinco documentos classificados como "Pagamento" nesta segunda página é R$ 512.102,52. Esse valor não deve ser interpretado automaticamente como o total líquido pago da emenda: é necessário abrir os documentos, verificar a natureza de cada tipo documental e conferir eventuais cancelamentos, reversões, retenções ou vínculos com empenhos específicos.

A lista da primeira página também contém três documentos de pagamento de 2017, sendo um lançamento positivo de R$ 243.750,00, um negativo de R$ 243.750,00 e outro positivo de R$ 243.750,00. A existência do documento negativo reforça a necessidade de consultar o conteúdo e a situação de cada documento antes de calcular pagamentos líquidos.

Portanto, a informação resumida do Portal de R$ 500.000,00 em restos a pagar pagos não foi reconciliada apenas pela soma dos documentos exibidos nas duas páginas. A divergência deve permanecer como questão de validação documental, e não ser tratada como erro, duplicidade ou pagamento adicional sem examinar o SIAFI e os documentos originais.

#### Observação sobre os códigos documentais

Os registros com prefixos OB, NS, NL e DF são documentos de tipos diferentes. Em particular, OB é Ordem Bancária; documentos de arrecadação/retencão podem aparecer associados ao processo de pagamento sem representar transferência direta ao convenente. A classificação exata do registro `2019DF800210` deve ser verificada no detalhamento ou no documento SIAFI antes de somá-lo como valor transferido ao favorecido.

A distinção é metodologicamente importante: a fase "Pagamento" exibida na tabela do Portal não deve levar a presumir que todos os tipos de documento representam uma transferência bancária líquida ao mesmo destinatário. O Tesouro Nacional explica que a Ordem Bancária é o instrumento de transferência de recursos financeiros no SIAFI e que existem diferentes espécies de OB e documentos associados ao processo de pagamento.

### Situação da documentação da emenda de teste após a página 2

- Os 17 registros da lista de documentos foram transcritos entre as páginas 1 e 2.
- Foram identificados os dois empenhos originais de 2015, que somam R$ 500.000,00.
- Foram identificados documentos de liquidação e pagamento de 2017 e 2019.
- Os pagamentos e documentos de arrecadação/retencão ainda precisam ser reconciliados com o resumo de R$ 500.000,00 em restos a pagar pagos.
- A identificação e abertura do convênio/acordo relacionado ainda estão pendentes.
- A próxima etapa é abrir o convênio e, se disponível, consultar o detalhamento individual dos documentos 2015NE800752, 2015NE800349, 2017OB801496, 2019OB800243 e 2019DF800210.


### Convênio relacionado à emenda 201527350020

A expansão da seção "Convênios e outros acordos relacionados (1)" do Portal da Transparência apresentou um registro:

| Campo | Informação |
|---|---|
| Data de publicação | 07/12/2015 |
| Convenente | Município de Muritiba |
| Objeto | Construção do Estádio de Futebol do Distrito de São José do Itaporã, no município de Muritiba/BA - 1ª etapa |
| Número no Portal | 821152 |
| Valor | R$ 487.500,00 |

O valor e o objeto são compatíveis com o contrato de repasse mencionado no extrato do Diário Oficial da União, que registra R$ 487.500,00 de recursos da União para o Município de Muritiba, destinados à construção do estádio no Distrito de São José do Itaporã.

O extrato do DOU apresenta o identificador 1025443-39/2015/ME/CAIXA, enquanto a tela do Portal apresenta o número 821152. Esses números não são iguais e não devem ser tratados como o mesmo identificador sem consultar os metadados ou o detalhe do instrumento. A correspondência é sustentada, neste levantamento, pela coincidência de convenente, objeto, data aproximada e valor.

Fonte do extrato do DOU:
https://transparencia.mpf.mp.br/conteudo/diarios-e-boletins/diario-oficial-da-uniao-1/2015/dou3_2015_12_07.pdf#page=88

### Consolidação documental do caso de teste

Com a consulta da segunda página dos documentos e a expansão do convênio relacionado, foram obtidos:
- 2 empenhos de 2015, totalizando R$ 500.000,00;
- 7 documentos de liquidação, com valores apresentados como R$ 0,00;
- 8 documentos classificados pelo Portal na fase "Pagamento", incluindo o documento `2019DF800210`;
- 1 convênio relacionado, no valor de R$ 487.500,00, em favor do Município de Muritiba.

A soma dos dois empenhos originais é exatamente R$ 500.000,00: R$ 487.500,00 em favor do Município de Muritiba e R$ 12.500,00 em favor da Caixa Econômica Federal.

O convênio de R$ 487.500,00 corresponde ao empenho `2015NE800349` em favor do Município de Muritiba e ao item positivo do SIOP na modalidade 40 - Transferências a Municípios. O empenho de R$ 12.500,00 em favor da Caixa Econômica Federal coincide com o item positivo do SIOP na modalidade 90 - Aplicações Diretas.

A lista de documentos mostra pagamentos ao município em 2017 e 2019. Na primeira página, os documentos de 2017 incluem duas ordens bancárias de R$ 243.750,00 e um lançamento negativo de R$ 243.750,00. Na segunda página, os pagamentos ao município totalizam R$ 243.750,00. A soma líquida dos documentos positivos e negativos apresentados em favor do município é compatível com R$ 487.500,00, que é o valor do convênio.

A lista também apresenta documentos em favor da Caixa Econômica Federal em 2019, incluindo `2019OB800243` de R$ 249.433,67 e `2019DF800210` de R$ 18.918,85. Esses valores não devem ser somados automaticamente ao valor do convênio municipal nem interpretados como pagamentos adicionais da emenda sem consultar o conteúdo dos documentos e a natureza dos lançamentos. O documento de tipo DF, em particular, precisa de classificação antes de ser tratado como transferência a favorecido.

O resumo da emenda informa R$ 500.000,00 em restos a pagar pagos. A documentação exibida permite relacionar a parcela de R$ 487.500,00 ao convênio municipal e à programação orçamentária, mas a conciliação completa dos documentos em favor da Caixa e do total informado no resumo ainda não foi demonstrada. A confirmação depende de abrir os documentos no Portal/SIAFI e verificar a espécie documental, a ordem bancária efetivamente liquidada, eventuais estornos e o vínculo com o PTRES.

### Encerramento da coleta documental do caso

A coleta do resumo da emenda, dos 17 documentos listados e do convênio relacionado foi concluída a partir das telas do Portal da Transparência fornecidas nesta pesquisa.

A conciliação financeira detalhada permanece parcialmente pendente. Não se deve declarar que os valores individuais de todos os documentos explicam integralmente o total de R$ 500.000,00 em restos a pagar pagos até que a natureza dos documentos e os lançamentos de estorno/reemissão tenham sido conferidos.
