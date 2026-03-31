# Modelo de Entidades

## Objetivo

Descrever as entidades de negocio e suas relacoes de forma complementar ao dicionario de dados.

## Regras de uso

- Este documento nao substitui o dicionario de dados
- Toda entidade citada aqui deve existir em `dicionario-de-dados.md`
- Todo nome de entidade deve seguir o nome canonico definido no dicionario

## Diagrama

```mermaid
erDiagram
    USER ||--o{ TIMESHEET_ENTRY : owns
    ACTIVITY_SIGNAL ||--o{ TIMESHEET_ENTRY : contributes_to
```

## Entidades previstas

| Entidade | Papel | Status | Documento canonico |
| --- | --- | --- | --- |
| `USER` | Representa o usuario do sistema | Rascunho | `dicionario-de-dados.md` |
| `ACTIVITY_SIGNAL` | Representa um sinal bruto de atividade recebido de sistema ou integracao | Rascunho | `dicionario-de-dados.md` |
| `TIMESHEET_ENTRY` | Representa o registro consolidado de atividade para fins de timesheet | Rascunho | `dicionario-de-dados.md` |
