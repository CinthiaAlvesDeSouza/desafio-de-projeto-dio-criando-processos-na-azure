# ☁️ Criando Processos de Redundância de Arquivos na Azure

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte do desafio prático da DIO com o objetivo de criar um processo completo de redundância e movimentação de dados utilizando serviços da Microsoft Azure.

Durante o laboratório, foi configurada uma arquitetura capaz de integrar um ambiente SQL Server On-Premises ao Azure Data Lake por meio do Azure Data Factory e do Self-hosted Integration Runtime. Os dados foram extraídos de uma tabela SQL e armazenados em arquivos `.txt` organizados em camadas dentro do Data Lake.

A solução demonstra conceitos fundamentais de integração de dados, redundância de arquivos, automação de pipelines e armazenamento em nuvem.

---

## 🎯 Objetivos

- Configurar uma infraestrutura de integração de dados no Azure.
- Conectar ambientes on-premises à nuvem.
- Criar Linked Services e Datasets no Azure Data Factory.
- Desenvolver pipelines para movimentação de dados.
- Armazenar dados em formato `.txt` no Azure Data Lake.
- Aplicar conceitos de Data Lake em camadas.
- Garantir redundância e disponibilidade das informações.

---

## 🏗️ Arquitetura da Solução

```text
SQL Server On-Premises
          │
          ▼
Self-hosted Integration Runtime
          │
          ▼
Azure Data Factory
          │
          ▼
Azure Data Lake Storage Gen2
          │
          ▼
Arquivos TXT
(Camada Raw / Bronze)
```

---

## 🛠️ Tecnologias Utilizadas

- Microsoft Azure
- Azure Data Factory
- Azure Data Lake Storage Gen2
- Azure Storage Account
- SQL Server
- Self-hosted Integration Runtime
- GitHub

---

## 📋 Etapas Desenvolvidas

### 1. Configuração da Infraestrutura

Criação dos recursos necessários no Azure para suportar a integração e o armazenamento dos dados.

### 2. Configuração do Integration Runtime

Implementação do Self-hosted Integration Runtime para permitir a comunicação entre o ambiente local e os serviços da Azure.

### 3. Criação dos Linked Services

Configuração das conexões entre:

- SQL Server On-Premises
- Azure Data Lake Storage
- Azure Data Factory

### 4. Criação dos Datasets

Definição dos datasets de origem e destino para representar as estruturas utilizadas no pipeline.

### 5. Desenvolvimento do Pipeline

Construção de um pipeline utilizando a atividade Copy Data para transferir dados da base SQL para o Data Lake.

### 6. Conversão dos Dados

Exportação dos dados para arquivos no formato `.txt`.

### 7. Organização em Camadas

Armazenamento dos dados na camada:

- **Raw/Bronze**: dados brutos vindos da origem.

### 8. Validação e Execução

Testes realizados para verificar:

- Conectividade.
- Integridade dos dados.
- Sucesso da execução.
- Performance do pipeline.

---

## 📸 Evidências

### Ambiente Azure Configurado

![Ambiente Azure Configurado](images/infraestrutura.png)

*Configuração inicial dos recurso* necessários para a integração e*movimentação dos dados.*

---

### Serviços Vinculados (Linked Services)

![Linked Services](images/linked-services.png)

*Configuração das conexões entre o SQL Server, Azure Data Lake e Azure Data Factory.*

---

### Datasets Criados

![Datasets](images/datasets.png)

*Datasets de origem e destino utilizados no processo de transferência de dados.*

---

### Pipeline Desenvolvido

![Pipeline](images/pipeline.png)

*Pipeline criado no Azure Data Factory para realizar a cópia dos dados.*

---

### Execução com Sucesso

![Execução do Pipeline](images/execution-success.png)

*Monitoramento da execução demonstrando a conclusão bem-sucedida do pipeline.*

---

### Arquivos Gerados no Data Lake

![Data Lake](images/data-lake.png)

*Arquivos TXT armazenados na camada Raw/Bronze do Azure Data Lake Storage Gen2.*

## 💡 Insights Obtidos

Durante a realização deste projeto foi possível compreender como o Azure Data Factory facilita a integração entre ambientes híbridos, permitindo que sistemas locais possam transferir informações para a nuvem de forma segura e escalável.

Também foi possível observar a importância da utilização do Self-hosted Integration Runtime para conectar ambientes corporativos on-premises aos serviços do Azure.

---

## 📚 Aprendizados

- Conceitos de Data Integration.
- Arquitetura de Data Lake.
- Azure Data Factory.
- Linked Services.
- Datasets.
- Pipelines.
- Self-hosted Integration Runtime.
- Azure Storage.
- Boas práticas de movimentação de dados.
- Estratégias de redundância e disponibilidade.

---

## 🚀 Melhorias Futuras

- Automatizar execuções através de triggers.
- Criar monitoramento com Azure Monitor.
- Implementar tratamento de erros.
- Desenvolver camadas Silver e Gold.
- Adicionar governança e catalogação de dados.

---

## ✅ Conclusão

Este desafio proporcionou uma experiência prática na construção de soluções de integração de dados utilizando os serviços da Microsoft Azure. 
Através do Azure Data Factory foi possível configurar conexões, pipelines e mecanismos necessários para mover dados de um ambiente local para o Azure Data Lake de forma organizada e eficiente.

---

## 👨‍💻 Autor

Desenvolvido por **[CINTHIA ALVES DE SOUZA]** como parte dos desafios da DIO.

### 🔗 Conecte-se comigo

- LinkedIn: https://www.linkedin.com/in/ccinthiaalvesdesouza
- GitHub: https://github.com/CinthiaAlvesDeSouza
