# Desafio: Implementação de Estrutura com Docker Compose
# PUC Minas - 2026
# Disciplina: CONTEINERIZAÇÃO E ORQUESTRAÇÃO COM KUBERNETES
# Aluna: Adriana Maria Santos Viana - código de aluno: 1513674

# Guess Game com Docker Compose

## Enunciado

**Desafio:** implementar, com Docker Compose, a estrutura do jogo demo disponível em <https://github.com/fams/guess_game>, com os seguintes serviços:

- Um container para o backend em Python (Flask).
- Um container para o banco de dados Postgres.
- Um container NGINX atuando como proxy reverso e servindo as páginas do frontend React.

**Requisitos:**

| Requisito | Descrição |
|---|---|
| Backend | O container Python executa a aplicação Flask do jogo de adivinhação. |
| Proxy reverso e frontend | O NGINX serve o frontend React e balanceia a carga entre as instâncias do backend. |
| Banco de dados | O Postgres armazena os dados do jogo em um volume separado, para garantir a persistência. |
| Reinício automático | Se algum container falhar, ele deve ser reiniciado. |
| Balanceamento de carga | O NGINX distribui as requisições entre múltiplos containers do backend. |
| Facilidade de atualização | Qualquer componente (backend, frontend, banco) pode ser atualizado trocando a versão do container correspondente. |

**Restrições:** o código das aplicações não deve ser alterado. O sistema foi desenvolvido com Node 18 e Python 3.12.

## O que o sistema executa

O Guess Game é um jogo de adivinhação de senha em duas etapas:

1. **Criador (Maker):** o jogador informa uma senha e recebe um `game_id`.
2. **Adivinhador (Breaker):** outro jogador informa o `game_id` e tenta adivinhar a senha. A cada palpite, o jogo informa quantas letras estão na posição correta e quantas estão em posição errada. Se o palpite estiver certo, responde `Correct`.

Rotas do backend:

| Rota | Método | Função |
|---|---|---|
| `/create` | POST | Cria um jogo com a senha enviada (armazenada em base64) e retorna o `game_id`. |
| `/guess/<game_id>` | POST | Compara o palpite com a senha do jogo. |
| `/health` | GET | Retorna `{"status": "ok"}`. |

## Acesso

Depois do `docker compose up`, acesse:

**http://localhost:8080**

## Arquitetura

```
                    porta 8080
Navegador ───────────────┐
                         ▼
              ┌─────────────────────┐
              │  frontend (NGINX)   │  serve o React em /
              │                     │  encaminha /api/* ao backend
              └─────────┬───────────┘
                        │ rede "back"
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
     backend-1     backend-2     backend-3     (Flask, porta 5000)
          └─────────────┼─────────────┘
                        ▼
              ┌─────────────────────┐
              │  postgres           │──── volume postgres_data
              └─────────────────────┘
```

| Serviço | Imagem | Função |
|---|---|---|
| `frontend` | build de `frontend/Dockerfile` (Node para compilar, NGINX para servir) | Serve o React, atua como proxy reverso e balanceia a carga. Única porta exposta ao host: `8080`. |
| `backend` | build de `Dockerfile-backend` (Python 3.12) | Aplicação Flask, executada em 3 réplicas. |
| `postgres` | `postgres:${POSTGRES_VERSION}` | Banco de dados, com os dados em um volume nomeado. |

## Estrutura dos arquivos

```
.
├── docker-compose.yaml      # orquestra os serviços
├── .env                     # versões das imagens e credenciais do banco
├── Dockerfile-backend       # imagem do backend Flask
├── .dockerignore
├── evidencias/
│   └── testes.md            # saídas reais dos testes executados
└── frontend/
    ├── Dockerfile           # build do React + imagem NGINX
    ├── nginx.conf           # proxy reverso e balanceamento
    └── .dockerignore
```

## Decisões de design

**Serviços.** Cada componente tem seu container. O Postgres usa a imagem oficial, sem Dockerfile próprio. O backend e o frontend têm Dockerfile, porque o código precisa ser instalado e compilado.

**Build do frontend em dois estágios.** O estágio `node` compila o React (`npm run build`) e o estágio final copia só os arquivos estáticos para uma imagem NGINX. A imagem final não contém Node nem dependências de build.

**URL relativa para o backend (`/api`).** O React lê `REACT_APP_BACKEND_URL` em tempo de build, e não de execução. Definimos esse valor como `/api`. O navegador chama a mesma origem do frontend, o NGINX encaminha `/api/*` ao backend e remove o prefixo (`/api/create` vira `/create`). Isso evita CORS e evita expor a porta do backend.

