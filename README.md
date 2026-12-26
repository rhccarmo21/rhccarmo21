<h1 align="center">Roberto da Cunha</h1>

<p align="center">
  <strong>Public Management &nbsp;·&nbsp; Public Finance &nbsp;·&nbsp; Data Science &nbsp;·&nbsp; Applied AI</strong>
</p>

<p align="center">
  <a href="#english">English</a> &nbsp; / &nbsp; <a href="#português">Português</a> &nbsp; / &nbsp; <a href="#portfolio">Research portfolio · 96</a> &nbsp; / &nbsp; <a href="software/README.md">Software</a> &nbsp; / &nbsp; <a href="https://github.com/rhccarmo21?tab=repositories">Repositories</a>
</p>

## English

I use data science to study how governments spend public money and how the choice of indicators shapes policy decisions. My current focus is **municipal budgeting in Brazil**.

I hold a degree in Public Management and a postgraduate specialization in Data Science and Big Data. My background in IT operations informs how I document data sources, test software and check whether results can be reproduced.

### [Budget priorities in Brazilian state capitals](https://github.com/rhccarmo21/brazilian-capital-budget-priorities)

> **How much can a city’s ranking by spending per resident change when only the population estimate changes?**

The study compares expenditure across Brazil’s 26 state capitals in 2024. It measures each government function’s share of total liquidated expenditure, then recalculates spending per resident using population figures from IBGE and municipal accounts filed with the Brazilian Treasury (SICONFI/DCA).

