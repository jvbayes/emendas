# Dados

Esta pasta reúne os arquivos de dados utilizados no projeto. Os arquivos originais devem ser preservados em `brutos/`; eventuais versões tratadas, quando existirem, deverão ser armazenadas separadamente.

## Arquivo disponível

### `brutos/siop_rp6_2015.csv`

- **Fonte:** consulta SPARQL aos dados abertos do SIOP.
- **Exercício:** 2015.
- **Conteúdo:** itens de despesa classificados como RP 6 (emendas individuais), com identificadores dos itens, classificações orçamentárias e valores.
- **Tamanho no repositório:** aproximadamente 20,6 MB.
- **Consulta utilizada:** [`consulta_siop_rp6_2015.rq`](../scripts/consulta_siop_rp6_2015.rq).

**Atenção:** os registros do arquivo são itens de despesa orçamentária, não uma linha por emenda individual. A URI presente no conjunto identifica o item de despesa e não deve ser usada como código da emenda.

Até o momento, este é o arquivo bruto de dados extraído e versionado no repositório. As demais bases foram identificadas ou consultadas em caráter exploratório, mas ainda não foram incorporadas como conjuntos de dados tratados.
