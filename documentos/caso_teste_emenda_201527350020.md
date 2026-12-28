# Caso de teste de integração — emenda 201527350020

## 1. Objetivo do teste

Foi selecionada uma emenda individual de 2015 no Portal da Transparência para verificar se informações de diferentes fontes poderiam ser relacionadas por identificadores, classificação orçamentária, localidade, valores e documentos oficiais.

O caso é um teste de correspondência entre bases. Não constitui uma amostra representativa nem uma análise dos efeitos da emenda.

## 2. Identificação no Portal da Transparência

**[Página da emenda no Portal](https://portaldatransparencia.gov.br/emendas/detalhe?codigoEmenda=201527350020&codigoTipoEmenda=2)**

| Campo | Informação |
|---|---|
| Código no Portal | 201527350020 |
| Exercício | 2015 |
| Autor | Acelino Popó |
| Número da emenda | 20 |
| Tipo | Emenda individual — transferência com finalidade definida |
| Localidade | Muritiba — BA |
| Valor empenhado | R$ 500.000,00 |
| Valor liquidado | R$ 0,00 |
| Valor pago no exercício, conforme resumo | R$ 0,00 |
| Restos a pagar pagos, conforme resumo | R$ 500.000,00 |
| Função | 27 — Desporto e lazer |
| Subfunção | 812 — Desporto comunitário |
| Programa | 2035 |
| Ação | 5450 |
| Plano orçamentário | 0000 |

O valor pago no exercício e os restos a pagar pagos aparecem em campos distintos. Portanto, o valor de R$ 0,00 em pagamento no exercício não deve ser interpretado isoladamente como ausência de desembolso posterior.

## 3. Correspondência com o documento da CMO

O relatório setorial da Comissão Mista de Orçamento identifica a emenda **27350020**, de Acelino Popó, com:
- localizador Muritiba–BA;
- funcional programática 27.812.2035.5450.2195;
- GND 4;
- modalidade de aplicação 40;
- RP 6;
- valor aprovado de R$ 500.000,00.

**Documento:** [Relatório de emendas individuais da CMO — 2015, página 20](https://www.camara.leg.br/internet/comissao/index/mista/orca/orcamento/or2015/emendas/despesa/ANDRELUF_AV_LOA_AUTOR2_2735.pdf#page=20).

O código apresentado no documento da CMO e o código completo apresentado no Portal têm formatos diferentes. A correspondência foi verificada pelo exercício, autor, número, localidade, programação e valor; os códigos não devem ser tratados como se fossem literalmente idênticos.

## 4. Correspondência com a consulta do SIOP

Foi executada uma consulta SPARQL ao grafo orçamentário de 2015, filtrando RP 6 e a classificação correspondente à emenda: função 27, subfunção 812, programa 2035, ação 5450 e localizador Muritiba.

Foram encontrados quatro itens de despesa:

| Item SIOP | Modalidade de aplicação | GND | Valor empenhado |
|---|---:|---:|---:|
| 210047 | 40 — Transferências a municípios | 4 | R$ 487.500,00 |
| 297287 | 90 — Aplicações diretas | 4 | R$ 12.500,00 |
| 370318 | 90 — Aplicações diretas | 4 | R$ 0,00 |
| 385917 | 40 — Transferências a municípios | 4 | R$ 0,00 |

Os dois valores positivos somam R$ 500.000,00. A combinação de exercício, RP, função, subfunção, programa, ação, localizador e valor é consistente com a identificação da emenda.

Há, entretanto, uma diferença que precisa ser preservada: o documento da CMO registra os R$ 500.000,00 na modalidade de aplicação 40; a consulta de execução do SIOP apresenta R$ 487.500,00 na modalidade 40 e R$ 12.500,00 na modalidade 90. A soma coincide, mas a distribuição por modalidade não é a mesma.

Também foi observada diferença na descrição textual do programa entre fontes, embora o código seja 2035. Para comparações, devem ser preservados os códigos e as descrições originais de cada sistema, sem presumir que rótulos diferentes sejam equivalentes sem verificação.

## 5. Correspondência com o Diário Oficial da União e o convênio

O extrato do Diário Oficial da União de 7 de dezembro de 2015 registra:
- contrato de repasse **1025443-39/2015/ME/CAIXA**;
- convenente: Município de Muritiba;
- objeto: construção do Estádio de Futebol do Distrito de São José do Itaporã;
- recursos da União: R$ 487.500,00;
- programa de trabalho: 27812203554502195;
- nota de empenho: 2015NE800349, de 11/11/2015;
- contrapartida municipal: R$ 7.500,00.

**Fonte:** [Diário Oficial da União — 7 de dezembro de 2015, página 88](https://transparencia.mpf.mp.br/conteudo/diarios-e-boletins/diario-oficial-da-uniao-1/2015/dou3_2015_12_07.pdf#page=88).

O Portal da Transparência apresenta um convênio relacionado à emenda:

| Campo | Informação |
|---|---|
| Data de publicação | 07/12/2015 |
| Convenente | Município de Muritiba |
| Objeto | Construção do estádio de futebol do Distrito de São José do Itaporã, 1ª etapa |
| Número apresentado no Portal | 821152 |
| Valor | R$ 487.500,00 |

O número 821152, apresentado pelo Portal, é diferente do identificador 1025443-39/2015/ME/CAIXA, apresentado no DOU. Eles não devem ser tratados como o mesmo identificador sem documentação adicional. A relação entre os registros é sustentada pela coincidência de convenente, objeto, data e valor.

## 6. Documentos de execução listados no Portal

A página da emenda apresenta 17 documentos relacionados: 2 empenhos, 7 documentos de liquidação e 8 registros classificados pelo Portal na fase de pagamento.

### Empenhos

| Data | Documento | Favorecido | Valor |
|---|---|---|---:|
| 10/11/2015 | 2015NE800752 | Caixa Econômica Federal | R$ 12.500,00 |
| 11/11/2015 | 2015NE800349 | Município de Muritiba | R$ 487.500,00 |

Os dois empenhos somam R$ 500.000,00. O empenho em favor do município corresponde ao valor do convênio e ao item positivo do SIOP na modalidade 40. O empenho em favor da Caixa coincide com o item positivo de R$ 12.500,00 na modalidade 90.

### Liquidações

| Data | Documento | Favorecido indicado no Portal | Valor |
|---|---|---|---:|
| 31/12/2015 | 2015NS008619 | Não informado | R$ 0,00 |
| 31/12/2015 | 2015NS006533 | Não identificado de forma inequívoca na transcrição | R$ 0,00 |
| 15/09/2017 | 2017NS003102 | Município de Muritiba | R$ 0,00 |
| 29/11/2017 | 2017NS006301 | Município de Muritiba | R$ 0,00 |
| 30/11/2017 | 2017NS003379 | Não informado | R$ 0,00 |
| 11/12/2017 | 2017NL000064 | Não informado | R$ 0,00 |
| 29/07/2019 | 2019NS000994 | Caixa Econômica Federal | R$ 0,00 |

### Registros classificados como pagamento

| Data | Documento | Favorecido | Valor |
|---|---|---|---:|
| 29/11/2017 | 2017OB801495 | Município de Muritiba | R$ 243.750,00 |
| 29/11/2017 | 2017OB801496 | Município de Muritiba | -R$ 243.750,00 |
| 29/11/2017 | 2017OB801494 | Município de Muritiba | R$ 243.750,00 |
| 02/01/2019 | 2019OB800015 | Município de Muritiba | R$ 146.250,00 |
| 02/05/2019 | 2019OB801043 | Município de Muritiba | R$ 4.875,00 |
| 05/06/2019 | 2019OB801341 | Município de Muritiba | R$ 92.625,00 |
| 29/07/2019 | 2019OB800243 | Caixa Econômica Federal | R$ 249.433,67 |
| 29/07/2019 | 2019DF800210 | Caixa Econômica Federal | R$ 18.918,85 |

Os três registros de 2019 em favor do município somam R$ 243.750,00. Os registros de 2017 em favor do município, considerados com seus sinais, também resultam em R$ 243.750,00. A soma dessas parcelas é compatível com os R$ 487.500,00 do convênio municipal.

Os documentos de 2019 em favor da Caixa somam nominalmente R$ 268.352,52. Não devem ser adicionados automaticamente ao valor transferido ao município: é necessário verificar a natureza e o vínculo de cada documento. Em particular, o registro 2019DF800210 não deve ser tratado como transferência bancária direta sem exame do documento original.

## 7. O que o teste permite concluir — e o que não permite

**Correspondências sustentadas pelos registros consultados:**
- a identificação da emenda no Portal é consistente com o documento da CMO;
- a classificação funcional-programática e o localizador são consistentes com os itens encontrados no SIOP;
- os valores positivos encontrados no SIOP somam R$ 500.000,00;
- o empenho de R$ 487.500,00 em favor do Município de Muritiba é consistente com o convênio e com o contrato de repasse publicado no DOU;
- os pagamentos listados em favor do município, considerados os lançamentos positivos e negativos, são compatíveis com o valor de R$ 487.500,00 do convênio.

**Pendências e limites:**
- a conciliação integral dos R$ 500.000,00 indicados pelo Portal como restos a pagar pagos não foi demonstrada;
- a natureza dos documentos em favor da Caixa precisa ser conferida no detalhamento do SIAFI;
- o registro 2019DF800210 precisa de classificação documental antes de ser somado como transferência;
- a consulta individual ao Siga Brasil para conferir pagamento e favorecido ainda não foi concluída;
- a correspondência de um caso não demonstra que o mesmo procedimento funcione automaticamente para todas as emendas.

## 8. Arquivos relacionados no repositório

- [Consulta SPARQL geral de RP 6 em 2015](../scripts/consulta_siop_rp6_2015.rq)
- [Consulta SPARQL do caso de teste](../scripts/consulta_siop_teste_emenda_201527350020.rq)
- [CSV extraído do SIOP](../dados/brutos/siop_rp6_2015.csv)
- [Levantamento consolidado das bases](levantamento_bases.md)
- [Registro integral das consultas](historico_levantamento.md)

**Síntese:** o teste documenta uma correspondência consistente entre Portal, CMO, SIOP e DOU para a identificação da emenda e de parte de sua execução. A conciliação financeira de todos os documentos permanece incompleta.
