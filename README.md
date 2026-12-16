<div align="center">

# Roberto Carlos da Silva

### Arquitetura e Engenharia de Dados · Governança de Dados · Automação (RPA) e IA

**Vitória, ES — Brasil** · +10 anos unindo **Tecnologia, Dados e Gestão Operacional**  
Pós-Graduação em **Engenharia de Dados (PUC Minas)** · Graduado em **ADS** e **Administração**

<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-roberto--cs-0F2942?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roberto-cs)
[![E-mail](https://img.shields.io/badge/E--mail-robertonortem%40gmail.com-0F5278?style=for-the-badge&logo=gmail&logoColor=white)](mailto:robertonortem@gmail.com)
[![GitHub](https://img.shields.io/badge/Portf%C3%B3lio-robertonortem-1E293B?style=for-the-badge&logo=github&logoColor=white)](https://github.com/robertonortem)

</div>

---

## Sobre Mim

Combino domínio técnico em **arquitetura, engenharia e qualidade de dados** com vivência executiva em gestão e processos corporativos para traduzir regras de negócio em plataformas **confiáveis, rastreáveis e escaláveis**.

- **Atuação atual:** Analista de Sistemas focado em arquitetura de dados operacionais, pipelines ETL/ELT (Python/Pandas), modelagem SQL (PostgreSQL), dados de dispositivos IoT/ambientais e sustentação Linux/Docker em núcleo de P&D.
- **Especialidade:** **Governança de Dados** (ciclo de vida, catalogação, metadados, glossário, linhagem e conformidade LGPD), **Qualidade de Dados** (validação automatizada e quarentena), **Automação de Processos (RPA/n8n/Selenium)** e **Inteligência Artificial aplicada com uso responsável**.

---

## Projeto em Destaque

### [Weather Analytics Platform — Medallion, Governança e DataOps](https://github.com/robertonortem/weather-analytics-platform)

[![DataOps CI](https://github.com/robertonortem/weather-analytics-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/robertonortem/weather-analytics-platform/actions/workflows/ci.yml)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-0F5278.svg)](https://github.com/robertonortem/weather-analytics-platform)
[![Architecture](https://img.shields.io/badge/Architecture-Medallion-0F2942.svg)](https://github.com/robertonortem/weather-analytics-platform/blob/main/docs/ARCHITECTURE.md)

Plataforma modular em **Python 3.11 + SQLite** que demonstra na prática os pilares de **Arquitetura, Governança, Segurança e Observabilidade de Dados** aplicados às 27 capitais brasileiras:

- **Arquitetura Medallion:** camada **Bronze** (`weather_raw_bronze`), **Silver** (`weather_data` com migração idempotente), **Quarentena** (`weather_quarantine`), **Linhagem** (`etl_runs`) e **Views Gold** analíticas e de governança.
- **Data Quality Gate:** motor com 9 regras de contrato (completude, faixas físicas, consistência térmica e geografia Brasil), cálculo de *quality score* e isolamento automático de inconsistências.
- **Artefatos Formais de Governança:** [Catálogo YAML](https://github.com/robertonortem/weather-analytics-platform/blob/main/governance/data_catalog.yaml) validado em CI, [Glossário de Negócios](https://github.com/robertonortem/weather-analytics-platform/blob/main/governance/business_glossary.md), [Linhagem](https://github.com/robertonortem/weather-analytics-platform/blob/main/governance/data_lineage.md) e [Matriz de Classificação & LGPD](https://github.com/robertonortem/weather-analytics-platform/blob/main/governance/data_classification.md).
- **Ciclo de Vida do Dado:** camada Bronze *append-only* (trigger SQLite) e **política de retenção executável** lida do catálogo, com modo simulação antes do expurgo.
- **Segurança & DataOps:** credenciais via variável de ambiente ou cofre local **Fernet (AES-128 + HMAC-SHA256 / PBKDF2 100k)** ([SECURITY.md](https://github.com/robertonortem/weather-analytics-platform/blob/main/SECURITY.md)), *retry* com backoff exponencial, margem FinOps de cota diária, suíte `pytest` e **GitHub Actions CI**.

---

## Arquitetura de Referência (Como Eu Projeto Soluções de Dados)

```mermaid
flowchart LR
    SRC["Fontes<br/>APIs · IoT · Sistemas Legados"]
    ING["Ingestão Resiliente<br/>Retry · Rate Limit · Bronze"]
    DQ{"Data Quality Gate<br/>Validação & Contrato"}
    SIL["Camada Silver<br/>Modelagem SQL + Linhagem"]
    QUA["Quarentena<br/>Auditoria de Inconsistências"]
    GLD["Camada Gold & Consumo<br/>SIG · Analytics · RPA · IA"]
    GOV["Governança Transversal<br/>Catálogo · Metadados · LGPD · Observabilidade · FinOps"]

    SRC --> ING --> DQ
    DQ -- "Conforme" --> SIL --> GLD
    DQ -- "Não conforme" --> QUA
    GOV -.-> ING
    GOV -.-> SIL
    GOV -.-> GLD
```

---

## Stack Técnica e Competências

| Pilar | Tecnologias, Padrões e Práticas |
|---|---|
| **Governança & Qualidade** | Ciclo de Vida, Catálogo de Dados (YAML), Metadados, Glossário de Negócios, Linhagem (Data Lineage), Data Quality Gate, Quarentena, Classificação de Dados e **LGPD** |
| **Arquitetura & Engenharia** | **Python**, Pandas, **SQL Avançado** (PostgreSQL, MySQL, SQLite), NoSQL, Pipelines **ETL/ELT**, Arquitetura **Medallion** (Bronze/Silver/Gold), APIs RESTful, Webhooks, Mensageria, **Azure**, DW / Data Lake / Lakehouse |
| **Automação (RPA) & IA** | **n8n**, **Python**, **Selenium**, RPA, Integração de Sistemas, Pipelines de Preparação de Dados, **Agentes de IA** e Governança de IA (rastreabilidade, mitigação de riscos e uso responsável) |
| **DataOps, Infra & Gestão** | **Linux**, **Docker**, Git/GitHub Actions (CI/CD), Pytest, Ruff, **Observabilidade**, **FinOps**, Scrum/Kanban, Sistemas de Informação Gerencial (SIG) e Planejamento Estratégico |

---

## Formação Acadêmica

- **Pós-Graduação Lato Sensu em Engenharia de Dados** — PUC Minas *(2026 – 2027 · Em andamento)*
- **Bacharelado em Administração** — Estácio *(Concluído)*
- **Tecnólogo em Análise e Desenvolvimento de Sistemas** — Estácio *(Concluído)*
- **Extensão em JavaScript, Node.js e Desenvolvimento Web** — IFES *(Concluído)*

---

<div align="center">

*Dados governados, rastreáveis e confiáveis transformam operação em vantagem estratégica.*

</div>
