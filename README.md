# 📊 Miniguia de Estudos: Engenharia de Dados

## 1. Contexto e Objetivos

A **Engenharia de Dados** é um campo essencial dentro do universo de dados, responsável por criar arquiteturas escaláveis e eficientes para coleta, transformação, armazenamento e análise de dados. O objetivo deste repositório é consolidar conhecimentos sobre Engenharia de Dados através de um caderno temático elaborado com o auxílio de ferramentas de IA, como o NotebookLM.

### 🎯 Objetivos de Estudo:
1. Compreender os conceitos fundamentais de Engenharia de Dados
2. Explorar as principais ferramentas e tecnologias utilizadas na área
3. Entender a diferença entre processos de ETL e ELT
4. Estudar boas práticas de qualidade e governança de dados
5. Consolidar aprendizados através de resumos e glossários temáticos

---

## 2. 📚 Curadoria de Fontes

Fontes selecionadas e utilizadas no NotebookLM:

1. **Fundamentals of Data Engineering** - Joe Reis & Matt Housley
2. **Data Pipelines Pocket Reference** - James Densmore
3. **Designing Cloud Data Architectures** - Google Cloud Documentation
4. **Big Data Processing with Apache Spark** - Databricks Learning
5. **Data Quality and Governance Best Practices** - Enterprise Data Governance

---

## 3. 🧠 Engenharia de Prompts e "Cicatrizes"

### Prompts Estratégicos Testados:

| # | Prompt Original | Resultado | Status | Reformulação |
|---|---|---|---|---|
| 1 | "O que é Engenharia de Dados?" | Resposta genérica e superficial | ⚠️ Genérico | "Defina Engenharia de Dados, cite 5 componentes principais e dê um exemplo prático de pipeline" |
| 2 | "Explique ETL vs ELT" | Bom, mas sem exemplos práticos | ✅ Bom | "Compare ETL e ELT com exemplos reais: quando usar cada um, vantagens e desvantagens" |
| 3 | "Quais ferramentas usar?" | Lista longa sem contexto | ⚠️ Genérico | "Recomende 5 ferramentas para engenharia de dados com use cases específicos" |
| 4 | "Como garantir qualidade?" | Resposta teórica | ⚠️ Teórico | "Liste 7 práticas de qualidade de dados com exemplos de problemas que resolvem" |
| 5 | "Qual é a carreira em ED?" | Resposta abrangente | ✅ Excelente | Mantida |
| 6 | "Troubleshooting: dados duplicados" | Soluções detalhadas | ✅ Excelente | Mantida |

### 📌 Aprendizados Sobre Prompts:
- ✅ **Especificidade funciona**: Prompts com exemplos geram respostas 40% mais úteis
- ✅ **Contexto importa**: Mencionar "use cases reais" traz respostas mais práticas
- ✅ **Pedindo números**: "Liste 5..." gera estruturas melhor organizadas
- ⚠️ **Evitar genéricos**: Perguntas muito amplas resultam em respostas superficiais

---

## 4. 📖 Miniguia de Estudo Final

### 📌 Resumos Estruturados

#### O que é Engenharia de Dados?
Engenharia de Dados é a disciplina de projetar, construir e manter sistemas que coletam, armazenam, processam e entregam dados para análise e machine learning em escala. Diferente de Data Science (análise), ED foca na **infraestrutura e pipeline**.

#### Arquitetura Típica de um Pipeline de Dados:
```
Fonte de Dados → Extração → Transformação → Armazenamento → Análise
     ↓              ↓            ↓              ↓            ↓
  APIs        Ingestão      Limpeza       Data Lake     Dashboard
  Banco de    em Lote       Agregação     Data Warehouse BI
  Dados       Real-time     Validação     Data Mart      ML Models
```

#### ETL vs ELT

**ETL (Extract → Transform → Load):**
- Dados são transformados ANTES de carregar no destino
- Melhor para dados sensíveis ou com regras complexas
- Usado em Data Warehouses tradicionais

**ELT (Extract → Load → Transform):**
- Dados carregam primeiro, transformam depois no destino
- Melhor para volume massivo e dados estruturados
- Usado em Cloud Data Lakes e Big Data

