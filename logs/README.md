# Registros de execução

Esta pasta armazena os registros produzidos automaticamente pelo agendamento do backup.

- `backup.log`: saída do `scripts/backup.sh`, incluindo início, etapas, envio ao Google Drive, conclusão e erros.
- O cron deve redirecionar a saída padrão e os erros para `backup.log` usando `>> .../logs/backup.log 2>&1`, preservando o histórico entre execuções.
- O arquivo é versionado para servir como evidência das execuções. Não coloque aqui arquivos de backup, credenciais ou tokens.

Após clonar o repositório, a primeira execução do cron preencherá o log. Não foram inventadas entradas históricas: os registros devem corresponder à saída real do script na máquina em que ele foi executado.
