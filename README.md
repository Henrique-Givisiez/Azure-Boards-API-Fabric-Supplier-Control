### English Version | Versão em Português (ver mais abaixo)
# 📊 Azure Boards API Integration with Microsoft Fabric  
## 🧠 Overview

This project demonstrates how I used the **Azure Boards REST API** to meet a specific data objective within my organization.  
The notebook securely connects to **Azure DevOps**, retrieves work item data through **WIQL queries**, and processes it for analysis using **Python**, **Pandas**, and **PySpark** — all executed inside the **Microsoft Fabric** environment.

## 🚀 Key Features

- 🔐 **Secure Authentication:** Azure AD Service Principal (`ClientSecretCredential`) with secrets from **Azure Key Vault**.  
- 📡 **Data Extraction:** Automated collection of work items via the **WIQL API**.  
- 🧩 **Data Enrichment:** Detailed metadata and revision tracking for each work item.  
- 🧱 **Data Transformation:** Flattening of nested JSON structures for tabular analysis.  
- 📑 **Service Tag Mapping:** Classification of work items by relevant business domains.  
- 🧠 **Execution in Fabric:** Full pipeline running in **Microsoft Fabric Notebooks** for scalability and integration.


## ⚙️ Environment

Developed and executed entirely within **Microsoft Fabric**, which integrates natively with Azure services and manages credentials securely through `notebookutils.credentials`.

> 💡 **Recommendation:**  
> I recommend executing this notebook directly inside **Microsoft Fabric**, where the connection to Key Vault, Azure DevOps API, and Spark clusters is simplified and secure.

## 🧾 Code Summary

| Step | Description |
|------|--------------|
| **1. Setup** | Import libraries and authenticate with Azure AD using a Service Principal. |
| **2. WIQL Query** | Retrieve work item IDs from a selected project and area path. |
| **3. Data Retrieval** | Collect work item details and revisions in batches. |
| **4. Tag Mapping** | Map tags to specific services or business domains. |
| **5. Flattening Function** | Convert nested JSON data into flat tables ready for analysis. |

## 📊 Sample Power BI Insights

Below are some sample Power BI visuals generated using the dataset built by this notebook.  
These dashboards illustrate how DevOps data can be transformed into actionable insights.

<p align="start">
  <img src="./images/dashboard_tasks.png" alt="Power BI Tasks Overview" width="50%"/>
</p>

<p align="start">
  <img src="./images/dashboard_cycle_time.png" alt="Cycle Time per Task" width="50%"/>
</p>

<p align="start">
  <img src="./images/dashboard_CFD.png" alt="Cumulative Flow Diagram" width="50%"/>
</p>

## 📚 References

- [Azure DevOps REST API Documentation](https://learn.microsoft.com/en-us/rest/api/azure/devops/?view=azure-devops-rest-7.1)  
- [Microsoft Fabric Documentation](https://learn.microsoft.com/en-us/fabric/)  
- [Azure Identity SDK for Python](https://learn.microsoft.com/en-us/python/api/overview/azure/identity-readme)

---

### 🧩 Author
**Henrique Givisiez**  
*Cloud & Data Engineering | FinOps Practitioner*  
[LinkedIn](https://www.linkedin.com/in/henrique-givisiez)

# 📊 Integração com a API do Azure Boards no Microsoft Fabric  

## 🧠 Visão Geral do Projeto

Este projeto demonstra como utilizei a **API REST do Azure Boards** para atender a um objetivo específico de dados dentro da minha organização.  
O notebook conecta-se de forma segura ao **Azure DevOps**, obtém dados de Work Items via **consultas WIQL**, e os processa para análise utilizando **Python**, **Pandas** e **PySpark** — tudo dentro do ambiente do **Microsoft Fabric**.

## 🚀 Principais Recursos

- 🔐 **Autenticação Segura:** via Azure AD com Service Principal e segredos no **Azure Key Vault**.  
- 📡 **Extração de Dados:** coleta automatizada de Work Items através da **API WIQL**.  
- 🧩 **Enriquecimento de Dados:** coleta de metadados e histórico de revisões.  
- 🧱 **Transformação de Dados:** conversão de estruturas JSON em formato tabular.  
- 📑 **Mapeamento de Tags de Serviço:** categorização de Work Items por áreas.  
- 🧠 **Execução no Fabric:** pipeline completo dentro de **Notebooks do Microsoft Fabric**.

## ⚙️ Ambiente

O projeto foi desenvolvido e executado integralmente no **Microsoft Fabric**, que oferece integração nativa com serviços do Azure e gerenciamento seguro de credenciais via `notebookutils.credentials`.

> 💡 **Recomendação:**  
> Recomendo executar este notebook diretamente dentro do **Microsoft Fabric**, pois ele simplifica o acesso ao Key Vault, à API do Azure DevOps e ao cluster Spark.

## 🧾 Resumo do Código

| Etapa | Descrição |
|-------|------------|
| **1. Configuração** | Importa bibliotecas e autentica com o Azure AD usando uma Service Principal. |
| **2. Consulta WIQL** | Recupera IDs de Work Items de um projeto e área específicos. |
| **3. Coleta de Dados** | Busca detalhes e revisões dos Work Items em blocos. |
| **4. Mapeamento de Tags** | Associa tags de serviços a cada item. |
| **5. Flattening** | Transforma JSONs complexos em tabelas planas prontas para análise. |

## 📊 Exemplos de Dashboards no Power BI

Abaixo estão alguns exemplos de dashboards desenvolvidos a partir dos dados processados neste notebook.  
Eles ilustram como transformar dados do DevOps em insights visuais e gerenciais.

<p align="start">
  <img src="./images/dashboard_tasks.png" alt="Power BI Tasks Overview" width="50%"/>
</p>

<p align="start">
  <img src="./images/dashboard_cycle_time.png" alt="Cycle Time per Task" width="50%"/>
</p>

<p align="start">
  <img src="./images/dashboard_CFD.png" alt="Cumulative Flow Diagram" width="50%"/>
</p>

## 📚 Referências

- [Documentação da API REST do Azure DevOps](https://learn.microsoft.com/pt-br/rest/api/azure/devops/?view=azure-devops-rest-7.1)  
- [Documentação do Microsoft Fabric](https://learn.microsoft.com/pt-br/fabric/)  
- [SDK do Azure Identity para Python](https://learn.microsoft.com/pt-br/python/api/overview/azure/identity-readme)

---

### 🧩 Autor
**Henrique Givisiez**  
*Engenharia de Dados | Cloud | FinOps Practitioner*  
[LinkedIn](https://www.linkedin.com/in/henrique-givisiez)
