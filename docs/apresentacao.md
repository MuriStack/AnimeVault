# Roteiro de apresentação — AnimeList

**Duração-alvo:** 8 a 10 minutos. Não executar configurações nem etapas destrutivas ao vivo; apresentar as evidências registradas. Todos os integrantes devem falar.

## Distribuição sugerida

| Integrante | Parte | Tempo |
|---|---|---:|
| Murilo | Projeto, arquitetura, Docker e requisitos R1–R6 | 2 min |
| Miguel | Backup completo R7 e conteúdo do pacote | 1 min 30 s |
| Caio | Cron R8 e Google Drive R9 | 2 min |
| Wilson | Restore R10, registro do terminal e conclusão | 2 min 30 s |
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

Apresentar a sessão completa do terminal do cenário B de 09/12/2026: estado inicial, backup, docker compose down -v, restore.sh e conferência final. Ela registra as contagens antes/depois (6 usuários, 24 animes, 42 itens de lista, 4 resenhas e 4 imagens) e a verificação dos quatro arquivos de mídia. As capturas do catálogo e da capa são ilustrativas; a comprovação da sequência está no terminal.

**Precisão importante:** o cenário B foi restaurado com o backup local de 18:11. O upload ao Drive foi validado separadamente às 19:09. Não afirmar que o cenário B foi restaurado do Drive.

### 6. Conclusão — todos

Concluir que a solução reúne isolamento, persistência, backup completo, agendamento, cópia externa e restauração testada.

## Perguntas e respostas para estudar

As respostas abaixo servem como material de estudo. A equipe deve compreender a lógica e explicar com as próprias palavras, em vez de apenas decorar.

### 1. Por que o banco não publica a porta 5432 no host?

Porque somente a aplicação web precisa acessar o PostgreSQL. Os dois serviços estão na rede Docker `animelist-net`, então o serviço `web` consegue encontrar o banco pelo nome DNS `db` e pela porta interna 5432. Não publicar essa porta no computador reduz a exposição do banco a conexões externas desnecessárias.

### 2. Como o serviço web encontra o banco?

O Docker Compose fornece resolução de nomes entre os serviços da mesma rede. A aplicação usa o nome do serviço `db` como endereço do banco, em vez de usar `localhost`. Dentro do container web, `localhost` apontaria para o próprio container web, não para o PostgreSQL.

### 3. O que o parâmetro `-T` faz em `docker compose exec -T`?

Ele desativa a alocação de um pseudo-terminal. Isso é importante em scripts automatizados e no cron, que executam sem um terminal interativo. Assim, a saída do comando pode ser redirecionada e processada corretamente.

### 4. O que existe em cada parte do backup?

- `banco.sql`: exportação lógica do PostgreSQL, criada com `pg_dump`; contém os registros do banco.
- `media.tar.gz`: arquivos enviados ao sistema, como as capas, armazenados no volume `animelist_media`.
- `projeto.tar.gz`: código e arquivos de configuração necessários para recuperar o projeto, incluindo o `.env`.
- `LEIAME.txt`: informações e orientações para identificar e restaurar o pacote.

O arquivo externo reúne essas partes em um pacote datado.

### 5. Por que o backup precisa incluir as imagens?

O banco guarda os dados dos animes e os caminhos dos arquivos, mas as imagens ficam no volume `animelist_media`. Se somente o banco fosse restaurado, os registros voltariam, mas os arquivos de imagem não. As páginas poderiam apontar para capas inexistentes.

### 6. Por que usamos `pg_dump` em vez de copiar diretamente os arquivos do volume do PostgreSQL?

O `pg_dump` produz uma exportação lógica apropriada para restauração. Copiar diretamente os arquivos internos do PostgreSQL enquanto o banco está em execução pode gerar uma cópia inconsistente ou corrompida. Por isso, o script exporta o banco com a ferramenta própria do PostgreSQL.

### 7. O que significam `>>` e `2>&1` na linha do cron?

O operador `>>` acrescenta a saída padrão ao final do arquivo de log, sem apagar o conteúdo anterior. Já `2>&1` direciona a saída de erro (descritor 2) para o mesmo destino da saída padrão (descritor 1). Assim, mensagens normais e erros ficam registrados no log.

### 8. Por que a linha do cron usa caminhos absolutos?

O cron não necessariamente inicia os comandos no diretório do projeto nem utiliza o mesmo ambiente de um terminal aberto pelo usuário. Os caminhos absolutos indicam exatamente qual script e arquivo de log devem ser usados, evitando depender do diretório atual.

### 9. O que acontece se o computador estiver desligado ou suspenso às 02:00?

O cron não consegue executar o backup enquanto o computador está desligado ou suspenso. A execução agendada pode ser perdida; não se deve presumir que ela será realizada automaticamente quando o computador ligar. Por isso, a máquina precisa estar ligada e ativa no horário configurado, a menos que exista outro mecanismo específico para recuperar tarefas perdidas.

### 10. Qual a diferença entre `docker compose down` e `docker compose down -v`?

`docker compose down` remove os containers e a rede criada pelo Compose, mas preserva os volumes nomeados por padrão. Os dados persistidos continuam armazenados. Já `docker compose down -v` também remove os volumes declarados pelo projeto, apagando os dados persistidos do banco e os arquivos de mídia. No cenário B, esse segundo comando simulou a perda dos volumes.

### 11. O que recomenda a regra 3-2-1? O projeto a aplica?

A regra recomenda manter três cópias dos dados, em dois tipos ou meios de armazenamento diferentes, com pelo menos uma cópia fora do local principal. No projeto, consideramos os dados em uso, o backup armazenado localmente e a cópia enviada ao Google Drive. Isso segue a lógica da regra, embora seja um ambiente acadêmico simples e não substitua uma estratégia profissional com mídias e contas independentes.

### 12. Por que não podemos publicar o `.env`, tokens OAuth ou o `rclone.conf`?

Esses arquivos podem conter senhas, chaves, tokens e informações que permitem acessar serviços. Se forem publicados, outras pessoas podem obter acesso ao banco ou à conta do Google Drive. Por isso, ficam fora do Git e não devem aparecer em capturas públicas. Como o pacote de backup inclui o `.env`, a pasta do Drive deve permanecer restrita e ser compartilhada somente com quem precisa acessá-la.

### 13. Por que configurar um cliente próprio no Google Cloud para o rclone?

O rclone precisa de autorização para acessar o Google Drive. Um cliente OAuth próprio permite que a equipe use as credenciais do projeto configurado no Google Cloud, em vez de depender de credenciais compartilhadas do aplicativo padrão do rclone. Durante a configuração, a conta utilizada precisou ser cadastrada como usuária de teste do aplicativo para concluir a autorização enquanto ele estava no modo de teste.

### 14. O que acontece se o backup for enviado ao Drive, mas nunca for testado?

O envio confirma que um arquivo chegou ao armazenamento remoto, mas não garante sozinho que ele esteja íntegro ou que possa ser restaurado. Por isso, a equipe também testou o procedimento de restauração. Neste projeto, o cenário B foi restaurado a partir do backup local; o envio ao Drive foi validado separadamente. Não devemos afirmar que o restore do cenário B foi feito baixando o arquivo do Drive.

## Checklist de apresentação

- [ ] Deixar os prints R1–R10 organizados e legíveis.
- [ ] Abrir o Google Drive na pasta backups-animelist.
- [ ] Confirmar que a pasta foi compartilhada com o professor como leitor.
- [ ] Conferir docs/modelo-entrega.md.
- [ ] Todos os integrantes devem saber explicar o fluxo completo.
