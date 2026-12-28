# Emendas parlamentares — projeto de iniciação científica

Este repositório reúne o levantamento exploratório de bases públicas sobre emendas parlamentares, consultas realizadas, arquivos extraídos e testes iniciais de correspondência entre fontes.

**Etapa atual:** mapeamento e avaliação das fontes de dados. A pergunta de pesquisa, o recorte territorial e temporal, as hipóteses e a estratégia metodológica ainda não foram definidos. Esses pontos permanecem em aberto para discussão com o orientador.

## Por onde começar

A leitura recomendada é:

1. **[Levantamento das bases](documentos/levantamento_bases.md)** — síntese organizada das fontes consultadas, informações disponíveis, limitações e situação de cada base.
2. **[Caso de teste: emenda 201527350020](documentos/caso_teste_emenda_201527350020.md)** — demonstração do cruzamento exploratório entre Portal da Transparência, CMO, SIOP e Diário Oficial da União.
3. **[Histórico integral do levantamento](documentos/historico_levantamento.md)** — registro detalhado acumulado durante a exploração, preservado para consulta e rastreabilidade. Algumas notas intermediárias registram etapas anteriores; para a situação consolidada, consulte os dois documentos anteriores.

## Estrutura do repositório

```text
emendas/
├── README.md
├── dados/
│   ├── README.md
│   └── brutos/
│       └── siop_rp6_2015.csv
├── documentos/
│   ├── levantamento_bases.md
│   ├── caso_teste_emenda_201527350020.md
│   └── historico_levantamento.md
├── scripts/
│   ├── README.md
│   ├── consulta_siop_rp6_2015.rq
│   └── consulta_siop_teste_emenda_201527350020.rq
└── resultados/
    └── README.md
```

## O que já foi feito

- Foram identificadas e examinadas fontes públicas sobre orçamento, emendas, execução financeira e favorecidos.
- Foi realizada uma extração exploratória de itens RP 6 do orçamento de 2015 no SIOP, armazenada em `dados/brutos/`.
- Foram examinados dados agregados do painel de emendas individuais do SIOP para 2015.
- Foram identificadas bases complementares para transferências, pagamentos, características municipais, dados fiscais e contexto eleitoral.
- Foi realizado um teste documental com uma emenda de 2015 para verificar se registros de diferentes fontes poderiam ser relacionados.

## O que ainda não está definido ou concluído

- A pergunta de pesquisa e o recorte do estudo dependem da avaliação e orientação do professor.
- Ainda não existe uma base integrada final.
- Nem todas as fontes identificadas foram baixadas ou tratadas.
- O teste de uma emenda demonstrou correspondências relevantes, mas não resolveu toda a conciliação dos documentos de pagamento.
- Ainda não foram produzidas análises estatísticas finais nem estimativas de efeitos.

## Cuidados na leitura dos dados

As fontes não possuem necessariamente a mesma unidade de observação. Um item de despesa do SIOP não é automaticamente uma emenda; uma emenda pode estar relacionada a vários documentos, favorecidos ou localidades; e documentos classificados na fase de pagamento não devem ser somados sem verificar sua natureza. Essas diferenças estão detalhadas nos documentos de levantamento e no caso de teste.

O conteúdo deste repositório é exploratório e documental. Não apresenta, neste estágio, conclusão causal sobre os efeitos das emendas parlamentares.
