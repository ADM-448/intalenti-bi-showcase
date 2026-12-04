# InTalenti BI — Analytics & Remuneração (Architecture Showcase)

> **Showcase de Arquitetura:** Este repositório apresenta o desenho arquitetural e o pipeline de dados do **InTalenti BI**. O código-fonte proprietário é mantido em repositório privado.

## Problema Resolvido

Equipes de RH e Remuneração lidam com planilhas heterogêneas de salários, formatos inconsistentes de moeda, nomenclaturas divergentes de cargos e dificuldade para comparar a folha interna com o mercado real e pisos sindicais.

O **InTalenti BI** resolve esse gargalo com um motor em **Laravel 11** que normaliza planilhas Excel/CSV em lote, coleta faixas salariais de mercado de forma assíncrona via filas e oferece simulações financeiras de planos de cargos, salários e dissídios.

---

## Arquitetura (Pipeline de Ingestão, Normalização & Queues)

```mermaid
flowchart LR
    XLS[Planilhas Excel / CSV] --> IMP[ImportController]
    IMP --> SP[SpreadsheetParserService]
    SP --> BCP[BrazilianCurrencyParser]
    SP --> CNS[CargoNormalizerService / StringNormalizer]
    BCP & CNS --> DB[(MySQL - Base Salarial Normalizada)]

    CRON[Scheduler Semanal] -->|Dispatch| Q[Laravel Queues]
    Q --> JOB[ScrapeMarketSalaryJob]
    JOB --> MK[MarketSalary Providers]
    MK --> DB

    DB --> DASH[SalaryDashboardController & BenchmarkController]
    DB --> PLAN[PlanoCargosController & ConvencaoController]
    DASH & PLAN --> UI[Dashboard Executivo Chart.js + Relatórios PDF]
```

### Camadas Principais
- **Pipeline de Ingestão:** `ImportController` + `SpreadsheetParserService` com parsers dedicados (`BrazilianCurrencyParser`, `CargoNormalizerService`).
- **Coleta Assíncrona de Mercado:** Workers em fila (`ScrapeMarketSalaryJob`) executando atualizações semanais por região e senioridade.
- **Módulos Analíticos:** `SalaryDashboardController` (quartis e dispersão), `BenchmarkController`, `PlanoCargosController` e `ConvencaoController`.

---

## Stack Utilizada

- **Back-end:** PHP 8+, Laravel 11, Service Layer, Jobs & Queues
- **Processamento & Coleta:** Ingestão Excel/CSV, Web Scraping assíncrono, Normalização semântica/fonética
- **Banco de Dados:** MySQL
- **Visualização & Relatórios:** Blade, Chart.js, exportação de relatórios executivos em PDF

---

## Funcionalidades-Chave

- **Ingestão e Saneamento em Lote:** Leitura de planilhas legadas com conversão segura de moedas (BRL/USD) e padronização de cargos.
- **Benchmarking de Mercado Automatizado:** Cruzamento entre salários internos e faixas coletadas do mercado por cargo, região e nível.
- **Simulador de Planos de Carreira:** Projeção de impacto financeiro na folha para reajustes e enquadramentos salariais.
- **Auditoria de Convenções Coletivas:** Validação de conformidade frente a pisos sindicais e regras de dissídio.

---

## Link de Demo / Acesso

- **Status:** Sistema corporativo de uso interno/privado (arquitetura demonstrada neste repositório; código-fonte restrito).
- **Contato para demonstração técnica:** [linkedin.com/in/ademar-teisen](https://www.linkedin.com/in/ademar-teisen/) | ademarteisen2004@gmail.com
