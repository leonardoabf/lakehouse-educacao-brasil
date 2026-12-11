# Lakehouse Educação Brasil

## 1. Apresentação

Projeto final do curso Lakehouse Sísmico, desenvolvido por Leonardo Antonio, com o objetivo de implementar uma arquitetura Lakehouse de ponta a ponta utilizando dados públicos sobre a infraestrutura das escolas brasileiras.

O projeto contempla ingestão de dados, arquitetura Medallion, qualidade, rastreabilidade, idempotência, reconciliação, versionamento e orquestração automatizada.

## 2. Fonte de dados

- Fonte: IBGE — Sistema IBGE de Recuperação Automática (SIDRA).
- Tabela: 7783.
- Indicador: ODS 4.a.1 — Infraestrutura das escolas.
- Período: 2007 a 2024.
- Abrangência: 27 Unidades da Federação.
- Periodicidade: anual.
- Formato de origem: JSON.
- Registros esperados por ano: 1.134.
- Registros históricos: 20.412.

### Exemplo de consulta à API

https://apisidra.ibge.gov.br/values/t/7783/n3/all/v/all/p/2024/c812/all

## 3. Tecnologias utilizadas

- Databricks Free Edition
- Unity Catalog
- Unity Catalog Volumes
- Apache Spark
- PySpark
- Delta Lake
- Python
- SQL
- Git e GitHub
- YAML
- Databricks CLI
- Declarative Automation Bundles
- Serverless Compute

## 4. Arquitetura

```mermaid
flowchart TD
    A["API IBGE SIDRA 7783"] --> B["Landing - JSON"]
    B --> C["Bronze - 20.412 registros"]
    C --> D["Silver - 20.412 registros"]
    D --> E["Gold UF - 10.206 registros"]
    E --> F["Gold Brasil - 378 registros"]

    style C fill:#B77945,color:#fff
    style D fill:#9CA3AF,color:#000
    style E fill:#D5A32B,color:#000
    style F fill:#D5A32B,color:#000
```

## 5. Estrutura do repositório

```text
lakehouse-educacao-brasil/
├── notebooks/
│   ├── 00_teste_api_ibge.ipynb
│   ├── 01_setup_lakehouse.ipynb
│   ├── 02_ingestao_landing.ipynb
│   ├── 02a_backfill_landing.ipynb
│   ├── 03_processamento_bronze.ipynb
│   ├── 03a_backfill_bronze.ipynb
│   ├── 04_processamento_silver.ipynb
│   ├── 04a_backfill_silver.ipynb
│   └── 05_processamento_gold.ipynb
├── databricks.yml
├── .gitignore
└── README.md
```

## 6. Organização no Unity Catalog

Catálogo: `lakehouse_educacao`

| Camada | Objeto | Registros |
|---|---|---:|
| Landing | Volume bronze.landing | 20.412 |
| Bronze | bronze.infraestrutura_escolar | 20.412 |
| Silver | silver.infraestrutura_escolar | 20.412 |
| Gold | gold.infraestrutura_escolar_uf | 10.206 |
| Gold | gold.infraestrutura_escolar_brasil | 378 |

## 7. Estratégias de processamento

### 7.1 Landing

- Consumo parametrizado da API pública do IBGE.
- Preservação dos arquivos JSON originais.
- Organização dos arquivos por ano de referência.
- Identificação da extração por timestamp.
- Conferência entre registros esperados e retornados.
- Preservação das versões de origem.

Caminho de armazenamento:

`/Volumes/lakehouse_educacao/bronze/landing/`

### 7.2 Bronze

- Leitura dos arquivos JSON da Landing.
- Seleção da extração mais recente do ano.
- Remoção do registro de cabeçalho da API.
- Preservação dos campos originais.
- Inclusão de metadados de rastreabilidade.
- Sobrescrita restrita ao ano processado mediante replaceWhere.
- Preservação dos demais anos históricos.

### 7.3 Silver

- Criação explícita do esquema da tabela.
- Documentação das colunas mediante comentários.
- Padronização dos nomes dos atributos.
- Conversão dos códigos e valores para tipos adequados.
- Preservação do valor original.
- Aplicação de regras de qualidade.
- Persistência mediante MERGE INTO.

A granularidade corresponde a um registro por combinação de:

- Unidade da Federação.
- Variável.
- Ano de referência.
- Categoria de infraestrutura.

Chave de negócio:

