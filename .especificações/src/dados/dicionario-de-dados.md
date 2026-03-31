# Dicionario de Dados

## Objetivo

Documentar de forma rigida e unica as entidades, atributos, regras, origens e sensibilidades dos dados do projeto.

## Regras de uso

- Nenhuma entidade ou campo existe oficialmente sem registro neste documento
- Todo campo deve usar um nome canonico estavel em `snake_case`
- Toda descricao funcional deve usar termos canonicos do glossario
- Campos sensiveis ou pessoais devem ser identificados explicitamente
- Toda alteracao relevante deve atualizar este documento antes da implementacao

## Estrutura obrigatoria por entidade

Cada entidade deve conter:

- objetivo da entidade
- owner funcional
- origem principal
- documentos relacionados
- tabela completa de atributos

## Campos obrigatorios por atributo

| Campo | Obrigatorio |
| --- | --- |
| Entidade | Sim |
| Campo | Sim |
| Descricao funcional | Sim |
| Tipo logico | Sim |
| Tipo fisico | Sim |
| Obrigatorio | Sim |
| Valor padrao | Sim |
| Dominio ou formato | Sim |
| Regra de validacao | Sim |
| Origem do dado | Sim |
| Destino ou consumidores | Sim |
| Dado pessoal | Sim |
| Dado sensivel | Sim |
| Chave | Sim |
| Exemplo | Sim |
| Observacoes | Sim |

## Template de entidade

### `[NomeDaEntidade]`

**Objetivo:** `[Preencher]`  
**Owner funcional:** `[Preencher]`  
**Origem principal:** `[Preencher]`  
**Documentos relacionados:** `[Preencher]`

| Entidade | Campo | Descricao funcional | Tipo logico | Tipo fisico | Obrigatorio | Valor padrao | Dominio ou formato | Regra de validacao | Origem do dado | Destino ou consumidores | Dado pessoal | Dado sensivel | Chave | Exemplo | Observacoes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `[NomeDaEntidade]` | `[campo_exemplo]` | `[Preencher]` | `[Preencher]` | `[Preencher]` | `[Sim/Não]` | `[Preencher ou N/A]` | `[Preencher]` | `[Preencher]` | `[Preencher]` | `[Preencher]` | `[Sim/Não]` | `[Sim/Não]` | `[PK/FK/UK/N/A]` | `[Preencher]` | `[Preencher]` |

## Entidades registradas

### TimesheetEntry

**Objetivo:** Consolidar uma unidade rastreavel de tempo trabalhado do usuario com base em sinais de atividade.  
**Owner funcional:** `[Preencher]`  
**Origem principal:** Eventos do sistema e integracoes externas.  
**Documentos relacionados:** `../glossario.md`, `../apis/catalogo-de-apis.md`

| Entidade | Campo | Descricao funcional | Tipo logico | Tipo fisico | Obrigatorio | Valor padrao | Dominio ou formato | Regra de validacao | Origem do dado | Destino ou consumidores | Dado pessoal | Dado sensivel | Chave | Exemplo | Observacoes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TimesheetEntry` | `timesheet_entry_id` | Identificador unico do registro de timesheet | Identificador | UUID | Sim | Gerado pelo sistema | UUID v4 | Deve ser unico e imutavel | Aplicacao | Persistencia, APIs, auditoria | Nao | Nao | PK | `550e8400-e29b-41d4-a716-446655440000` | Chave primaria tecnica |
| `TimesheetEntry` | `user_id` | Identificador do usuario ao qual o registro pertence | Identificador | UUID | Sim | N/A | UUID | Deve referenciar usuario valido | Identity provider ou base interna | Regras de consolidacao, consultas e auditoria | Sim | Nao | FK | `c1df2f4a-1d6d-45b4-a9f5-7e331f5a3b80` | Relaciona o apontamento ao usuario |
| `TimesheetEntry` | `started_at` | Data e hora de inicio da atividade consolidada | Data e hora | TIMESTAMP WITH TIME ZONE | Sim | N/A | ISO 8601 | Deve ser menor que `ended_at` quando preenchido | Aplicacao | Calculo de duracao e relatorios | Nao | Nao | N/A | `2026-03-31T09:00:00Z` | Base para calculo temporal |
| `TimesheetEntry` | `ended_at` | Data e hora de fim da atividade consolidada | Data e hora | TIMESTAMP WITH TIME ZONE | Nao | N/A | ISO 8601 | Deve ser maior que `started_at` | Aplicacao | Calculo de duracao e relatorios | Nao | Nao | N/A | `2026-03-31T10:30:00Z` | Pode nao existir enquanto a atividade estiver aberta |
| `TimesheetEntry` | `activity_source` | Origem principal usada para consolidar a atividade | Enumeracao | VARCHAR(50) | Sim | N/A | `system`, `teams`, `outlook`, `m365`, `manual` | Deve pertencer ao dominio permitido | Integracoes e regras de consolidacao | Analise, filtros e rastreabilidade | Nao | Nao | N/A | `teams` | Usar valores canonicos do dominio |
