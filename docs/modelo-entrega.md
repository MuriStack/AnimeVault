
# Entrega do Trabalho Final

## Equipe

| Nome | Matrícula |
|---|---|
| Murilo | |
| Miguel | |
| Caio | |
| Wilson | |

**Projeto escolhido:** AnimeList

## 1. Ambiente

Saída de `docker compose ps`:

```text
NAME              IMAGE                COMMAND                  SERVICE   CREATED          STATUS                    PORTS
animelist-db-1    postgres:16-alpine   "docker-entrypoint.s…"   db        39 minutes ago   Up 39 minutes (healthy)   5432/tcp
animelist-web-1   animelist-web:1.0    "sh /app/entrypoint.…"   web       39 minutes ago   Up 39 minutes             0.0.0.0:8001->8000/tcp, [::]:8001->8000/tcp
```

Aplicação acessível em `http://localhost:8001`.

## 2. Agendamento

Saída de `crontab -l`:

_Pendente._

Últimas linhas de `logs/backup.log`:

_Pendente._

## 3. Google Drive

Link da pasta compartilhada com o professor:

_Pendente._

Saída de `rclone ls gdrive:backups-animelist`:

_Pendente._

## 4. Restore

Data do teste: ____/____/2026

Cenário realizado: A/B/C

Evidências:

_Pendente._

## 5. Em poucas linhas

**O que a equipe completou nos TODO e por quê?**

_Pendente._

**Qual foi o maior problema e como resolveram?**

_Pendente._

**O que aconteceria se o backup guardasse só o banco?**

_Pendente._