# Backup e restauração

Este documento descreve como gerar e recuperar os dados persistidos pelo AnimeList usando os scripts disponíveis no projeto.

## Conteúdo do backup

O script `scripts/backup.sh` reúne os componentes necessários para a recuperação:

- Dump do banco PostgreSQL.
- Arquivos enviados à aplicação, armazenados no volume de mídia.
- Arquivos do projeto e configurações necessárias à inicialização.

Os pacotes são criados no diretório local `backups/`, que não deve ser versionado. O script mantém uma quantidade limitada de backups locais e pode enviar os pacotes para um destino remoto configurado com rclone.

## Criar um backup

Com os serviços em execução e o arquivo `.env` configurado:

```bash
./scripts/backup.sh
```

O script registra o andamento da operação e cria um arquivo compactado com data e horário no diretório `backups/`.

## Agendamento automático

O arquivo [crontab.exemplo](../scripts/crontab.exemplo) contém um exemplo de execução diária às 02:00. Antes de instalá-lo, substitua o caminho de exemplo pelo caminho absoluto da pasta do projeto e confira se o computador ficará ligado no horário configurado.

## Restaurar um backup

A restauração pode substituir os dados atuais do banco e da mídia. Antes de continuar, confirme que selecionou o pacote correto e que não há dados recentes que precisem ser preservados.

```bash
./scripts/restore.sh backups/nome-do-backup.tar.gz
```

O script solicita uma confirmação explícita, valida os componentes do pacote, recupera o banco PostgreSQL e os arquivos de mídia e inicia novamente os serviços.

Se o pacote não estiver no diretório local, o script também pode obtê-lo do destino remoto configurado. Para isso, o rclone deve estar instalado e autenticado, e `RCLONE_DESTINO` deve apontar para o diretório remoto correto no arquivo `.env`.

## Cuidados

- Não execute `docker compose down -v` sem um backup válido: a opção `-v` remove os volumes persistentes.
- Guarde os backups em local separado do computador que executa a aplicação.
- Restrinja o acesso aos arquivos de backup. Eles podem conter o arquivo `.env`, código e dados da aplicação.
- Nunca versione `.env`, arquivos de backup, tokens OAuth ou a configuração privada do rclone.
- Depois de restaurar, confira se os serviços estão saudáveis e se os dados e imagens esperados estão disponíveis.
