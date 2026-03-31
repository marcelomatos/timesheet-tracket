# Catalogo de APIs e Integracoes

## Objetivo

Mapear de forma padronizada todas as APIs, webhooks, conectores e integracoes utilizados pelo projeto.

## Regras de uso

- Nenhuma API ou integracao existe oficialmente sem registro neste documento
- Cada API deve possuir owner, objetivo de negocio, contrato, autenticacao e status
- Endpoints e payloads devem referenciar nomes canonicos do glossario e do dicionario de dados
- Alteracoes de versao, autenticacao ou contrato devem atualizar este documento antes da implementacao

## Classificacao permitida

| Campo | Valores permitidos |
| --- | --- |
| Tipo | `Interna`, `Externa`, `Terceiro`, `Webhook`, `Batch` |
| Status | `Rascunho`, `Planejada`, `Ativa`, `Deprecada`, `Descontinuada` |
| Criticidade | `Baixa`, `Media`, `Alta`, `Critica` |

## Campos obrigatorios por API

| Campo | Obrigatorio |
| --- | --- |
| Nome da API | Sim |
| Tipo | Sim |
| Objetivo de negocio | Sim |
| Sistemas envolvidos | Sim |
| Owner | Sim |
| Autenticacao e autorizacao | Sim |
| Ambiente | Sim |
| Base URL ou origem | Sim |
| Operacoes principais | Sim |
| Contrato detalhado | Sim |
| Rate limit, timeout e retry | Sim |
| Observabilidade | Sim |
| Dados pessoais ou sensiveis | Sim |
| Dependencias | Sim |
| Riscos e fallback | Sim |
| Versao | Sim |
| Status | Sim |

## Tabela mestre

| Nome da API | Tipo | Objetivo de negocio | Sistemas envolvidos | Owner | Autenticacao e autorizacao | Ambiente | Base URL ou origem | Operacoes principais | Contrato detalhado | Rate limit, timeout e retry | Observabilidade | Dados pessoais ou sensiveis | Dependencias | Riscos e fallback | Versao | Status | Criticidade |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `Activity Ingestion API` | `Interna` | Receber e normalizar sinais de atividade para consolidacao posterior | Aplicacao, conectores, fila ou gateway | `[Preencher]` | `[Preencher]` | `[Local | Dev | Homolog | Prod]` | `[Preencher]` | `POST /activity-signals` | `integracoes/activity-ingestion-api.md` | `[Preencher]` | `[Logs, traces, metricas]` | `Sim, dependendo do payload` | `Identity provider, filas, banco` | `[Preencher]` | `v0` | `Rascunho` | `Alta` |

## Integracoes registradas

- `Activity Ingestion API`: ver `integracoes/activity-ingestion-api.md`