- [Data processing](https://github.com/rhccarmo21/brazilian-capital-budget-priorities/blob/main/scripts/build_capital_analytics.py) · Python, decimal arithmetic and PyArrow for fiscal reconciliation and Parquet output.
- [Comparative analysis](https://github.com/rhccarmo21/brazilian-capital-budget-priorities/blob/main/scripts/compare_capitals.py) · Rank changes, weighted averages and Pearson and Spearman correlations, and charts in Matplotlib.
- [Reproduction guide](https://github.com/rhccarmo21/brazilian-capital-budget-priorities/blob/main/docs/REPRODUCTION.md) · The project reports 35 passing tests and 25 byte-identical files on a second computer. The public `pytest` suite uses sample data. Full reproduction requires archived inputs.

#### [Capital Budget Explorer](https://github.com/rhccarmo21/capital-budget-explorer)

This local application lets readers explore spending by region and function. It offers a standalone HTML interface and a local HTTP API. Final validation is underway.

### More selected work

#### [Electricity Access Ranking](https://github.com/rhccarmo21/electricity-access-ranking)

**Where is the access gap greatest?** In 2024, South Sudan had the lowest access rate (5.4%), while Nigeria had the most people without electricity (87.2 million). [Python analysis](https://github.com/rhccarmo21/electricity-access-ranking/blob/main/src/analyze.py)

#### [Education, Public Spending and Development](https://github.com/rhccarmo21/education-public-spending-development)

**How are education spending, secondary enrollment and economic development related?** The panel uses World Bank data and spans 217 economies from 2000 to 2023. Comparisons use common periods and preserve missing values.

#### [Public Policy Intelligence](https://github.com/rhccarmo21/public-policy-intelligence)

**How can a fiscal assistant check its answers?** This prototype combines lexical retrieval, structured queries, a local language model and deterministic checks. Evaluation is limited to developer-designed cases.

#### [Municipal Spending Comparator](https://github.com/rhccarmo21/municipal-spending-comparator)

**When are local spending profiles comparable?** The proposed method aligns fiscal classifications and population denominators. Public verification of the implementation is pending.

---

**Research practice** · I use AI assistance in development, analysis and documentation. Each project describes its scope and the evidence available for review.

---

## Português

Uso Ciência de Dados para investigar como os governos aplicam os recursos públicos e como a escolha dos indicadores influencia decisões de política pública. Meu foco atual é o **orçamento municipal brasileiro**.

Sou graduado em Gestão Pública, pós-graduado em Ciência de Dados e Big Data e tenho experiência em operações de TI. Essa experiência orienta a forma como documento as fontes, testo o software e verifico se os resultados podem ser reproduzidos.

### [Prioridades orçamentárias das capitais brasileiras](https://github.com/rhccarmo21/brazilian-capital-budget-priorities)

> **Quanto pode mudar a posição de uma capital no ranking de despesas por habitante se trocarmos apenas a estimativa de população?**

O estudo compara as despesas das 26 capitais estaduais em 2024. Calcula a participação de cada função de governo na despesa total liquidada e refaz o cálculo por habitante com duas referências populacionais, a do IBGE e a informada na Declaração das Contas Anuais (DCA) do SICONFI.

- [Processamento dos dados](https://github.com/rhccarmo21/brazilian-capital-budget-priorities/blob/main/scripts/build_capital_analytics.py) · Conciliação fiscal em Python, cálculos monetários com Decimal e gravação de arquivos Parquet com PyArrow.
- [Análise comparativa](https://github.com/rhccarmo21/brazilian-capital-budget-priorities/blob/main/scripts/compare_capitals.py) · Mudanças de posição no ranking, médias ponderadas, correlações de Pearson e Spearman e gráficos com Matplotlib.
- [Guia de reprodução](https://github.com/rhccarmo21/brazilian-capital-budget-priorities/blob/main/docs/REPRODUCTION.md) · O projeto registra 35 testes aprovados e 25 arquivos reproduzidos de forma idêntica em um segundo computador. Os testes públicos com `pytest` usam amostras. A reprodução integral depende dos arquivos originais preservados.

#### [Capital Budget Explorer](https://github.com/rhccarmo21/capital-budget-explorer)

A aplicação permite explorar os dados do estudo por região e função de governo. Está em validação final e oferece uma versão em HTML independente e outra com API HTTP local.

### Outros trabalhos selecionados

#### [Acesso à eletricidade](https://github.com/rhccarmo21/electricity-access-ranking)

**Onde o déficit é maior?** Em 2024, o Sudão do Sul teve a menor taxa de acesso (5,4%) e a Nigéria, o maior número de pessoas sem eletricidade (87,2 milhões). [Análise em Python](https://github.com/rhccarmo21/electricity-access-ranking/blob/main/src/analyze.py)

#### [Educação, gasto público e desenvolvimento](https://github.com/rhccarmo21/education-public-spending-development)

**Como se relacionam gasto em educação, matrícula no ensino secundário e desenvolvimento econômico?** O painel reúne dados do Banco Mundial sobre 217 economias de 2000 a 2023. As comparações usam períodos comuns e preservam os dados ausentes.

#### [Public Policy Intelligence](https://github.com/rhccarmo21/public-policy-intelligence)

**Como verificar as respostas de um assistente fiscal?** O protótipo combina busca lexical, consultas estruturadas, um modelo de linguagem local e verificações determinísticas. A avaliação se limita a casos elaborados pelo desenvolvedor.

#### [Comparador de despesas municipais](https://github.com/rhccarmo21/municipal-spending-comparator)

**Quando é válido comparar despesas municipais?** A proposta prevê harmonizar classificações fiscais e bases populacionais. A implementação ainda precisa ser verificada no repositório público.

---

**Prática de pesquisa** · Uso IA como apoio no desenvolvimento, na análise e na documentação. Cada projeto apresenta seu escopo e as evidências disponíveis para avaliação.

---

## Independent software / Desenvolvimento independente de software

[**UrbanMind Software — Product catalog / Catálogo de aplicativos**](software/README.md)

A separate initiative for personal mobile, desktop and web applications, distinct from the public policy and data science research portfolio. Projects are documented with their actual maturity and test coverage.

Uma iniciativa separada para aplicativos pessoais de celular, desktop e web, distinta do portfólio de ciência de dados e políticas públicas. Os projetos são documentados conforme sua maturidade e os testes efetivamente realizados.

---

## Portfolio

<details>
<summary>Project status / Situação dos projetos · 96 repositórios · 2026-12-15</summary>

| Stage / Etapa | Projects / Projetos |
| --- | ---: |
| Completed descriptive study / Estudo descritivo concluído | 1 |
| Final validation / Validação final | 1 |
| Advanced development / Desenvolvimento avançado | 4 |
| Other development stages / Outras etapas de desenvolvimento | 11 |
| Early stage / Fase inicial | 79 |
| **Total** | **96** |

The 16 projects in development include one in final validation, four in advanced development and eleven at other stages. This inventory reflects local records. Public releases may contain fewer materials. Completion refers to the stated scope. Independent replication is assessed separately.

Dos 16 projetos em desenvolvimento, um está em validação final, quatro em desenvolvimento avançado e onze em outras etapas. O inventário reflete os registros locais. Parte dos materiais pode estar ausente das versões públicas. A conclusão refere-se ao escopo definido. A replicação independente é avaliada separadamente.

### Completed study / Estudo concluído

- [electricity-access-ranking](https://github.com/rhccarmo21/electricity-access-ranking) — descriptive delivery completed; reproducibility review pending / entrega descritiva concluída; revisão de reprodutibilidade pendente

### Final validation / Validação final

- [capital-budget-explorer](https://github.com/rhccarmo21/capital-budget-explorer)

### Advanced development / Desenvolvimento avançado

- [brazilian-capital-budget-priorities](https://github.com/rhccarmo21/brazilian-capital-budget-priorities)
- [education-public-spending-development](https://github.com/rhccarmo21/education-public-spending-development)
- [municipal-spending-comparator](https://github.com/rhccarmo21/municipal-spending-comparator)
- [public-policy-intelligence](https://github.com/rhccarmo21/public-policy-intelligence)

### In development / Em desenvolvimento

- [educational-indicators-br](https://github.com/rhccarmo21/educational-indicators-br)
- [ger-econ-environ-decoupling](https://github.com/rhccarmo21/ger-econ-environ-decoupling)
- [item-recommendation-model](https://github.com/rhccarmo21/item-recommendation-model)
- [mb-digitalization-growth](https://github.com/rhccarmo21/mb-digitalization-growth)
- [mb-education-economic-growth](https://github.com/rhccarmo21/mb-education-economic-growth) — maturity review pending / maturidade em revisão
- [mb-ger-inequality-social-cohesion](https://github.com/rhccarmo21/mb-ger-inequality-social-cohesion)
- [mb-global-poverty-wellbeing](https://github.com/rhccarmo21/mb-global-poverty-wellbeing)
- [mb-inequality-economic-outcomes](https://github.com/rhccarmo21/mb-inequality-economic-outcomes)
- [mb-trade-economic-growth](https://github.com/rhccarmo21/mb-trade-economic-growth)
- [mb-urbanization-quality-life](https://github.com/rhccarmo21/mb-urbanization-quality-life)
- [municipality-profile-tool](https://github.com/rhccarmo21/municipality-profile-tool)

### Early stage / Fase inicial — 79 projects / projetos

- [acesso-servicos-basicos](https://github.com/rhccarmo21/acesso-servicos-basicos)
- [avaliacao-politicas-publicas](https://github.com/rhccarmo21/avaliacao-politicas-publicas)
- [br-covid19-response-analysis](https://github.com/rhccarmo21/br-covid19-response-analysis)
- [br-environmental-impact-tracker](https://github.com/rhccarmo21/br-environmental-impact-tracker)
- [br-government-spending-transparency](https://github.com/rhccarmo21/br-government-spending-transparency)
- [br-income-inequality-mapping](https://github.com/rhccarmo21/br-income-inequality-mapping)
- [br-public-health-monitoring](https://github.com/rhccarmo21/br-public-health-monitoring)
- [causal-inference-ml](https://github.com/rhccarmo21/causal-inference-ml)
- [climate-energy-monitor](https://github.com/rhccarmo21/climate-energy-monitor)
- [credit-risk-xai](https://github.com/rhccarmo21/credit-risk-xai)
- [desigualdade-digital-brasil](https://github.com/rhccarmo21/desigualdade-digital-brasil)
- [desigualdade-regional-saude](https://github.com/rhccarmo21/desigualdade-regional-saude)
- [ecommerce-consumption-trends-cn](https://github.com/rhccarmo21/ecommerce-consumption-trends-cn)
- [educacao-x-rendimento](https://github.com/rhccarmo21/educacao-x-rendimento)
- [education-labor-gap](https://github.com/rhccarmo21/education-labor-gap)
- [eja-enrollment-decline](https://github.com/rhccarmo21/eja-enrollment-decline)
- [energy-sustainability-policy-cn](https://github.com/rhccarmo21/energy-sustainability-policy-cn)
- [environmental-risk-mapping](https://github.com/rhccarmo21/environmental-risk-mapping)
- [fake-news-classifier](https://github.com/rhccarmo21/fake-news-classifier)
- [family-health-impact](https://github.com/rhccarmo21/family-health-impact)
- [financial-market-analysis](https://github.com/rhccarmo21/financial-market-analysis)
- [finland-basic-income-pilot](https://github.com/rhccarmo21/finland-basic-income-pilot)
- [fiscal-scenario-simulator](https://github.com/rhccarmo21/fiscal-scenario-simulator)
- [fraud-detection-autoencoder](https://github.com/rhccarmo21/fraud-detection-autoencoder)
- [gender-family-equality](https://github.com/rhccarmo21/gender-family-equality)
- [government-metrics-dashboard](https://github.com/rhccarmo21/government-metrics-dashboard)
- [happiness-determinants](https://github.com/rhccarmo21/happiness-determinants)
- [health-coverage-map](https://github.com/rhccarmo21/health-coverage-map)
- [health-spending-transparency](https://github.com/rhccarmo21/health-spending-transparency)
- [health-system-diagnosis](https://github.com/rhccarmo21/health-system-diagnosis)
- [household-education-distribution](https://github.com/rhccarmo21/household-education-distribution)
- [hybrid-recommender-system](https://github.com/rhccarmo21/hybrid-recommender-system)
- [ideb-evolution-by-school](https://github.com/rhccarmo21/ideb-evolution-by-school)
- [indicadores-educacao-municipal](https://github.com/rhccarmo21/indicadores-educacao-municipal)
- [intergenerational-mobility](https://github.com/rhccarmo21/intergenerational-mobility)
- [labor-social-protection](https://github.com/rhccarmo21/labor-social-protection)
- [lighting-crime-impact](https://github.com/rhccarmo21/lighting-crime-impact)
- [local-economics-forecast](https://github.com/rhccarmo21/local-economics-forecast)
- [mb-climate-change-development](https://github.com/rhccarmo21/mb-climate-change-development)
- [mb-economic-structure-vulnerability](https://github.com/rhccarmo21/mb-economic-structure-vulnerability)
- [mb-education-health-prosperity](https://github.com/rhccarmo21/mb-education-health-prosperity)
- [mb-energy-sustainable-development](https://github.com/rhccarmo21/mb-energy-sustainable-development)
- [mb-green-growth](https://github.com/rhccarmo21/mb-green-growth)
- [mb-health-life-expectancy](https://github.com/rhccarmo21/mb-health-life-expectancy)
- [mb-public-finance-social-development](https://github.com/rhccarmo21/mb-public-finance-social-development)
- [mb-sustainable-tradeoffs](https://github.com/rhccarmo21/mb-sustainable-tradeoffs)
- [mb-urbanization-inequality-cohesion](https://github.com/rhccarmo21/mb-urbanization-inequality-cohesion)
- [modelo-previsao-gastos-saude](https://github.com/rhccarmo21/modelo-previsao-gastos-saude)
- [multivariate-lstm-forecast](https://github.com/rhccarmo21/multivariate-lstm-forecast)
- [municipal-inequality-investment](https://github.com/rhccarmo21/municipal-inequality-investment)
- [neighborhood-income-analysis](https://github.com/rhccarmo21/neighborhood-income-analysis)
- [orcamento-publico-analise](https://github.com/rhccarmo21/orcamento-publico-analise)
- [painel-participacao-social](https://github.com/rhccarmo21/painel-participacao-social)
- [product-demand-forecast](https://github.com/rhccarmo21/product-demand-forecast)
- [public-contracts-transparency](https://github.com/rhccarmo21/public-contracts-transparency)
- [public-data-dashboard](https://github.com/rhccarmo21/public-data-dashboard)
- [public-health-mapping](https://github.com/rhccarmo21/public-health-mapping)
- [public-policy-causal-impact](https://github.com/rhccarmo21/public-policy-causal-impact)
- [public-service-distance](https://github.com/rhccarmo21/public-service-distance)
- [review-sentiment-analysis](https://github.com/rhccarmo21/review-sentiment-analysis)
- [school-dropout-map](https://github.com/rhccarmo21/school-dropout-map)
- [school-dropout-risk](https://github.com/rhccarmo21/school-dropout-risk)
- [smart-urban-mobility](https://github.com/rhccarmo21/smart-urban-mobility)
- [social-spending-poverty](https://github.com/rhccarmo21/social-spending-poverty)
- [sp-crime-patterns-prediction](https://github.com/rhccarmo21/sp-crime-patterns-prediction)
- [sp-education-performance-dashboard](https://github.com/rhccarmo21/sp-education-performance-dashboard)
- [sp-housing-affordability-study](https://github.com/rhccarmo21/sp-housing-affordability-study)
- [sp-public-transport-optimization](https://github.com/rhccarmo21/sp-public-transport-optimization)
- [sp-urban-mobility-analysis](https://github.com/rhccarmo21/sp-urban-mobility-analysis)
- [subsidy-impact-modeling](https://github.com/rhccarmo21/subsidy-impact-modeling)
- [transparencia-gastos-publicos](https://github.com/rhccarmo21/transparencia-gastos-publicos)
- [universal-health-comparison](https://github.com/rhccarmo21/universal-health-comparison)
- [urban-inequality-analysis](https://github.com/rhccarmo21/urban-inequality-analysis)
- [urban-transport-mobility-cn](https://github.com/rhccarmo21/urban-transport-mobility-cn)
- [urban-vulnerability-index](https://github.com/rhccarmo21/urban-vulnerability-index)
- [voter-abstention-comparison](https://github.com/rhccarmo21/voter-abstention-comparison)
- [wellbeing-historical-evolution](https://github.com/rhccarmo21/wellbeing-historical-evolution)
- [wellbeing-index-comparison](https://github.com/rhccarmo21/wellbeing-index-comparison)
- [wellbeing-vs-free-market](https://github.com/rhccarmo21/wellbeing-vs-free-market)

</details>

[Explore the full portfolio / Explore o portfólio completo](https://github.com/rhccarmo21?tab=repositories)
