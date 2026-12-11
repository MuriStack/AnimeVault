# Entrega do Trabalho Final — AnimeList

**Disciplina:** Administração de Servidores — IFCE Campus Maranguape  
**Professor:** Alisson  
**Data limite:** 11/12/2026  
**Repositório:** https://github.com/MuriStack/AnimeVault

## Equipe

| Integrante | Matrícula |
|---|---|
| Murilo Maciel Belizario | 20251321000008 |
| Miguel Avila Freitas | 20251321000031 |
| Caio Salgado Marques | 20251321000036 |
| Francisco Wilson Barbosa Souza | 20251321000082 |

**Projeto:** AnimeList.

### Divisão de responsabilidades

A tabela apresenta a responsabilidade principal atribuída a cada integrante nos requisitos técnicos. A divisão não exclui a colaboração entre os integrantes durante o desenvolvimento.

| Integrante | Requisitos | Atividade principal |
|---|---|---|
| Murilo Maciel Belizario | R1–R6 | Configuração da infraestrutura Docker: serviços, rede, publicação de portas, volumes, proteção das credenciais e política de reinicialização. |
| Miguel Avila Freitas | R7 | Implementação do backup completo do banco, dos arquivos de mídia e do projeto, incluindo a retenção. |
| Caio Salgado Marques | R8–R9 | Agendamento automático dos backups com Cron e integração com o Google Drive por meio do rclone. |
| Francisco Wilson Barbosa Souza | R10 | Restauração completa do sistema e validação da recuperação dos dados e arquivos de mídia. |

## 1. Ambiente e arquitetura (R1–R6)

A aplicação utiliza dois serviços Docker Compose: web (Django + Gunicorn, porta interna 8000 e host 8001) e db (PostgreSQL 16, porta interna 5432 sem publicação no host). Ambos estão na rede bridge animelist-net e usam restart unless-stopped. Os volumes nomeados são animelist_pgdata e animelist_media. As credenciais ficam no .env, ignorado pelo Git e pelo Docker build.

Aplicação: http://localhost:8001. As capturas registram o estado dos containers e as verificações de rede, banco sem porta publicada, volumes nomeados, proteção das credenciais e política de reinicialização: [evidências R1–R6](../evidencias/ambiente/prints/).

## 2. Backup completo (R7)

O scripts/backup.sh cria um pacote datado contendo banco.sql (pg_dump), media.tar.gz (volume de imagens), projeto.tar.gz (código e configuração, incluindo .env) e LEIAME.txt. A retenção local padrão mantém os sete backups mais recentes. Evidências: [backup R7](../evidencias/backup/prints/).

## 3. Agendamento (R8)

A crontab instalada executa diariamente às 02:00:

    0 2 * * * /home/belizario/Documentos/Estudos/AnimeVault/scripts/backup.sh >> /home/belizario/Documentos/Estudos/AnimeVault/logs/backup.log 2>&1

O teste temporário de dois em dois minutos ocorreu em 09/12/2026, com execuções registradas às 18:10, 18:12 e 18:14. Depois, a crontab foi alterada para 02:00. As capturas mostram a execução automática, o agendamento definitivo e o backup gerado: [evidências R8](../evidencias/cron/). A pasta `logs/` e o arquivo `logs/backup.log` são versionados. A linha instalada acima corresponde à configuração local registrada; o arquivo `scripts/crontab.exemplo` inclui adicionalmente `mkdir -p` como proteção caso a pasta de logs não exista. O log contém a transcrição dos registros disponíveis das execuções automáticas de 09/12/2026 às 18:10, 18:12 e 18:14; ele não foi preenchido com eventos inventados. As próximas execuções do cron acrescentarão novos registros ao mesmo arquivo. A linha de exemplo em `scripts/crontab.exemplo` cria a pasta antes de iniciar o redirecionamento; a crontab instalada pressupõe que `logs/` já exista. O computador precisa estar ligado e sem suspensão no horário agendado.

## 4. Google Drive (R9)

O backup envia o pacote ao destino rclone configurado no .env como RCLONE_DESTINO=gdrive:backups-animelist.

Teste confirmado em 09/12/2026 às 19:09: arquivo backup_animelist_2026-12-09_1909.tar.gz, tamanho listado de 9.615.233 bytes. O script informou transferência de 100%, e rclone ls confirmou o arquivo no destino. Captura: [R9-1-backup-no-google-drive.png](../evidencias/google-drive/R9-1-backup-no-google-drive.png).

**Acesso à pasta de backups no Google Drive:** o link deve ser enviado diretamente ao professor, com compartilhamento restrito à conta dele. Não inserir o link em um repositório público, pois os pacotes incluem o arquivo `.env`, que pode conter credenciais. A evidência do envio e da listagem do arquivo no Drive está em [R9-1](../evidencias/google-drive/R9-1-backup-no-google-drive.png). Não publicar credenciais OAuth, tokens ou rclone.conf.

## 5. Restauração completa (R10)

Em 09/12/2026 foi realizado o cenário B: `docker compose down -v` removeu containers, rede e volumes; em seguida, `restore.sh` recuperou o banco e as imagens. A evidência principal é a sessão completa do terminal, que registra o estado inicial, a remoção dos volumes, a restauração e a conferência final. As capturas do catálogo e da capa são ilustrativas, não uma comparação independente de antes e depois.

| Dado | Antes | Depois |
|---|---:|---:|
| Usuários | 6 | 6 |
| Animes | 24 | 24 |
| Itens nas listas | 42 | 42 |
| Resenhas | 4 | 4 |
| Capas no banco | 4 | 4 |
| Arquivos de mídia | 4 | 4 |

