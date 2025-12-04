## 🇧🇷 Pipeline de Dados Transacional com Apache Iceberg (Data Lakehouse)

Este projeto demonstra a construção de um **Data Lakehouse** moderno e governado utilizando o **Apache Iceberg**, focado em resolver os desafios de confiabilidade e governança de dados em Data Lakes tradicionais.

A aplicação prática utiliza os **Microdados do ENEM 2023** para simular um pipeline de ingestão, provando as capacidades de **Transações ACID**, **Time Travel** e **Schema Evolution** do Iceberg.

---

## 🎯 O Desafio: Do Data Lake ao 'Data Swamp'

Data Lakes baseados apenas em arquivos enfrentam problemas críticos que comprometem a análise e a tomada de decisão[cite: 7]. [cite_start]O Apache Iceberg oferece a solução ao adicionar uma camada de metadados inteligente.

| Desafio no Data Lake Tradicional | Solução do Apache Iceberg |
| :--- | :--- |

**Falta de Transações ACID** 
  Garante a **Atomicidade** e **Isolamento** das escritas, evitando inconsistência. |

**Dados Inconsistentes** 
  Garante a **Consistência** dos dados, protegendo análises de *'dirty reads'*. |
**Governança Complexa**  
  Habilita recursos como **Time Travel**, **Snapshots** e **Schema Evolution**. |

---

## 🛠️ A Solução: Apache Iceberg

O Iceberg é um *Open Table Format (OTF)*, nascido na Netflix, que adiciona a confiabilidade de um Data Warehouse à flexibilidade do armazenamento em nuvem (Cloud Storage).

Ele funciona como uma **Camada de Metadados Inteligente**, rastreando cada arquivo de dado e cada mudança transacionalmente, enquanto otimiza a leitura ao abstrair a complexidade de gerenciar milhões de arquivos pequenos.

O  diagrama acima ilustra como o Iceberg se posiciona entre as engines de processamento (como **Spark**, **Trino**, **Presto** e **Flink**) e os arquivos de dados (como Parquet e ORC).

### Principais Recursos Demonstrados

* **Transações ACID**: Operações de escrita atômicas garantindo integridade.
* **Time Travel & Snapshots**: Acesso a qualquer versão histórica dos dados para auditoria, *rollbacks* e reprodutibilidade.
* **Schema Evolution**: Modificação segura do schema da tabela (adicionar colunas) sem a necessidade de reescrever dados existentes ou parar o pipeline (*sem downtime*).
* **Agnosticismo de Engine**: Suporte a múltiplas engines para leitura e escrita.

---

## 🏗️ Arquitetura do Projeto

O pipeline demonstra a ingestão de um arquivo **Parquet** de origem, processado pela engine **PySpark**, com o gerenciamento de metadados feito pelo **Catálogo Iceberg**, resultando na tabela Iceberg armazenada no **Data Lake Storage**.


**Dataset**: Microdados do ENEM 2023.
**Engine**: PySpark (com configurações específicas para Iceberg).
**Formato de Dados**: Parquet.

---

## 🏃 Etapas Chave do Pipeline (Demonstração)

As seguintes etapas foram executadas para demonstrar as capacidades do Iceberg:

1.  **Configuração do Ambiente Spark**: Inicialização da sessão Spark, habilitando as extensões do Iceberg e configurando o `hadoop_catalog`.
2.  **Criação da Tabela Iceberg**: Uso de DDL para criar a tabela `enem_2023` com `USING iceberg` e estratégia de particionamento (`PARTITIONED BY (NU_ANO)`).
3.  **Primeira Ingestão (Snapshot 1)**: Carga inicial de 10.000 registros de forma atômica utilizando `.append()`.
4.  **Inserção Incremental (Snapshot 2)**: Adição de um novo lote de dados usando `LEFT ANTI JOIN` para isolar apenas novos registros.
5.  **Time Travel**: Consulta ao estado da tabela no momento do primeiro *snapshot* usando `VERSION AS OF {snapshot_id}`.
6.  **Schema Evolution**: Adição de novas colunas (`TP_ESCOLA`, `TP_ENSINO`, `Q001`) usando `ALTER TABLE ADD COLUMN`. Esta operação é instantânea, sendo apenas uma modificação de metadados.
7.  **Verificação de Compatibilidade**: Leitura de todo o dataset (registros antigos e novos) que comprova a compatibilidade retroativa, onde dados antigos leem nulo nas novas colunas.

---

## 📊 Conclusão

O projeto valida que o Apache Iceberg é uma ferramenta fundamental para a construção de um **Data Lakehouse**, entregando:

* **Confiabilidade** com Transações ACID.
* **Governança** com Time Travel e Snapshots.
* **Agilidade** com Schema Evolution.

---

*Gostaria de um passo a passo mais detalhado de alguma das etapas?*
