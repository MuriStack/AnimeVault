# Roteiro de apresentação — AnimeList

**Duração-alvo:** 8 a 10 minutos. Não executar configurações nem etapas destrutivas ao vivo; apresentar as evidências registradas. Todos os integrantes devem falar.

## Distribuição sugerida

| Integrante | Parte | Tempo |
|---|---|---:|
| Murilo | Projeto, arquitetura, Docker e requisitos R1–R6 | 2 min |
| Miguel | Backup completo R7 e conteúdo do pacote | 1 min 30 s |
| Caio | Cron R8 e Google Drive R9 | 2 min |
| Wilson | Restore R10, comparação antes/depois e conclusão | 2 min 30 s |
| Todos | Perguntas | 1–2 min |

## Sequência

### 1. Projeto e arquitetura — Murilo

Apresentar o AnimeList e os componentes: web (Django + Gunicorn, porta interna 8000 e host 8001), db (PostgreSQL 16, porta 5432 sem publicação no host), rede bridge animelist-net e volumes animelist_pgdata e animelist_media. Mostrar docs/arquitetura.md e as evidências R1/R2.

### 2. Ambiente e isolamento — Murilo

Mostrar docker compose ps, docker network inspect, volumes, banco sem porta publicada, proteção do .env e restart unless-stopped. Explicar que web encontra o banco pelo nome DNS db dentro da rede Docker.

### 3. Backup completo — Miguel

Mostrar evidencias/backup/prints/. Explicar banco.sql (pg_dump), media.tar.gz (imagens), projeto.tar.gz (código e configuração) e LEIAME.txt. Explicar a retenção local padrão de sete arquivos.

### 4. Cron e Drive — Caio

Mostrar a crontab diária às 02:00 e a captura do log do teste temporário. Explicar caminho absoluto, redirecionamento >> e 2>&1. Depois mostrar a execução de envio e a pasta do Drive. O teste de 09/12/2026 às 19:09 enviou backup_animelist_2026-12-09_1909.tar.gz; rclone ls confirmou 9.615.233 bytes no destino.

Avisar que o cron depende de o computador permanecer ligado e sem suspensão.

### 5. Restore — Wilson

Apresentar o cenário B de 09/12/2026: estado inicial, backup, docker compose down -v, restore.sh e conferência final. Comparar as capturas antes/depois. As contagens foram mantidas: 6 usuários, 24 animes, 42 itens de lista, 4 resenhas e 4 imagens.

**Precisão importante:** o cenário B foi restaurado com o backup local de 18:11. O upload ao Drive foi validado separadamente às 19:09. Não afirmar que o cenário B foi restaurado do Drive.

### 6. Conclusão — todos

Concluir que a solução reúne isolamento, persistência, backup completo, agendamento, cópia externa e restauração testada.

## Perguntas para revisar

1. Por que o banco não publica a porta 5432 no host?
2. O que o -T faz em docker compose exec -T?
3. Por que o backup precisa incluir as imagens?
4. O que significam >> e 2>&1 no cron?
5. O que acontece se o computador estiver desligado às 02:00?
6. Qual a diferença entre docker compose down e docker compose down -v?
7. O que recomenda a regra 3-2-1?
8. Por que .env, token OAuth e rclone.conf não podem ser publicados?

## Checklist de apresentação

- [ ] Deixar os prints R1–R10 organizados e legíveis.
- [ ] Abrir o Google Drive na pasta backups-animelist.
- [ ] Confirmar que a pasta foi compartilhada com o professor como leitor.
- [ ] Conferir docs/modelo-entrega.md.
- [ ] Todos os integrantes devem saber explicar o fluxo completo.
