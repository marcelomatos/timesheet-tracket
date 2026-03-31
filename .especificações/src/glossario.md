# Glossario Unico do Projeto

## Objetivo

Centralizar os termos oficiais do projeto para eliminar ambiguidade entre negocio, produto, dados, APIs e implementacao.

## Regras de uso

- Cada termo deve possuir um nome canonico unico
- Sinonimos devem ser listados explicitamente
- Termos proibidos ou ambiguos devem ser registrados quando houver risco de uso incorreto
- Requisitos, dados e APIs devem usar exatamente o termo canonico definido aqui

## Estrutura obrigatoria por termo

| Campo | Preenchimento obrigatorio |
| --- | --- |
| Termo canonico | Sim |
| Definicao | Sim |
| Categoria | Sim |
| Sinonimos aceitos | Sim |
| Termos proibidos ou ambiguos | Sim |
| Contexto de uso | Sim |
| Fonte | Sim |
| Documentos relacionados | Sim |
| Status | Sim |

## Entradas

### Template de termo

| Campo | Valor |
| --- | --- |
| Termo canonico | `[Preencher]` |
| Definicao | `[Preencher]` |
| Categoria | `[Negocio | Produto | Dado | API | Arquitetura | Operacao]` |
| Sinonimos aceitos | `[Preencher ou informar N/A]` |
| Termos proibidos ou ambiguos | `[Preencher ou informar N/A]` |
| Contexto de uso | `[Preencher]` |
| Fonte | `[Workshop, reuniao, regra de negocio, sistema legado, etc.]` |
| Documentos relacionados | `[Links ou caminhos relativos]` |
| Status | `[Rascunho | Validado | Obsoleto]` |

## Termos registrados

### Timesheet

| Campo | Valor |
| --- | --- |
| Termo canonico | `Timesheet` |
| Definicao | Registro estruturado do tempo trabalhado pelo usuario com base em evidencias de atividade capturadas pelo sistema e por integracoes externas |
| Categoria | `Negocio` |
| Sinonimos aceitos | `Apontamento de horas` |
| Termos proibidos ou ambiguos | `Ponto`, `log generico`, `agenda` |
| Contexto de uso | Utilizado em requisitos, regras de negocio, dados consolidados e interfaces do produto |
| Fonte | Visao inicial do produto |
| Documentos relacionados | `dados/dicionario-de-dados.md`, `apis/catalogo-de-apis.md` |
| Status | `Rascunho` |
