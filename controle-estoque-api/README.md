# Trabalho 2: Aplicação conteinerizada (Controle de Estoque)

Disciplina: Virtualização, Containers e Versionamento de Código (TADS 5)
Integrantes: Fernando Gomes dos Santos, Pedro Henrique Amorim Borges

## Descrição da aplicação

Sistema de controle de estoque com cadastro, listagem, atualização e remoção
de produtos (nome, quantidade e preço). A aplicação começou como uma API em
FastAPI que guardava os produtos em uma lista na memória (os dados se perdiam
ao reiniciar). Nesta versão ela foi dividida em três containers e passou a
gravar os dados em um banco PostgreSQL, com persistência por volume.

## Arquitetura

```
                  rede_frontend                    rede_backend
 Navegador ──► [ frontend (Nginx) ] ──► [ backend (FastAPI) ] ──► [ db (PostgreSQL) ]
   :8080          porta 80 interna        porta 8000 interna       porta 5432 interna
                  (única porta                                          │
                   publicada)                                     volume pgdata
```

| Serviço | Container | Responsabilidade | Redes |
|---|---|---|---|
| frontend | estoque_frontend | Serve a página HTML e encaminha `/api/` para o backend (proxy reverso) | rede_frontend |
| backend | estoque_backend | API REST (regras e acesso ao banco) | rede_frontend e rede_backend |
| db | estoque_db | Armazena os produtos | rede_backend |

- Apenas o frontend publica porta para o computador (`8080`).
- O backend e o banco não têm porta publicada.
- O frontend não consegue acessar o banco: eles não compartilham rede. O backend é a única ponte entre as duas redes.

## Imagens-base

| Serviço | Imagem | Por que foi escolhida |
|---|---|---|
| backend | `python:3.11-slim` (Dockerfile próprio) | Imagem oficial do Python, na versão enxuta, suficiente para rodar FastAPI e SQLAlchemy |
| frontend | `nginx:alpine` (Dockerfile próprio) | Imagem oficial, muito pequena, serve arquivos estáticos e faz proxy reverso |
| db | `postgres:16-alpine` (imagem pronta) | Imagem oficial do PostgreSQL; não precisou de Dockerfile próprio |

## Estrutura do projeto

```
controle-estoque-api/
├── backend/
│   ├── Dockerfile
│   ├── main.py
│   └── requirements.txt
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
├── docker-compose.yml
└── README.md
```

## Como iniciar

Dentro da pasta `controle-estoque-api`:

```bash
docker compose up -d --build
docker compose ps
```

O banco deve aparecer como `healthy` e os três containers como `Up`.

## Como testar

1. **Interface:** abra http://localhost:8080, cadastre um produto e exclua outro.
2. **Documentação da API (Swagger):** abra http://localhost:8080/api/docs e teste os endpoints.
3. **API pelo terminal:**
   ```bash
   curl -X POST http://localhost:8080/api/produtos/ \
     -H "Content-Type: application/json" \
     -d '{"nome":"Teclado","quantidade":5,"preco":89.90}'

   curl http://localhost:8080/api/produtos/
   ```
4. **Isolamento:**
   - http://localhost:8000 não responde (o backend não publica porta).
   - `docker exec estoque_frontend ping -c 2 estoque_db` falha com `bad address`
     (frontend e banco estão em redes diferentes).
   - `docker network inspect controle-estoque-api_rede_backend` mostra db e backend.
   - `docker network inspect controle-estoque-api_rede_frontend` mostra backend e frontend.
5. **Persistência dos dados (volume):**
   1. Cadastre um produto.
   2. Rode `docker compose down` (sem `-v`) e depois `docker compose up -d`.
   3. Recarregue a página: o produto continua lá.
   4. `docker volume ls` mostra o volume `controle-estoque-api_pgdata`.

Para apagar também os dados do banco: `docker compose down -v`.

## Endpoints da API

| Método | Rota | Função |
|---|---|---|
| POST | `/api/produtos/` | Cria um produto |
| GET | `/api/produtos/` | Lista produtos (padrão: 10; parâmetro `limite`) |
| GET | `/api/produtos/{id}` | Busca um produto |
| PUT | `/api/produtos/{id}` | Atualiza um produto |
| DELETE | `/api/produtos/{id}` | Remove um produto |

## Como o Docker Compose organiza os serviços

- `build` nos serviços backend e frontend: as imagens são construídas pelos Dockerfiles do grupo.
- `image` no db: usa a imagem oficial pronta.
- `networks`: cria `rede_frontend` e `rede_backend` (bridge), e define quem participa de cada uma.
- `volumes`: o volume `pgdata` guarda os dados do banco em `/var/lib/postgresql/data`.
- `healthcheck` no db + `depends_on` com `condition: service_healthy` no backend: o backend só inicia depois que o banco aceita conexões.
- `restart: on-failure` no backend: reinicia automaticamente se falhar.
- `environment`: usuário, senha e nome do banco (db) e a `DATABASE_URL` (backend).

## Dificuldades, adaptações e limitações

- **Driver do PostgreSQL:** o backend falhava ao iniciar com `No module named 'psycopg'`,
  porque o SQLAlchemy usava o driver `psycopg` (v3) por padrão. Foi resolvido
  indicando o driver instalado na URL: `postgresql+psycopg2://...`.
- **Swagger atrás do proxy:** a documentação não carregava em `/api/docs`.
  Foi resolvido com `root_path="/api"` no FastAPI.
- **Healthcheck do banco:** usamos `pg_isready -h localhost` para evitar que o
  banco apareça como saudável durante a inicialização temporária.
- **Credenciais no compose:** usuário e senha estão no arquivo apenas por ser
  um trabalho acadêmico. Em produção seriam usados um arquivo `.env` ou secrets.
- **Listagem limitada:** a API devolve 10 produtos por padrão (parâmetro `limite`),
  então a tela mostra no máximo 10.
- **Sem validação de valores negativos** em quantidade e preço.
