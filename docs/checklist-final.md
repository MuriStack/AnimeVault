# Checklist final de entrega — AnimeList

## Requisitos técnicos

- [x] R1 — Containers web e db em execução; banco saudável.
- [x] R2 — Rede Docker própria animelist-net.
- [x] R3 — Banco sem porta publicada no host.
- [x] R4 — Volumes nomeados para banco e mídia.
- [x] R5 — .env fora do Git e do contexto de build.
- [x] R6 — restart: unless-stopped nos serviços.
- [x] R7 — Backup completo com banco, mídia e projeto.
- [x] R8 — Cron diário às 02:00 e teste automatizado registrado.
- [x] R9 — Envio real ao Google Drive confirmado pelo rclone.
- [x] R10 — Cenário B documentado com dados e imagens antes/depois.

## Documentação e evidências

- [x] Equipe e matrículas registradas em docs/modelo-entrega.md.
- [x] Saídas dos terminais transcritas no modelo de entrega.
- [x] Ambiente: evidencias/ambiente/prints/
- [x] Backup: evidencias/backup/prints/
- [x] Cron: evidencias/cron/
- [x] Google Drive: evidencias/google-drive/R9-1-backup-no-google-drive.png
- [x] Restore: evidencias/restore/

## Pendências administrativas

- [ ] Compartilhar a pasta backups-animelist com o professor como leitor.
- [ ] Inserir o link de compartilhamento no modelo de entrega.
- [ ] Revisar o documento final e enviar por e-mail ao professor.

## Observações importantes

- O cron só executa se o computador estiver ligado e sem suspensão.
- O teste a cada dois minutos foi temporário; a crontab definitiva está em 02:00.
- O cenário B foi restaurado com o backup local criado às 18:11. O upload ao Drive foi testado separadamente às 19:09.
- O cenário C (restauração em computador novo usando somente o Drive) não foi executado e não deve ser apresentado como concluído.
- Nunca versionar .env, backups, tokens OAuth ou rclone.conf.
