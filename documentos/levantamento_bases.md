# Levantamento de bases de dados

## 1. Finalidade e situação do trabalho

Este documento sintetiza o mapeamento de fontes públicas realizado até aqui para o projeto sobre emendas parlamentares. O objetivo desta etapa foi identificar quais bases existem, que informações oferecem, quais unidades de observação utilizam, quais identificadores podem permitir cruzamentos e quais limitações precisam ser consideradas.

**O projeto ainda está em fase exploratória.** A pergunta de pesquisa, o recorte territorial e temporal, as hipóteses e o método não estão fechados. A definição desses elementos deve ocorrer após a avaliação do orientador.

O registro detalhado de todas as consultas e observações foi preservado em [historico_levantamento.md](historico_levantamento.md). O teste com uma emenda específica está organizado separadamente em [caso_teste_emenda_201527350020.md](caso_teste_emenda_201527350020.md).

## 2. Fontes principais

### 2.1. Portal da Transparência

**Acesso:** [Painel de emendas](https://portaldatransparencia.gov.br/emendas) · [Dicionário de dados](https://portaldatransparencia.gov.br/dicionario-de-dados-emendas-parlamentares)

O Portal permite consultar informações em três perspectivas principais:

| Visão | Informações identificadas | Unidade observada |
|---|---|---|
| Por emenda | Ano, tipo, autor, número e código da emenda, localidade, função, subfunção, programa, ação, plano orçamentário, empenhado, liquidado, pago e restos a pagar | Emenda |
| Por favorecido | Favorecido, natureza jurídica, tipo de emenda, UF, município, código da emenda, autor e valor recebido | Favorecido relacionado à emenda |
| Por documento | Código da emenda, autor, ano, favorecido, UF/município, localidade de aplicação, classificação da despesa, número e valor do documento, convênio e fase da despesa | Documento de despesa |

O Portal apresenta registros identificáveis de emendas a partir de 2014. Uma mesma emenda pode estar associada a mais de um favorecido, documento ou município. Portanto, a escolha da unidade de observação precisa ser feita de acordo com a pergunta de pesquisa.

**Recursos adicionais identificados:**
- [Download de dados](https://portaldatransparencia.gov.br/download-de-dados)
- [Download de emendas parlamentares](https://portaldatransparencia.gov.br/download-de-dados/emendas-parlamentares)
- [Download de documentos de emendas](https://portaldatransparencia.gov.br/download-de-dados/emendas-parlamentares-documentos)
- [Documentação da API](https://api.portaldatransparencia.gov.br/swagger-ui/index.html)

Foram identificados recursos de API para emendas, documentos, favorecidos, convênios e transferências especiais. A extração sistemática dessas rotas ainda precisa ser avaliada e executada.

### 2.2. SIOP — Sistema Integrado de Planejamento e Orçamento

**Acesso:** [Dados abertos do orçamento](https://orcamento.dados.gov.br/siopdoc/doku.php/acesso_publico:dados_abertos) · [Dados abertos de emendas](https://orcamento.dados.gov.br/siopdoc/doku.php/acesso_publico:emendas_parlamentares_dados_abertos) · [Painel de emendas individuais](https://orcamento.dados.gov.br/siopdoc/doku.php/acesso_publico:emendas_individuais) · [Editor SPARQL](https://www1.siop.planejamento.gov.br/sparql/)

O SIOP disponibiliza dados orçamentários em RDF, consultáveis por SPARQL, além de painéis com informações agregadas e detalhadas do orçamento e das emendas. O levantamento identificou dados de RP 6 (emendas individuais) a partir de 2014 e de RP 7 (emendas de bancada estadual) a partir de 2017.

**Extração já realizada:** foi feita uma consulta exploratória para 2015 e exportado o arquivo [siop_rp6_2015.csv](../dados/brutos/siop_rp6_2015.csv). A consulta geral identificou 402.756 itens de despesa no grafo de 2015, dos quais 23.991 estavam classificados como RP 6. Esses 23.991 registros são **itens de despesa orçamentária**, não 23.991 emendas distintas.

O arquivo contém identificadores dos itens e classificações orçamentárias, como órgão, unidade orçamentária, função, subfunção, programa, ação, localizador, modalidade de aplicação, GND, resultado primário e valores de orçamento e execução. O identificador URI é próprio do item de despesa e não deve ser tratado como código individual da emenda.

**Distinção importante entre consultas e métricas do SIOP:**
- A origem **EMENDAS/SIOP**, com a métrica de emenda aprovada/dotação atual, permite examinar a dimensão orçamentária por número de emenda.
- A origem **SIAFI** é relevante para examinar a execução financeira, incluindo valores empenhados, liquidados e pagos.
- Os dados RDF extraídos neste projeto são registros de itens orçamentários. Não devem ser confundidos com uma extração individualizada de emendas.

O painel de 2015 também foi explorado com filtro RP 6. Foram observados valores agregados por tipo de autor, região, UF e partido. Para o Piauí, o painel apresentou R$ 212.219.800,00 no recorte consultado. Esses resultados são agregados e não equivalem a uma lista municipal de emendas.

### 2.3. Siga Brasil — Senado Federal

**Acesso:** [Painel Siga Brasil — Emendas](https://www9qs.senado.leg.br/extensions/Siga_Brasil_Emendas/Siga_Brasil_Emendas.html) · [Tutorial sobre pagamentos de emendas](https://www12.senado.leg.br/noticias/materias/2025/12/01/como-monitorar-os-pagamentos-das-emendas-parlamentares)

O painel permite consultar valores pagos, inclusive restos a pagar, e informações sobre favorecidos. Foi identificado como fonte potencial para validar a execução financeira e relacionar pagamentos a emendas. O procedimento de associação entre pagamento, empenho, PTRES e favorecido possui regras próprias e possíveis exceções.

**Situação:** documentação e forma de consulta examinadas; a consulta individual do caso de teste ainda não foi concluída.

## 3. Fontes complementares identificadas

| Fonte | Conteúdo relevante | Possível função no projeto | Situação do levantamento |
|---|---|---|---|
| [Tesouro Transparente — emendas individuais e de bancada](https://www.tesourotransparente.gov.br/ckan/dataset/emendas-parlamentares-individuais-e-de-bancada) | Registros de ordens bancárias e repasses a estados, municípios e DF; série a partir de janeiro de 2015, com atualização mensal | Conferência de transferências financeiras a entes subnacionais | Metadados examinados; arquivo ainda não processado. Não apresenta, nas variáveis descritas, código individual de cada emenda e não cobre todas as modalidades de execução |
| [Transferegov — API pública](https://api-publica.transferegov.gestao.gov.br/) | Dados de instrumentos e transferências especiais | Exploração específica das emendas de transferência especial (emendas Pix) | API e documentação identificadas; extração pendente |
| [IBGE/SIDRA](https://sidra.ibge.gov.br/) | População, PIB municipal e PIB per capita | Caracterização e harmonização territorial dos municípios | Fonte identificada; variáveis e séries ainda não selecionadas |
| [Siconfi — Tesouro Nacional](https://siconfi.tesouro.gov.br/) | DCA, RREO, RGF e outras informações fiscais e contábeis dos entes | Caracterização fiscal dos municípios e estados | API identificada; extração e seleção de indicadores pendentes |
| [TSE — Dados Abertos](https://dadosabertos.tse.jus.br/) | Candidaturas, partidos, eleições e votação | Contexto eleitoral, caso seja pertinente à pergunta de pesquisa | Fonte identificada; integração ainda não realizada |
| [Câmara dos Deputados — Dados Abertos](https://dadosabertos.camara.leg.br/swagger/api.html) e documentos da CMO | Autoria, documentos orçamentários, emendas e tramitação legislativa | Conferência da identificação e do processo de elaboração da emenda | Documento oficial da emenda usada no caso de teste localizado |
| [Ipea — Repositório](https://repositorio.ipea.gov.br/) | Estudos, relatórios e referências sobre emendas e políticas públicas | Revisão da literatura e identificação de abordagens já utilizadas | Fonte de estudos identificada; não é base administrativa primária de execução |
| [TCU](https://portal.tcu.gov.br/) | Auditorias, acórdãos e documentos de controle | Contextualização de transparência, rastreabilidade e fiscalização | Fonte documental identificada; não é painel longitudinal de emendas |

## 4. Possibilidades e limites de integração

O levantamento identificou um conjunto de informações complementares, mas ainda não uma chave única que integre automaticamente todas as fontes.

| Fonte | Unidade de observação predominante | Identificadores ou variáveis úteis | Principal cuidado |
|---|---|---|---|
| Portal — consulta por emenda | Emenda | Código, número/ano, autor, localidade | Uma emenda pode se desdobrar em vários documentos, favorecidos ou localidades |
| Portal — documentos | Documento de despesa | Código da emenda, número do documento, fase e favorecido | A relação entre emenda e documento pode ser de um para muitos |
| SIOP — RDF/SPARQL | Item de despesa orçamentária | URI, RP, órgão, ação, localizador e valores | URI identifica o item, não a emenda |
| SIOP — painel/BI | Emenda ou agregação, conforme consulta e métrica | Número da emenda, autor, ação, localizador, origem dos dados | É preciso distinguir orçamento aprovado de execução financeira |
| SIAFI/Siga Brasil | Documento de execução/pagamento e favorecido | PTRES, empenho, ordem bancária, emenda e favorecido | Associações e documentos precisam ser conferidos; pagamentos e restos a pagar não são medidas intercambiáveis |
| Tesouro Transparente | Ordem bancária/repasse | OB, CNPJ, favorecido, ente e período | Cobertura restrita aos repasses contemplados pelo conjunto de dados |

O caso de teste organizado em [documento próprio](caso_teste_emenda_201527350020.md) mostrou que é possível relacionar registros usando código/número de emenda, autor, funcional-programática, localizador, modalidade de aplicação, valores e documentos oficiais. Essa correspondência, contudo, não resolveu toda a conciliação dos pagamentos.

## 5. Estado consolidado do levantamento

| Atividade | Situação |
|---|---|
| Identificação das principais fontes administrativas | Realizada em nível exploratório |
| Mapeamento das consultas por emenda, favorecido e documento no Portal | Realizado |
| Consulta SPARQL do SIOP para RP 6 de 2015 | Realizada |
| Exportação do CSV RP 6 de 2015 | Realizada |
| Exploração do painel agregado do SIOP para 2015 | Realizada |
| Identificação de fontes de pagamento e transferência | Realizada em nível documental |
| Identificação de fontes municipais, fiscais e eleitorais | Realizada em nível preliminar |
| Teste de correspondência de uma emenda entre fontes | Realizado parcialmente, com identificação documental consistente |
| Extração sistemática das demais bases | Pendente |
| Construção de base integrada | Pendente |
| Conciliação completa dos documentos de pagamento do caso de teste | Pendente |
| Definição da pergunta, recorte e estratégia de análise | Em aberto para avaliação do orientador |

## 6. Pontos que dependem de orientação

O levantamento foi organizado para permitir que o orientador avalie a viabilidade das fontes e indique a direção da pesquisa. Permanecem em aberto, entre outros pontos:

- Qual problema e pergunta de pesquisa devem orientar o trabalho.
- Qual será o universo territorial: nacional, estadual ou outro recorte.
- Qual período é adequado à disponibilidade e comparabilidade das fontes.
- Quais tipos de emendas devem ser contemplados.
- Qual unidade de observação deve ser utilizada.
- Quais bases são realmente necessárias para responder à pergunta escolhida.
- Quais variáveis e procedimentos de análise são compatíveis com os dados e com o estágio do projeto.

Nenhuma dessas decisões é apresentada aqui como definida.

## 7. Síntese

O trabalho já identificou fontes para observar a identificação das emendas, a programação orçamentária, a execução financeira, os favorecidos e características dos entes subnacionais. Também foi feita uma primeira extração do SIOP e um teste de correspondência documental entre diferentes sistemas.

O principal resultado desta etapa é o mapeamento das fontes, de suas unidades de observação, dos identificadores disponíveis e de suas limitações. A seleção da pergunta de pesquisa e o aprofundamento das bases devem ocorrer após a avaliação do orientador.