**Redes.** Há duas redes: `front` e `back`. O Postgres fica somente na rede `back`, junto com o backend e o NGINX. O banco e o backend não publicam portas no host.

**Volume do banco.** O volume nomeado `postgres_data` guarda `/var/lib/postgresql/data`. Os dados sobrevivem à recriação dos containers (`docker compose down` e `up`).

**Ordem de inicialização.** O Postgres tem um healthcheck (`pg_isready`) e o backend usa `depends_on` com `condition: service_healthy`. O backend abre a conexão com o banco ao iniciar e falha se ele ainda não estiver pronto.

**Reinício automático.** Todos os serviços usam `restart: unless-stopped`.

**Balanceamento de carga.** O backend roda em 3 réplicas (`deploy.replicas: 3`). Para evitar `container_name` e `ports` fixos no backend, o Docker cria `backend-1`, `backend-2` e `backend-3`. No NGINX, o endereço `backend` é resolvido pelo DNS interno do Docker (`resolver 127.0.0.11 valid=5s`), que retorna o IP de cada réplica. Como o nome fica em uma variável, o NGINX refaz a consulta a cada 5 segundos. O resultado é um round-robin entre as réplicas que inclui containers recriados após uma falha, sem precisar reiniciar o NGINX. Se uma réplica não responde, `proxy_next_upstream` tenta outra.

**Versões parametrizadas.** As versões das imagens e as credenciais do banco ficam no `.env` e chegam ao compose e aos Dockerfiles por `ARG`. Nenhum arquivo precisa ser editado para uma atualização.

## Pré-requisitos

- Docker com o plugin Docker Compose v2 (`docker compose`)

## Como executar

```bash
git clone <URL-DO-REPOSITORIO>
cd guess_game
docker compose up --build -d
```

Aguarde o Postgres ficar `healthy` e acesse **http://localhost:8080**.

Comandos úteis:

```bash
docker compose ps                  # estado dos serviços
docker compose logs -f             # logs de todos os serviços
docker compose logs backend        # logs do backend (todas as réplicas)
docker compose logs frontend       # logs do NGINX
docker compose down                # para e remove os containers (mantém os dados)
docker compose down -v             # também apaga o volume do banco (apaga os dados)
```

`docker compose logs` recebe o **nome do serviço** (`frontend`, `backend`, `postgres`). Para usar o nome do container, utilize `docker logs <container>`.

## Como jogar

1. Acesse http://localhost:8080 e clique em **Create a Game**.
2. Digite a senha e clique em **Create Game**. Anote o **Game ID** exibido.
3. Volte à página inicial e clique em **Join a Game**.
4. Informe o Game ID e tente adivinhar a senha.

Pelo terminal:

```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{"password":"segredo"}' http://localhost:8080/api/create

curl -X POST -H 'Content-Type: application/json' \
  -d '{"guess":"segredo"}' http://localhost:8080/api/guess/<GAME_ID>
```

## Como atualizar os componentes

As versões ficam no arquivo `.env`:

```env
PYTHON_VERSION=3.12
NODE_VERSION=18
NGINX_VERSION=stable-alpine
POSTGRES_VERSION=16
```

| Componente | Variável | Como atualizar |
|---|---|---|
| Backend (Python) | `PYTHON_VERSION` | Altere o valor e rode `docker compose up -d --build backend` |
| Frontend (build Node) | `NODE_VERSION` | Altere o valor e rode `docker compose up -d --build frontend` |
| Frontend (NGINX) | `NGINX_VERSION` | Altere o valor e rode `docker compose up -d --build frontend` |
| Banco (Postgres) | `POSTGRES_VERSION` | Altere o valor e rode `docker compose pull postgres && docker compose up -d postgres` |

O Compose recria apenas os serviços cujo valor mudou. Os demais continuam rodando.

Para mudar o número de réplicas do backend sem editar o arquivo:

```bash
docker compose up -d --scale backend=5
```

**Atenção ao atualizar o Postgres.** Mudanças de versão **menor** (por exemplo, `16.1` para `16.4`) funcionam direto, com o mesmo volume. Mudanças de versão **maior** (por exemplo, `16` para `17`) não leem o volume criado pela versão anterior. Nesse caso é preciso exportar os dados com `pg_dump` e importá-los na nova versão.

## Como validar

**1. Funcionamento.** Acesse http://localhost:8080, crie um jogo e adivinhe a senha. Também é possível verificar o proxy:

