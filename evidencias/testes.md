# Evidências dos testes

## 0. Estado inicial dos serviços

```
$ docker compose ps
NAME                    IMAGE                 COMMAND                  SERVICE    CREATED          STATUS                    PORTS
guess_game-backend-1    guess_game-backend    "flask run --host=0.…"   backend    30 minutes ago   Up 29 minutes             5000/tcp
guess_game-backend-2    guess_game-backend    "flask run --host=0.…"   backend    30 minutes ago   Up 29 minutes             5000/tcp
guess_game-backend-3    guess_game-backend    "flask run --host=0.…"   backend    30 minutes ago   Up 29 minutes             5000/tcp
guess_game-frontend-1   guess_game-frontend   "/docker-entrypoint.…"   frontend   30 minutes ago   Up 29 minutes             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
guess_game-postgres-1   postgres:16           "docker-entrypoint.s…"   postgres   30 minutes ago   Up 30 minutes (healthy)   5432/tcp
```

Resultado: três réplicas do backend, o frontend (NGINX) com a porta 8080 publicada e o Postgres saudável. Só o frontend expõe porta ao host.

## 1. Funcionamento

```
$ curl -s -o /dev/null -w "frontend: %{http_code}\n" http://localhost:8080/
frontend: 200

$ curl -s http://localhost:8080/api/health
{"status":"ok"}

$ curl -s -X POST -H 'Content-Type: application/json' \
    -d '{"password":"segredo"}' http://localhost:8080/api/create
{"game_id":"IK1T4nID"}

$ curl -s -X POST -H 'Content-Type: application/json' \
    -d '{"guess":"segreto"}' http://localhost:8080/api/guess/IK1T4nID
{"result":"Incorrect, but you gessed 6 letters in correct positions, 0 in wrong positions, of 7 letters"}

$ curl -s -X POST -H 'Content-Type: application/json' \
    -d '{"guess":"segredo"}' http://localhost:8080/api/guess/IK1T4nID
{"result":"Correct"}
```

Resultado: o NGINX serve o frontend, encaminha `/api/*` ao backend, e o backend grava e lê o jogo no Postgres.

## 2. Balanceamento de carga

Foram enviadas 30 requisições a `/api/health` pelo NGINX. Em seguida, contou-se nos logs do backend quantas requisições cada réplica atendeu (a contagem inclui também o `/api/health` do teste 1, por isso a soma passa de 30).

```
$ for i in $(seq 1 30); do curl -s -o /dev/null http://localhost:8080/api/health; done
$ docker compose logs backend | grep "GET /health" | cut -d'|' -f1 | sort | uniq -c
   7 backend-1
  14 backend-2
  11 backend-3
```

Resultado: as três réplicas receberam requisições. A divisão não é exatamente igual, porque o NGINX consulta o DNS do Docker a cada 5 segundos (`resolver 127.0.0.11 valid=5s`) e escolhe entre os IPs devolvidos.

## 3. Reinício automático

O processo principal (PID 1, o Flask) da réplica `backend-2` foi encerrado por dentro do container, simulando uma falha. Durante a queda, 10 requisições foram enviadas ao NGINX.

```
$ docker compose exec --index 2 backend python -c "import os,signal; os.kill(1, signal.SIGINT)"

$ for i in $(seq 1 10); do curl -s -o /dev/null -w "%{http_code} " http://localhost:8080/api/health; done; echo
200 200 200 200 200 200 200 200 200 200

$ sleep 8
$ docker ps
CONTAINER ID   IMAGE                 COMMAND                  CREATED          STATUS                    PORTS                                     NAMES
73c77f21c3bd   guess_game-frontend   "/docker-entrypoint.…"   37 minutes ago   Up 37 minutes             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   guess_game-frontend-1
0ee42037aa4f   guess_game-backend    "flask run --host=0.…"   37 minutes ago   Up 54 seconds             5000/tcp                                  guess_game-backend-2
bbfbee76e87d   guess_game-backend    "flask run --host=0.…"   37 minutes ago   Up 37 minutes             5000/tcp                                  guess_game-backend-1
dc53a1f31c98   guess_game-backend    "flask run --host=0.…"   37 minutes ago   Up 37 minutes             5000/tcp                                  guess_game-backend-3
1ef011c26439   postgres:16           "docker-entrypoint.s…"   37 minutes ago   Up 37 minutes (healthy)   5432/tcp                                  guess_game-postgres-1

$ docker inspect guess_game-backend-2 --format 'restarts={{.RestartCount}}'
restarts=1
```