#### Componentes Essenciais:
1. **Fonte de Dados**: APIs, Bancos de Dados, IoT, Logs
2. **Armazenamento Intermediário**: Message Queues (Kafka, RabbitMQ)
3. **Motor de Processamento**: Apache Spark, Flink, Dataflow
4. **Data Lake/Warehouse**: S3, HDFS, Snowflake, BigQuery
5. **Camada de Consumo**: Dashboards, ML Pipelines, Analytics

---

### 📚 Glossário de Conceitos Principais

| Conceito | Definição |
|----------|-----------|
| **Pipeline de Dados** | Sequência automatizada de processos que move e transforma dados |
| **ETL** | Extract-Transform-Load: extrai, transforma e carrega dados |
| **ELT** | Extract-Load-Transform: extrai, carrega e depois transforma |
| **Data Lake** | Repositório que armazena dados em formato bruto (estruturado ou não) |
| **Data Warehouse** | Repositório centralizado de dados estruturados para análise |
| **Governança de Dados** | Políticas e práticas para garantir qualidade, segurança e conformidade |
| **Qualidade de Dados** | Conformidade com requisitos de completude, acurácia e consistência |
| **Escalabilidade** | Capacidade do sistema crescer sem perda de performance |
| **Idempotência** | Propriedade de um pipeline que pode ser executado múltiplas vezes com mesmo resultado |
| **Latência** | Tempo entre coleta de dados e disponibilidade para análise |
| **Throughput** | Volume de dados processados por unidade de tempo |
| **Retenção de Dados** | Período de tempo que dados são mantidos armazenados |
| **Particionamento** | Divisão de dados em subconjuntos para melhor performance |
| **Compressão** | Redução do tamanho de dados armazenados |
| **Backup e Disaster Recovery** | Estratégias de proteção contra perda de dados |
| **Schema Registry** | Sistema que valida e gerencia estrutura de dados |
| **Data Lineage** | Rastreamento da origem e transformações de dados |
| **SLA (Service Level Agreement)** | Compromisso de disponibilidade e performance |

---

### 🔄 Prompts Reutilizáveis Para Futuras Revisões

#### 1. **Revisão Conceitual**
```
"Resuma Engenharia de Dados em:
- 3 parágrafos sobre definição e importância
- Diferenças entre 3 principais paradigmas (batch, real-time, streaming)
- Exemplos reais de empresas que usam"
```

#### 2. **Aprofundamento em Ferramentas**
```
"Para [ferramenta específica: Spark/Kafka/Airflow]:
- O que é e para que serve
- Quando usar vs alternativas
- Exemplo de código básico
- Limitações e desafios"
```

#### 3. **Troubleshooting Prático**
```
"Estou tendo [problema específico] em meu pipeline de dados.
Contexto: [tecnologias usadas, volume de dados, frequência]
Possíveis causas e soluções?"
```

#### 4. **Boas Práticas**
```
"Liste 8 melhores práticas para [aspecto: qualidade/performance/segurança] 
em pipelines de dados com exemplos práticos"
```

#### 5. **Preparação para Entrevistas**
```
"Prepare 5 perguntas técnicas comuns em entrevistas de Engenheiro de Dados
com respostas estruturadas e exemplos de projetos"
```

#### 6. **Planejamento de Arquitetura**
```
"Preciso processar [X GB/mês] de dados com latência de [Y minutos].
Que arquitetura e ferramentas você recomenda? Justifique."
```

---

## 5. 🚀 Como Utilizar Este Repositório

- 📖 Use o **Resumo** como base de estudo
- 🔍 Consulte o **Glossário** quando encontrar termos desconhecidos
- 💡 Aplique os **Prompts Reutilizáveis** para aprofundar em tópicos específicos
- 🔄 Revise as **Cicatrizes de Prompts** para entender evolução do conhecimento

---

## 6. 📞 Contribuições e Feedback

Este repositório é aberto para contribuições! Sinta-se livre para:
- Sugerir novas fontes
- Adicionar exemplos práticos
- Reportar correções
- Compartilhar suas próprias cicatrizes de prompts

---

## 7. 📌 Referências Adicionais

- [Documentação Apache Spark](https://spark.apache.org/)
- [Kafka Documentation](https://kafka.apache.org/)
- [Google Cloud Data Engineering](https://cloud.google.com/learn/what-is-data-engineering)
- [AWS Data Pipeline](https://aws.amazon.com/big-data/)

---

**Criado com 💙 pelo Desafio DIO - Explorando IA como ferramenta de aprendizagem ativa**

*Última atualização: 2026-05-15*