Relatório: [restauracao.md](restauracao.md). Evidência principal: [sessão completa do terminal](../evidencias/restore/cenario-b-terminal.txt). Capturas ilustrativas: [catálogo](../evidencias/restore/prints/R10-1-antes-catalogo.png) e [anime com capa](../evidencias/restore/prints/R10-2-antes-anime-com-capa.png).

**Nota de precisão:** o cenário B usou o backup local de 18:11. O envio ao Drive foi validado separadamente às 19:09. Não afirmar que o cenário B foi restaurado a partir do Drive.

## 6. Saídas dos terminais

As saídas abaixo foram transcritas das capturas de tela e dos registros de execução disponíveis à equipe. O arquivo `logs/backup.log`, agora versionado, reúne os registros disponíveis do teste automático. Como parte da saída das execuções de 18:12 e 18:14 não está preservada na captura, esses trechos são parciais; as evidências originais continuam sendo as capturas da pasta `evidencias/cron/`.

### 6.1 Estado dos containers — R1

Transcrição da captura [R1-ambiente-funcionando.png](../evidencias/ambiente/prints/R1-ambiente-funcionando.png), registrada em 07/12/2026:

```text
$ docker compose ps
NAME              IMAGE                SERVICE   STATUS                    PORTS
animelist-db-1    postgres:16-alpine   db        Up (healthy)               5432/tcp
animelist-web-1   animelist-web:1.0    web       Up                         0.0.0.0:8001->8000/tcp
                                                                         [::]:8001->8000/tcp
```

### 6.2 Agendamento — R8

Transcrição da captura [R8-2-agendamento-noturno.png](../evidencias/cron/R8-2-agendamento-noturno.png):

```cron
$ crontab -l
0 2 * * * mkdir -p /home/belizario/Documentos/Estudos/AnimeVault/logs && /home/belizario/Documentos/Estudos/AnimeVault/scripts/backup.sh >> /home/belizario/Documentos/Estudos/AnimeVault/logs/backup.log 2>&1
```

### 6.3 Registro das execuções automáticas — R8

Trecho transcrito da captura [R8-1-execucao-automatica.png](../evidencias/cron/R8-1-execucao-automatica.png). O teste temporário ocorreu antes da configuração do envio ao Drive; por isso, o log registra o aviso correspondente:

```text
[2026-12-09 18:10:01] ==== Backup de animelist iniciado ====
[2026-12-09 18:10:02] 1/5 Banco: exportando com pg_dump...
[2026-12-09 18:10:02]     banco.sql: 48K
[2026-12-09 18:10:02] 2/5 Imagens: compactando o volume animelist_media...
[2026-12-09 18:10:03]     media.tar.gz: 16K
[2026-12-09 18:10:03] 3/5 Projeto: código, compose, Dockerfile e .env...
[2026-12-09 18:10:03]     projeto.tar.gz: 5,7M
[2026-12-09 18:10:03] 4/5 Empacotando e aplicando retenção (manter os 7 mais recentes)...
[2026-12-09 18:10:03]     criado: backups/backup_animelist_2026-12-09_1810.tar.gz (5,8M)
[2026-12-09 18:10:03] 5/5 Google Drive...
[2026-12-09 18:10:03] AVISO: envio ao Google Drive ainda não configurado
[2026-12-09 18:10:03] ==== Backup concluído ====

[2026-12-09 18:12:01] ==== Backup de animelist iniciado ====
[2026-12-09 18:12:02]     criado: backups/backup_animelist_2026-12-09_1812.tar.gz (5,8M)
[2026-12-09 18:12:02] AVISO: envio ao Google Drive ainda não configurado
[2026-12-09 18:12:02] ==== Backup concluído ====

[2026-12-09 18:14:01] ==== Backup de animelist iniciado ====
[2026-12-09 18:14:03]     criado: backups/backup_animelist_2026-12-09_1814.tar.gz (5,8M)
[2026-12-09 18:14:03] AVISO: envio ao Google Drive ainda não configurado
[2026-12-09 18:14:03] ==== Backup concluído ====
```

### 6.4 Arquivo no Google Drive — R9

O teste de envio posterior foi confirmado pela captura [R9-1-backup-no-google-drive.png](../evidencias/google-drive/R9-1-backup-no-google-drive.png). A listagem executada com `rclone ls gdrive:backups-animelist` apresentou:

```text
9615233 backup_animelist_2026-12-09_1909.tar.gz
```

O arquivo aparece na pasta `backups-animelist` do Google Drive com tamanho aproximado de 9,2 MB.

## 7. Respostas técnicas

**O que foi completado em relação aos TODOs?** Foram configuradas as políticas de reinício, o destino rclone e a função de envio no backup, além do cron diário. Backup, envio ao Drive e restauração após remoção dos volumes foram testados.

**Maior problema e solução:** a autorização OAuth falhou inicialmente porque a conta não estava cadastrada como usuária de teste do aplicativo. Após adicioná-la no Google Cloud, a autorização foi refeita e o rclone passou a acessar o Drive.

**O que aconteceria se o backup guardasse só o banco?** Os registros voltariam, mas os arquivos do volume animelist_media não. As capas ficariam quebradas porque o banco guarda os caminhos das imagens, não os arquivos em si.

**Regra 3-2-1:** o projeto mantém os dados em execução, um backup local e uma cópia externa no Drive. Isso demonstra a lógica de cópias em locais distintos; a disponibilidade real depende de manter as cópias e credenciais protegidas.

## 8. Pendências para a entrega

- [x] Compartilhar a pasta `backups-animelist` com acesso de leitor por link.
- [ ] Enviar este documento pelo canal indicado pelo professor.
