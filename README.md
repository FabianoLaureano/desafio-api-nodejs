# API

Uma simples API para gerenciar cursos.

## Tecnologias

- [Node.js](https://nodejs.org/en/)
- [Fastify](https://www.fastify.io/)
- [Drizzle ORM](https://orm.drizzle.team/)
- [PostgreSQL](https://www.postgresql.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vitest](https://vitest.dev/)
- [Zod](https://zod.dev/)

## Configuração

1. Clone o repositório
2. Instale as dependências com `npm install`
3. Inicie o banco de dados com `docker-compose up -d`
4. Rode as migrations com `npm run db:migrate`
5. Inicie o servidor com `npm run dev`
6. A documentação da API estará disponível em [http://localhost:3333/docs](http://localhost:3333/docs)

## Fluxo Principal

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant AuthMiddleware
    participant RoleMiddleware
    participant Handler
    participant Database

    Client->>Server: Request
    Server->>AuthMiddleware: Verifica JWT
    AuthMiddleware-->>Server: JWT Válido
    Server->>RoleMiddleware: Verifica permissão
    RoleMiddleware-->>Server: Permissão OK
    Server->>Handler: Processa requisição
    Handler->>Database: Interage com o banco
    Database-->>Handler: Retorna dados
    Handler-->>Server: Retorna resposta
    Server-->>Client: Response
```