`cod_uf + cod_variavel + ano_referencia + cod_infraestrutura`

A atualização de registros existentes ocorre quando o arquivo de origem representa uma extração mais recente.

A comparação utiliza a ordenação cronológica presente no nome padronizado do arquivo.

### 7.4 Gold

Foram materializadas duas tabelas analíticas mediante CREATE OR REPLACE TABLE.

#### Gold UF

Granularidade:

Ano + UF + etapa de ensino + categoria de infraestrutura.

Disponibiliza:

- Quantidade total de escolas.
- Quantidade de escolas com a infraestrutura.
- Percentual original publicado pelo IBGE.
- Percentual calculado.
- Situação de disponibilidade do indicador.

#### Gold Brasil

Granularidade:

Ano + etapa de ensino + categoria de infraestrutura.

Os indicadores nacionais são calculados mediante a razão entre as quantidades agregadas, evitando a média simples dos percentuais estaduais.

A publicação do indicador nacional considera a cobertura das 27 Unidades da Federação.

Quando a cobertura é incompleta, o percentual nacional não é publicado como indicador completo.

## 8. Regras de qualidade

| Regra | Validação |
|---|---|
| RQ01 | Ausência de duplicidade na chave de negócio |
| RQ02 | Ausência de valores nulos na chave |
| RQ03 | Percentuais entre 0 e 100 |
| RQ04 | Quantidades inteiras e não negativas |
| RQ05 | Compatibilidade com o ano parametrizado |
| RQ06 | Compatibilidade entre variável e unidade de medida |
| RQ07 | Ausência de valores inválidos não tratados |
| RQ08 | Correspondência com o volume esperado |

As violações são contabilizadas e a execução é interrompida quando são identificadas inconsistências nas regras obrigatórias.

## 9. Tratamento dos valores especiais

Foram identificados 1.944 registros contendo o símbolo "-" na variável de valor.

Esses registros estão concentrados no indicador de acesso à internet para fins pedagógicos entre 2007 e 2018.

Como o significado específico do símbolo nesse conjunto histórico não foi confirmado, adotou-se uma estratégia conservadora:

- Preservação do valor original.
- Conversão do valor numérico para NULL.
- Classificação como SIMBOLO_NAO_VALIDADO.
- Não substituição automática por zero.

Essa decisão evita introduzir valores artificiais nas agregações.

## 10. Divergências percentuais

A Gold UF preserva tanto o percentual publicado pelo IBGE quanto o percentual recalculado a partir das quantidades.

Na análise inicial, foram identificadas 263 diferenças superiores a 0,05 ponto percentual.

A maior diferença observada foi de 0,078371 ponto percentual, no Maranhão, em 2020, para acesso à internet nos anos iniciais do ensino fundamental.

Os valores originais foram preservados.

As diferenças são pequenas, mas sua causa exata não foi confirmada. Portanto, não foram atribuídas exclusivamente ao arredondamento.

## 11. Evidências de qualidade

### Auditoria histórica

| Indicador | Resultado |
|---|---:|
| Anos processados | 18 |
| Registros esperados | 20.412 |
| Registros Bronze | 20.412 |
| Registros Silver | 20.412 |
| Divergência de registros | 0 |
| Grupos com duplicidade | 0 |
| Valores numéricos | 18.468 |
| Símbolos preservados | 1.944 |
| Valores inválidos | 0 |

### Gold UF

| Indicador | Resultado |
|---|---:|
| Registros materializados | 10.206 |
| Indicadores disponíveis | 9.234 |
| Indicadores sem dados | 972 |
| Quantidades acima do total | 0 |
| Percentuais inválidos | 0 |
| Duplicidades | 0 |

### Gold Brasil

| Indicador | Resultado |
|---|---:|
| Registros materializados | 378 |
| Indicadores disponíveis | 342 |
| Indicadores sem dados | 36 |
| Indicadores parciais | 0 |
| Cobertura territorial inválida | 0 |
| Publicações inconsistentes | 0 |
| Duplicidades | 0 |

## 12. Idempotência

### Silver

Teste realizado para o ano de 2024, utilizando a mesma versão do arquivo de origem.

| Métrica | Primeiro MERGE | Segundo MERGE |
|---|---:|---:|
| Registros de origem | 1.134 | 1.134 |
| Registros inseridos | 1.134 | 0 |
| Registros atualizados | 0 | 0 |
| Registros excluídos | 0 | 0 |