Resultado: o Docker reiniciou o `backend-2` automaticamente (`restarts=1`, política `unless-stopped`) e as demais réplicas continuaram atendendo, sem nenhuma resposta de erro.

Observação: o comando `docker kill` não aciona o reinício, porque o Docker o trata como parada manual. A política vale para falhas do processo, como a simulada acima.

## 4. Persistência dos dados

Os containers foram removidos com `docker compose down` (sem `-v`, que apagaria o volume) e recriados com `docker compose up -d`. Depois, o jogo `IK1T4nID`, criado no teste 1, foi consultado de novo.

```
$ docker compose down
[+] down 7/7
 ✔ Container guess_game-frontend-1 Removed
 ✔ Container guess_game-backend-3  Removed
 ✔ Container guess_game-backend-2  Removed
 ✔ Container guess_game-backend-1  Removed
 ✔ Container guess_game-postgres-1 Removed
 ✔ Network guess_game_back         Removed
 ✔ Network guess_game_front        Removed

$ docker volume ls | grep postgres_data
local     guess_game_postgres_data

$ docker compose up -d
[+] up 7/7
 ✔ Network guess_game_back         Created
 ✔ Network guess_game_front        Created
 ✔ Container guess_game-postgres-1 Healthy
 ✔ Container guess_game-backend-2  Started
 ✔ Container guess_game-backend-3  Started
 ✔ Container guess_game-backend-1  Started
 ✔ Container guess_game-frontend-1 Started

$ docker ps
CONTAINER ID   IMAGE                 COMMAND                  CREATED          STATUS                    PORTS                                     NAMES
96133c1381c5   guess_game-frontend   "/docker-entrypoint.…"   16 seconds ago   Up 10 seconds             0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   guess_game-frontend-1
744273cf83c3   guess_game-backend    "flask run --host=0.…"   16 seconds ago   Up 10 seconds             5000/tcp                                  guess_game-backend-1
530aa0093a0d   guess_game-backend    "flask run --host=0.…"   16 seconds ago   Up 10 seconds             5000/tcp                                  guess_game-backend-2
0fa23ee192d5   guess_game-backend    "flask run --host=0.…"   16 seconds ago   Up 10 seconds             5000/tcp                                  guess_game-backend-3
6d4cfe04f454   postgres:16           "docker-entrypoint.s…"   16 seconds ago   Up 15 seconds (healthy)   5432/tcp                                  guess_game-postgres-1

$ curl -s -X POST -H 'Content-Type: application/json' -d '{"guess":"segredo"}' http://localhost:8080/api/guess/IK1T4nID
{"result":"Correct"}
```

Resultado: os containers receberam novos IDs, mas o volume `guess_game_postgres_data` foi mantido e o jogo criado antes continuou disponível.

## Resumo

| Teste | Resultado |
|---|---|
| 0. Estado inicial | 3 réplicas do backend, frontend na porta 8080 e Postgres `healthy` |
| 1. Funcionamento | Frontend `200`, `/api/health` ok, criação de jogo e palpites (incorreto e `Correct`) |
| 2. Balanceamento | As 3 réplicas atenderam requisições (7, 14 e 11) |
| 3. Reinício automático | `backend-2` reiniciou (`restarts=1`), com 10 requisições `200` durante a queda |
| 4. Persistência | Jogo criado antes do `down`/`up` continuou respondendo `Correct` |
