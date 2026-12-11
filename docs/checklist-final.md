# Checklist final de entrega — AnimeList

## Requisitos técnicos

- [x] R1 — Containers web e db em execução; banco saudável.
- [x] R2 — Rede Docker própria animelist-net.
- [x] R3 — Banco sem porta publicada no host.
- [x] R4 — Volumes nomeados para banco e mídia.
- [x] R5 — .env fora do Git e do contexto de build.
- [x] R6 — restart: unless-stopped nos serviços.
- [x] R7 — Backup completo com banco, mídia e projeto; retenção local de sete arquivos.
- [x] R8 — Cron diário às 02:00 configurado e execução automática comprovada pelo teste temporário.
- [x] R9 — Envio ao Google Drive confirmado pelo rclone.
- [x] R10 — Cenário B executado; sessão de terminal registra remoção dos volumes e recuperação dos dados e imagens.

## Documentação e evidências

- [x] Equipe e matrículas registradas em docs/modelo-entrega.md.
- [x] Saídas de terminal, crontab e listagem do Drive registradas no modelo.
- [x] Pasta `logs/` e `logs/backup.log` versionados; o arquivo registra as execuções automáticas comprovadas disponíveis.
- [x] Ambiente: evidencias/ambiente/prints/
- [x] Backup: evidencias/backup/prints/
- [x] Cron: evidencias/cron/
- [x] Google Drive: evidencias/google-drive/R9-1-backup-no-google-drive.png
- [x] Restore: evidencias/restore/cenario-b-terminal.txt e capturas ilustrativas do sistema.

## Pendência para concluir a entrega

- [ ] Enviar o documento de entrega pelo canal indicado pelo professor.

## Observações

- O cron só executa se o computador estiver ligado e sem suspensão. A execução das 02:00 não foi observada porque o computador estava desligado; o teste temporário a cada dois minutos comprovou a execução pelo cron, conforme o guia do professor. Uma execução real de madrugada vale bônus na rubrica.
- A crontab definitiva está configurada para 02:00. O exemplo versionado cria `logs/` antes de abrir o redirecionamento do log.
- O cenário B foi restaurado com o backup local criado às 18:11. O upload ao Drive foi testado separadamente às 19:09; não afirmar que o cenário B foi restaurado do Drive.
- A sessão de terminal gravada é a evidência principal do antes, desastre e depois. Os arquivos de imagem R10-1/R10-3 e R10-2/R10-4 eram duplicatas exatas; por isso, não devem ser apresentados como pares independentes de antes/depois.
- O cenário C (restauração em computador novo usando somente o Drive) não foi executado; é bônus, não requisito obrigatório.
- A pasta do Drive foi compartilhada com acesso de leitor por link, conforme confirmado pela equipe.
- Nunca versionar .env, backups, tokens OAuth ou rclone.conf.
