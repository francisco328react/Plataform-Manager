# Plataform Manager

Plataforma de gerenciamento com camada **BFF** (Backend for Frontend) e banco de dados **PostgreSQL** executado via Docker.

<!-- TODO: descreva em 1 ou 2 frases o que a plataforma gerencia e para quem ela é voltada. -->

## Sumário

- [Visão geral](#visão-geral)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Configuração](#configuração)
- [Executando o projeto](#executando-o-projeto)
- [Banco de dados](#banco-de-dados)
- [Roadmap](#roadmap)
- [Contribuindo](#contribuindo)
- [Licença](#licença)
- [Autor](#autor)

## Visão geral

O Plataform Manager está em fase inicial de desenvolvimento. A base atual do projeto é composta por:

- um serviço **BFF**, que centraliza a comunicação entre a interface e os demais serviços;
- um banco **PostgreSQL 17** provisionado com Docker Compose, com dados persistidos em volume.

<!-- TODO: liste as funcionalidades planejadas ou já implementadas. Exemplos:
- Autenticação e controle de acesso
- Cadastro e gerenciamento de recursos
- Painel administrativo -->

## Estrutura do projeto

```
Plataform-Manager/
├── .vscode/                # Configurações do editor
├── bff/                    # Backend for Frontend
├── docker/
│   └── postgres/
│       └── .env            # Variáveis do PostgreSQL (não versionado)
├── docker-compose.yml      # Serviço do banco de dados
└── .gitignore
```

## Tecnologias

- [PostgreSQL 17](https://www.postgresql.org/)
- [Docker](https://www.docker.com/) e Docker Compose

<!-- TODO: informe a linguagem e o framework do BFF (ex.: Node.js + NestJS, Express, Fastify...) e o ORM, se houver (Prisma, TypeORM...). -->

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) com Docker Compose

<!-- TODO: adicione os pré-requisitos do BFF (ex.: Node.js 20+, pnpm/npm). -->

## Configuração

O banco de dados lê suas variáveis de ambiente do arquivo `docker/postgres/.env`, que não é versionado. Crie-o antes de subir os containers, com as variáveis usadas pela imagem oficial do PostgreSQL:

```env
POSTGRES_USER=seu_usuario
POSTGRES_PASSWORD=sua_senha
POSTGRES_DB=nome_do_banco
```

> Use credenciais próprias e nunca faça commit do arquivo `.env`.

<!-- TODO: documente as variáveis de ambiente do BFF (ex.: DATABASE_URL, PORT, JWT_SECRET). -->

## Executando o projeto

1. Clone o repositório:

```bash
git clone https://github.com/francisco328react/Plataform-Manager.git
cd Plataform-Manager
```

2. Suba o banco de dados:

```bash
docker compose up -d
```

3. Inicie o BFF:

```bash
cd bff
# TODO: comandos de instalação e execução (ex.: pnpm install && pnpm dev)
```

Para parar os containers:

```bash
docker compose down
```

## Banco de dados

| Item      | Valor                              |
| --------- | ---------------------------------- |
| Imagem    | `postgres:17`                      |
| Container | `platform_postgres`                |
| Porta     | `5432` (host) → `5432` (container) |
| Volume    | `postgres_data`                    |
| Reinício  | `always`                           |

Os dados ficam no volume `postgres_data` e permanecem entre reinicializações do container. Para apagar os dados e recomeçar do zero:

```bash
docker compose down -v
```

String de conexão de exemplo:

```
postgresql://USUARIO:SENHA@localhost:5432/NOME_DO_BANCO
```

## Roadmap

- [x] Banco PostgreSQL com Docker Compose
- [x] Estrutura inicial do BFF
- [ ] <!-- TODO: autenticação -->
- [ ] <!-- TODO: migrações e modelagem do banco -->
- [ ] <!-- TODO: interface web -->
- [ ] <!-- TODO: testes automatizados -->

## Contribuindo

Contribuições são bem-vindas.

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/minha-feature`)
3. Faça commit das alterações (`git commit -m "feat: minha feature"`)
4. Envie para o seu fork (`git push origin feature/minha-feature`)
5. Abra um Pull Request

## Licença

<!-- TODO: defina a licença (ex.: MIT) e adicione um arquivo LICENSE. -->

## Autor

**Francisco**, [@francisco328react](https://github.com/francisco328react)