```bash
curl http://localhost:8080/api/health        # {"status":"ok"}
```

**2. Balanceamento.** Envie algumas requisições e veja que as três réplicas responderam:

```bash
for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8080/api/health; done
for n in 1 2 3; do echo "backend-$n: $(docker logs guess_game-backend-$n 2>&1 | grep -c 'GET /health')"; done

adrianaviana@Adrianas-MacBook-Pro guess_game % for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8080/api/health; done
adrianaviana@Adrianas-MacBook-Pro guess_game % for n in 1 2 3; do echo "backend-$n: $(docker logs guess_game-backend-$n 2>&1 | grep -c 'GET /health')"; done
backend-1: 6
backend-2: 9
backend-3: 15
```

evidencias/testes.md contem mais testes e resultados.

**3. Reinício automático.** Encerre o processo do Flask dentro de uma réplica e verifique que o container volta:

```bash
docker exec guess_game-backend-2 python -c "import os,signal; os.kill(1, signal.SIGINT)"

sleep 8

docker compose ps
NAME                    IMAGE                 COMMAND                  SERVICE    CREATED         STATUS                   PORTS
guess_game-backend-1    guess_game-backend    "flask run --host=0.…"   backend    2 minutes ago   Up 2 minutes             5000/tcp
guess_game-backend-2    guess_game-backend    "flask run --host=0.…"   backend    2 minutes ago   Up 20 seconds            5000/tcp
guess_game-backend-3    guess_game-backend    "flask run --host=0.…"   backend    2 minutes ago   Up 2 minutes             5000/tcp
guess_game-frontend-1   guess_game-frontend   "/docker-entrypoint.…"   frontend   2 minutes ago   Up 2 minutes             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
guess_game-postgres-1   postgres:16           "docker-entrypoint.s…"   postgres   2 minutes ago   Up 2 minutes (healthy)   5432/tcp

docker inspect guess_game-backend-2 --format 'restarts={{.RestartCount}}'
restarts=1
```

Durante a queda de uma réplica, as requisições continuam sendo atendidas pelas outras.

**4. Persistência.** Crie um jogo, anote o `game_id`, recrie os containers e use o mesmo `game_id`:

```bash

password: sabedoria
Game ID: vNqbw9tf

docker compose down
docker compose up -d
curl -X POST -H 'Content-Type: application/json' \
  -d '{"guess":"sabedoria"}' http://localhost:8080/api/guess/vNqbw9tf

adrianaviana@Adrianas-MacBook-Pro guess_game % curl -X POST -H 'Content-Type: application/json' \
  -d '{"guess":"sabedoria"}' http://localhost:8080/api/guess/vNqbw9tf
{"result":"Correct"}
```

## Evidências dos testes

Os testes acima foram executados e as saídas reais dos comandos estão em [`evidencias/testes.md`](evidencias/testes.md). Resumo:

| Teste | Resultado |
|---|---|
| Funcionamento | Frontend responde `200`, `/api/health` retorna `{"status":"ok"}`, e o jogo cria uma partida e responde a palpites incorreto e `Correct`. |
| Balanceamento | Em 30 requisições, as 3 réplicas do backend atenderam (7, 14 e 11 requisições nos logs). |
| Reinício automático | Ao encerrar o Flask de uma réplica, o Docker a reiniciou (`restarts=1`). As 10 requisições feitas durante a queda retornaram `200`. |
| Persistência | Depois de `docker compose down` e `up -d`, o jogo criado antes continuou respondendo `Correct`. |

## Observações

- **`docker kill` não reinicia o container.** O Docker trata esse comando como parada manual, e a política `unless-stopped` respeita isso. O reinício automático vale para falhas do processo ou do container, como no teste acima. Um container parado com `docker kill` ou `docker stop` volta com `docker start` ou `docker compose up -d`.
- **Jogo inexistente retorna HTTP 500.** Esse comportamento é do código original do backend (`retrieve` devolve `None` e a rota não trata o caso). Por determinação do enunciado, o código da aplicação não foi alterado.
- **Servidor de desenvolvimento do Flask.** O backend usa `flask run`, como no projeto original. Em produção seria recomendável um servidor WSGI como o gunicorn.
- **Credenciais.** O `.env` contém credenciais de demonstração do banco e está versionado para facilitar a execução. Em um ambiente real, mantenha as credenciais fora do repositório.
- **Mudança da URL do backend.** Como `REACT_APP_BACKEND_URL` é fixada no build, alterá-la exige reconstruir o frontend (`docker compose up -d --build frontend`).
