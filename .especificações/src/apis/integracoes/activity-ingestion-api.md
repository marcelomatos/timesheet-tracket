# Activity Ingestion API

## Identificacao

| Campo | Valor |
| --- | --- |
| Nome da API | `Activity Ingestion API` |
| Tipo | `Interna` |
| Objetivo de negocio | Receber sinais de atividade e normalizar os dados para consolidacao de timesheet |
| Owner | `[Preencher]` |
| Status | `Rascunho` |
| Versao | `v0` |
| Criticidade | `Alta` |

## Sistemas envolvidos

- Aplicacao principal
- Conectores de captura de atividade
- Camada de persistencia

## Autenticacao e autorizacao

- Modelo: `[Preencher]`
- Credenciais: `[Preencher]`
- Escopos ou permissoes: `[Preencher]`

## Operacoes

| Metodo | Endpoint | Objetivo | Idempotencia | Autorizacao | Observacoes |
| --- | --- | --- | --- | --- | --- |
| `POST` | `/activity-signals` | Receber um novo sinal bruto de atividade | `[Sim/Não]` | `[Preencher]` | `[Preencher]` |

## Contrato do request

### `POST /activity-signals`

**Descricao:** Recebe um evento bruto de atividade originado de sistema operacional ou integracao externa.

#### Exemplo de payload

```json
{
  "user_id": "c1df2f4a-1d6d-45b4-a9f5-7e331f5a3b80",
  "activity_source": "teams",
  "occurred_at": "2026-03-31T09:05:00Z",
  "activity_type": "meeting_started",
  "external_reference": "meeting-123"
}
```

#### Mapeamento de campos

| Campo da API | Campo canonico no dicionario | Obrigatorio | Regra |
| --- | --- | --- | --- |
| `user_id` | `TimesheetEntry.user_id` | Sim | Deve identificar um usuario valido |
| `activity_source` | `TimesheetEntry.activity_source` | Sim | Deve usar dominio canonico |
| `occurred_at` | `[Definir no dicionario]` | Sim | Deve estar em ISO 8601 |
| `activity_type` | `[Definir no dicionario]` | Sim | Deve pertencer ao dominio funcional previsto |
| `external_reference` | `[Definir no dicionario]` | Nao | Identificador da origem quando existir |

## Respostas

| Status code | Quando usar | Corpo esperado |
| --- | --- | --- |
| `202` | Evento aceito para processamento | Confirmacao minima com identificador de rastreio |
| `400` | Payload invalido | Erro de validacao com detalhes |
| `401` | Credenciais ausentes ou invalidas | Erro padrao de autenticacao |
| `403` | Sem permissao para publicar eventos | Erro padrao de autorizacao |
| `429` | Limite excedido | Orientacao de retry |
| `500` | Falha inesperada | Erro interno sem exposicao de detalhes sensiveis |

## Politicas operacionais

- Timeout: `[Preencher]`
- Retry: `[Preencher]`
- Rate limit: `[Preencher]`
- Observabilidade: logs estruturados, metricas de volume, taxa de erro e latencia, traces distribuidos quando aplicavel

## Seguranca e conformidade

- Dados pessoais: `Sim`
- Dados sensiveis: `[Preencher]`
- Base legal ou regra de tratamento: `[Preencher]`
- Regras de mascaramento ou retencao: `[Preencher]`

## Dependencias

- `glossario.md`
- `../dados/dicionario-de-dados.md`
- Sistema de autenticacao
- Persistencia de sinais de atividade

## Riscos e fallback

- Risco de payloads inconsistentes entre conectores
- Risco de duplicidade de eventos
- Necessidade de trilha de auditoria para investigacao operacional

## Historico de decisoes

| Data | Decisao | Responsavel |
| --- | --- | --- |
| `[AAAA-MM-DD]` | `[Preencher]` | `[Preencher]` |
