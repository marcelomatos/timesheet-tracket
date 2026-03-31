# Governanca Documental

## Objetivo

Definir as regras obrigatorias para manter a documentacao do projeto consistente, rastreavel e auditavel.

## Fontes canonicas

As seguintes fontes sao obrigatorias e possuem autoridade sobre seus respectivos dominios:

| Dominio | Documento canonico | Regra |
| --- | --- | --- |
| Termos e conceitos | `glossario.md` | Nenhum documento pode redefinir um termo existente sem atualizar este arquivo |
| Dados e campos | `dados/dicionario-de-dados.md` | Nenhum campo, entidade ou atributo existe oficialmente sem registro aqui |
| APIs e integracoes | `apis/catalogo-de-apis.md` | Nenhuma API, endpoint ou integracao existe oficialmente sem registro aqui |
| Decisoes de arquitetura | `arquitetura/adr/` | Toda decisao arquitetural relevante deve ter um ADR proprio |

## Regras obrigatorias

1. Todo documento deve ser escrito em Markdown.
2. Todo diagrama deve ser definido como codigo, preferencialmente em Mermaid.
3. Todo termo de negocio novo deve ser adicionado ao glossario antes de aparecer em requisitos, dados ou APIs.
4. Todo atributo de dado novo deve ser adicionado ao dicionario de dados antes de aparecer em payloads, tabelas ou contratos.
5. Toda API nova deve ser registrada no catalogo de APIs antes da implementacao ou consumo.
6. Todo documento deve usar os nomes canonicos definidos no glossario, no dicionario de dados e no catalogo de APIs.
7. Toda decisao arquitetural relevante deve ser registrada em um ADR antes ou durante sua adocao.
8. Nao e permitido duplicar definicoes em mais de um documento. Os demais arquivos devem referenciar a fonte canonica.

## Convencoes de escrita

- Usar titulos claros e estaveis
- Evitar sinonimos livres para o mesmo conceito
- Registrar decisoes de negocio e tecnicas com data e contexto
- Explicitar quando uma informacao e hipotese, decisao ou implementacao confirmada

## Convencoes de naming

- Entidades e conceitos: `PascalCase` quando forem nomes logicos formais
- Campos e atributos: `snake_case`
- APIs e integracoes: nome estavel, curto e orientado ao dominio
- Arquivos Markdown: `kebab-case.md`, exceto os documentos canonicos principais ja definidos nesta estrutura
- ADRs: `NNNN-titulo-curto.md`

## Rastreabilidade minima

Sempre que aplicavel, cada documento deve informar:

- origem da informacao
- owner responsavel
- status da definicao
- documentos relacionados
- ultima atualizacao relevante
