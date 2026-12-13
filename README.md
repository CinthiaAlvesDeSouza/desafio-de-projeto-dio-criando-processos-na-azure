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

```mermaid
flowchart TD
    A[SQL Server<br/>On-Premises]
    B[Self-hosted<br/>Integration Runtime<br/>]
    C[Azure<br/>Data Factory]
    D[Azure Data Lake<br/>Storage Gen2]
    E[Arquivos TXT]
    F[Camada<br/>Raw / Bronze]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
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

## ✨ Features

- 🔗 Integração entre ambiente SQL Server On-Premises e Microsoft Azure.
- ☁️ Configuração do Azure Data Factory para orquestração dos processos.
- 🔄 Utilização do Self-hosted Integration Runtime para comunicação híbrida.
- 📡 Criação de Linked Services para conexão entre origem e destino.
- 📂 Configuração de Datasets para representação das fontes de dados.
- 🚀 Desenvolvimento de Pipelines para movimentação automatizada de dados.
- 📄 Exportação de registros para arquivos `.txt`.
- 🗄️ Armazenamento dos dados no Azure Data Lake Storage Gen2.
- 🥉 Organização dos arquivos na camada Raw/Bronze.
- ✅ Validação e monitoramento das execuções dos pipelines.
- 🔒 Aplicação de boas práticas de integração e redundância de dados.
- 📈 Análise de desempenho durante a execução dos processos.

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

Exportação dos dados para arquivos `.txt`.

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

## 📊 Diagramas da Solução

### 🔗 Serviços Vinculados (Linked Services)

```mermaid
flowchart LR
    A[SQL Server<br/>On-Premises]
    B[Azure<br/>Data Factory]
    C[Azure Data Lake<br/>Storage Gen2]

    A --> B
    B --> C
```

*Representação dos serviços conectados através dos Linked Services do Azure Data Factory.*

---

### 📂 Datasets Criados

```mermaid
flowchart LR
    A[Dataset Origem<br/>SQL Server]
    B[Copy<br/>Activity]
    C[Dataset Destino<br/>Azure Data Lake]

    A --> B --> C
```

*Fluxo dos datasets utilizados no processo de movimentação dos dados.*

---

### 🚀 Pipeline Desenvolvido

```mermaid
flowchart LR
    A[Source<br/>Dataset]
    B[Copy Data<br/>Activity]
    C[Arquivo<br/>TXT]
    D[Camada<br/>Raw / Bronze]

    A --> B --> C --> D
```

*Pipeline responsável pela extração, transformação e armazenamento dos dados.*

---

### ✅ Fluxo de Execução do Pipeline

```mermaid
sequenceDiagram
    participant SQL as SQL Server
    participant IR as Integration Runtime
    participant ADF as Azure Data Factory
    participant ADLS as Azure Data Lake

    SQL->>IR: Consulta dados
    IR->>ADF: Envia registros
    ADF->>ADLS: Grava arquivo TXT
    ADLS-->>ADF: Confirma gravação
    ADF-->>IR: Pipeline concluído
```

*Sequência de execução durante a transferência dos dados para o Azure Data Lake.*

---

### 🗄️ Estrutura do Data Lake

```mermaid
flowchart TD
    A[Azure Data Lake<br/>Storage Gen2]

    A --> B[Raw]
    B --> C[clientes.txt]
    B --> D[vendas.txt]
    B --> E[produtos.txt]

    A --> F[bronze]
    F --> G[clientes.txt]
    F --> H[vendas.txt]
    F --> I[produtos.txt]
```

*Exemplo de organização dos arquivos em camadas dentro do Azure Data Lake Storage Gen2.*

---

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

Através do Azure Data Factory foi possível configurar conexões, pipelines e mecanismos necessários para mover dados de um ambiente local para o Azure Data Lake de forma organizada, segura e eficiente.

Além dos aspectos técnicos, o projeto reforçou a importância da automação, da organização dos dados em camadas e da utilização de arquiteturas híbridas para suportar cenários corporativos modernos.

---

## 👨‍💻 Autor

Desenvolvido por **Cinthia Alves de Souza** como parte dos desafios da DIO.

### 🔗 Conecte-se comigo

- LinkedIn: https://www.linkedin.com/in/ccinthiaalvesdesouza
- GitHub: https://github.com/CinthiaAlvesDeSouza
