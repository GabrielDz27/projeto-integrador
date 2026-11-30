# SCM â€” Sistema de Controle para Microempreendedores Individuais

O SCM Ã© um projeto integrador voltado ao apoio da rotina administrativa e financeira de MEIs. A proposta Ã© reunir em uma aplicaÃ§Ã£o o cadastro de clientes, serviÃ§os e fornecedores, o acompanhamento de lanÃ§amentos e obrigaÃ§Ãµes do DAS e uma visÃ£o resumida da operaÃ§Ã£o. Isso reduz a dispersÃ£o de informaÃ§Ãµes e facilita o acompanhamento de recebimentos, documentos fiscais e vencimentos.

O repositÃ³rio Ã© dividido em `api/scm` (API REST em Java/Spring Boot) e `front/scm` (aplicaÃ§Ã£o web Angular). A API aplica as regras de negÃ³cio e persiste os dados em PostgreSQL; o front oferece as telas e consome os endpoints via HTTP.

## MÃ³dulos

- AutenticaÃ§Ã£o, cadastro de usuÃ¡rio e recuperaÃ§Ã£o de senha.
- Clientes, com filtros, ativaÃ§Ã£o/desativaÃ§Ã£o e histÃ³rico de alteraÃ§Ãµes.
- ServiÃ§os e fornecedores.
- LanÃ§amentos financeiros vinculados a cliente, com status de recebimento e indicador de nota fiscal.
- ObrigaÃ§Ãµes DAS vinculadas a cliente, com competÃªncia, vencimento, pagamento e consultas de prÃ³xima obrigaÃ§Ã£o e sÃ©ries mensais.
- InÃ­cio/dashboard com indicadores consolidados.

## Fluxo da aplicaÃ§Ã£o

```mermaid
flowchart LR
    U[Pessoa usuÃ¡ria] -->|navega e preenche formulÃ¡rios| F[Front Angular]
    F -->|HTTP /api| A[API Spring Boot]
    A -->|valida e aplica regras| S[ServiÃ§os de domÃ­nio]
    S --> R[RepositÃ³rios JPA]
    R --> D[(PostgreSQL)]
    A -->|JWT nas rotas protegidas| F
    M[Flyway migrations] --> D
```

## Executar com Docker

Requer Docker com Docker Compose. Na raiz do repositÃ³rio:

```bash
docker compose up --build
```

Acesse o front em `http://localhost:4200`, a API em `http://localhost:8081` e o Swagger em `http://localhost:8081/swagger-ui/index.html`. O PostgreSQL fica disponÃ­vel na porta `5432`. O Compose cria o schema pelas migraÃ§Ãµes Flyway e carrega dados demonstrativos idempotentes. O primeiro build pode demorar por baixar imagens e dependÃªncias.

Para encerrar mantendo os dados do banco, use `docker compose down`. Para apagar tambÃ©m o volume e recriar o banco do zero, use `docker compose down -v`.

## ExecuÃ§Ã£o local sem Docker

- API: entre em `api/scm`, configure PostgreSQL e as variÃ¡veis documentadas em [api/scm/README.md](api/scm/README.md), entÃ£o execute `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).
- Front: entre em `front/scm`, use Node.js 24, execute `npm ci` e `npm start`. O proxy de desenvolvimento encaminha chamadas para `localhost:8081`.

## DocumentaÃ§Ã£o por componente

- [API: arquitetura, regras, endpoints e configuraÃ§Ã£o](api/scm/README.md)
- [Front: telas, organizaÃ§Ã£o, integraÃ§Ã£o e execuÃ§Ã£o](front/scm/README.md)
- [Plano de importaÃ§Ã£o de NFS-e XML](api/scm/PLANO_IMPORTACAO_NFSE_XML.txt)

## ObservaÃ§Ãµes

Os dados do seed sÃ£o fictÃ­cios e servem para desenvolvimento/demonstraÃ§Ã£o. O Compose usa credenciais e segredo JWT de desenvolvimento; substitua-os antes de qualquer implantaÃ§Ã£o compartilhada ou produÃ§Ã£o. A recuperaÃ§Ã£o de senha requer configuraÃ§Ã£o de um servidor SMTP para envio real de e-mail.
