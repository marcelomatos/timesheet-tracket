# Especificacoes

Esta pasta concentra os artefatos de produto, negocio, funcao e arquitetura produzidos ao longo do projeto.

## Estrutura

- `src`: arquivos-fonte editaveis das especificacoes, requisitos e documentos tecnicos
- `docs`: versoes publicaveis, imagens e materiais consolidados

### Organizacao de `src`

- `glossario.md`: fonte unica de verdade para termos do projeto
- `governanca-documental.md`: regras obrigatorias de escrita e manutencao
- `requisitos/`: requisitos funcionais, nao funcionais e regras de negocio
- `dados/`: dicionario de dados, modelo de entidades e padroes de informacao
- `apis/`: catalogo de APIs, integracoes e contratos
- `arquitetura/`: decisoes tecnicas, diagramas e visoes arquiteturais
  - `adr/`: Architecture Decision Records

## Uso sugerido

- Documentos de descoberta e objetivos do produto em `src`
- Requisitos funcionais e nao funcionais em `src`
- Decisoes tecnicas e arquitetura em `src`
- Exportacoes, anexos e imagens em `docs`

## Regras basicas

- Todo termo de negocio deve nascer ou ser atualizado em `src/glossario.md`
- Todo campo de dados deve ser registrado em `src/dados/dicionario-de-dados.md`
- Toda API ou integracao deve ser registrada em `src/apis/catalogo-de-apis.md`
- Toda decisao arquitetural relevante deve ser registrada em `src/arquitetura/adr/`
- Nenhum documento deve redefinir termos, campos ou integracoes ja documentados nas fontes canonicas