A segunda execução não produziu alterações nos registros de destino.

### Gold

Foi implementada uma função de assinatura SHA-256 para comparar o conteúdo de negócio das tabelas.

O timestamp de processamento foi excluído da comparação.

As assinaturas obtidas nas duas verificações foram idênticas:

Gold UF:

`df6f12c6e676818c12951b23fb3a949118987b941316669541e9d3fce585c018`

Gold Brasil:

`68ca8041c040b89dad376efa7526014e34cabe7ed70d5d82f1d3752212231f16`

A comparação verifica a estabilidade lógica dos dados, não a identidade física das versões Delta.

## 13. Reconciliação

Foram realizadas verificações das quantidades entre as camadas:

| Reconciliação | Resultado |
|---|---|
| Landing x Bronze | Aprovada |
| Bronze x Silver | Aprovada |
| Silver x Gold UF | Aprovada |
| Gold UF x Gold Brasil | Aprovada |

Na reconciliação Silver x Gold UF foram comparados 378 grupos, sem divergências.

Os percentuais não são somados entre unidades territoriais, etapas de ensino ou categorias de infraestrutura.

Resultado final: AUDITORIA MEDALLION APROVADA.

## 14. Orquestração automatizada

A pipeline foi definida declarativamente no arquivo databricks.yml.

```mermaid
flowchart LR
    A[Landing] --> B[Bronze]
    B --> C[Silver]
    C --> D[Gold]
```

Características:

- Parâmetro de entrada: ano.
- Valor padrão: 2024.
- Dependências explícitas entre tarefas.
- Execução sequencial.
- Limite de uma execução simultânea do Job.
- Processamento Serverless.
- Ambiente de desenvolvimento: dev.
- Reconstrução integral da Gold.
- Implantação vinculada aos arquivos de origem.

## 15. Implantação

Com a Databricks CLI autenticada e a partir da raiz do repositório:

### Validação

```bash
databricks bundle validate -t dev
```

Resultado: Validation OK!

### Deploy

```bash
databricks bundle deploy -t dev
```

Resultado: Job criado com sucesso.

### Execução

```bash
databricks bundle run -t dev lakehouse_educacao_job
```

A execução também pode ser iniciada pela interface Jobs & Pipelines.

## 16. Evidência da execução automatizada

| Informação | Resultado |
|---|---|
| Data | 11/12/2026 |
| Ambiente | Databricks Free Edition |
| Job ID | 152843822921882 |
| Run ID | 325127788478398 |
| Ano parametrizado | 2024 |
| Duração total | 2 minutos e 29 segundos |
| Tarefas concluídas | 4 de 4 |
| Compute | Serverless |
| Status | Succeeded |

Todas as tarefas foram concluídas sem intervenção manual entre as etapas.

## 17. Reprodução do projeto

1. Clonar o repositório.
2. Configurar o acesso ao Databricks.
3. Executar o notebook de setup.
4. Executar a ingestão e o backfill da Landing.
5. Executar o processamento e o backfill da Bronze.
6. Executar o processamento e o backfill da Silver.
7. Executar o processamento da Gold.
8. Validar o bundle.
9. Implantar o Job.
10. Executar a pipeline automatizada.

Os notebooks de backfill são destinados à preparação e recuperação do histórico, não fazendo parte da execução regular do Job.

## 18. Limitações e evoluções futuras

- Dependência da disponibilidade da API pública.
- Necessidade de confirmação do significado dos símbolos históricos.
- Investigação das diferenças entre percentuais publicados e calculados.
- Reconstrução integral da Gold adequada ao volume atual.
- Necessidade de revisar as validações históricas fixas em caso de expansão temporal ou revisão dos dados.
- Possibilidade de implementar monitoramento e alertas.
- Possibilidade de disponibilização dos indicadores em ferramentas de BI.

## 19. Conclusão

O projeto demonstrou a implementação de uma arquitetura Lakehouse completa, desde a extração de dados públicos até a disponibilização de indicadores analíticos.

Foram aplicados princípios de qualidade, rastreabilidade, idempotência, reconciliação, versionamento e automação.

A execução bem-sucedida do Job demonstrou a integração operacional das camadas implementadas.

---

**Autor:** Leonardo Antonio

**Projeto:** Lakehouse Educação Brasil

**Curso:** Lakehouse Sísmico

**Dezembro de 2026**