# API de precificação de planos

Motor de cotações com regras de preço, tabelas, integração por API e persistência SQL.

**Estado:** Aplicação em evolução.

## Tecnologias

Go, PostgreSQL, OpenAPI.

## Problema e abordagem

Concentra regras de cotação em um serviço que pode ser integrado a outros sistemas. Os contratos incluem identificadores de orçamento, integrantes, plano, cobertura e versão da tabela aplicada.

- Motor de precificação separado da camada HTTP.
- Cálculos e tabelas com testes unitários no domínio.
- Adaptadores de armazenamento em memória e PostgreSQL.
- Especificação OpenAPI e documentação de contratos.

Comece por [contratos da API](docs/api.md) e [arquitetura](docs/arquitetura.md). O ponto de entrada é `cmd/api/main.go`; a configuração é definida em `.env.example` e `internal/config/config.go`. Os testes de domínio estão em `internal/pricing`.

## Como o projeto está organizado

- [`internal/pricing/quote.go`](internal/pricing/quote.go)
- [`internal/pricing/quote_test.go`](internal/pricing/quote_test.go)
- [`docs/api.md`](docs/api.md)

## Exploração e execução

Dependências e comandos estão definidos em [`go.mod`](go.mod), [`flake.nix`](flake.nix).

As instruções técnicas anteriores foram preservadas em [Documentação anterior](https://github.com/GabeMCM/Pagliaro---Precificador/blob/1db32f4c323d4c564cb979e07a1fe208a3428cc7/README.md). Elas podem conter referências específicas do ambiente original.

Esta apresentação foi preparada a partir de leitura estática do código. A execução, as integrações externas e os testes da aplicação não foram validados nesta revisão.

## Escopo e limitações

As fórmulas representam regras do projeto; sua adequação comercial exige validação de negócio.
