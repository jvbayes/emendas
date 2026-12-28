# Scripts e consultas

Os arquivos desta pasta contêm consultas SPARQL utilizadas na exploração dos dados abertos do SIOP. São consultas de extração e verificação; não representam, por si só, uma rotina completa de tratamento ou análise estatística.

| Arquivo | Finalidade | Resultado relacionado |
|---|---|---|
| [`consulta_siop_rp6_2015.rq`](consulta_siop_rp6_2015.rq) | Consulta dos itens de despesa de 2015 classificados como RP 6 | [`dados/brutos/siop_rp6_2015.csv`](../dados/brutos/siop_rp6_2015.csv) |
| [`consulta_siop_teste_emenda_201527350020.rq`](consulta_siop_teste_emenda_201527350020.rq) | Consulta exploratória para localizar itens relacionados à emenda de teste, com filtros de classificação orçamentária e localizador | [Caso de teste](../documentos/caso_teste_emenda_201527350020.md) |

As consultas podem ser abertas em um editor SPARQL compatível com o endpoint público do SIOP: https://www1.siop.planejamento.gov.br/sparql/.

Os resultados dependem da disponibilidade e da versão dos dados no endpoint. Para reproduzir uma extração, registre os filtros utilizados, a data da consulta e o arquivo exportado.
