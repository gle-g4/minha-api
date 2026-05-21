# API de Produtos de Cabelo

API REST para gerenciamento de um catálogo de produtos capilares. Permite cadastrar, listar, buscar, atualizar e remover produtos, além de registrar avaliações de clientes para cada item.

## Documentação publicada

[https://gle-g4.github.io/minha-api](https://gle-g4.github.io/minha-api)

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/produtos` | Lista todos os produtos do catálogo |
| POST | `/produtos` | Cadastra um novo produto |
| GET | `/produtos/{id}` | Busca um produto pelo ID |
| PUT | `/produtos/{id}` | Atualiza os dados de um produto |
| DELETE | `/produtos/{id}` | Remove um produto pelo ID |
| POST | `/produtos/{id}/avaliacoes` | Adiciona uma avaliação de cliente |

## Pipeline CI/CD

A cada `git push` na branch `main`:
1. O Spectral valida o contrato `openapi.yaml`
2. O Redoc gera a documentação em HTML
3. O GitHub Pages publica a documentação automaticamente
