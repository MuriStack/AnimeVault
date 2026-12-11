# Restauração do AnimeVault (R10)

## Identificação

| Informação | Descrição |
|---|---|
| Aplicação | AnimeVault (projeto AnimeList) |
| Requisito | R10: restauração completa após desastre |
| Responsável pelo registro | Wilson |
| Data do teste | 09/12/2026 |
| Cenário | B — perda dos containers, rede e volumes |
| Versão | 1.1 |

## Objetivo

Comprovar que o sistema pode ser recuperado depois da remoção dos containers, da rede Docker e dos volumes nomeados, preservando os registros do PostgreSQL e os arquivos de mídia.

## Como o restore funciona

Comando utilizado: `./scripts/restore.sh backups/backup_animelist_2026-12-09_1811.tar.gz`. O script solicita a confirmação digitando SIM porque substitui os dados atuais. Em seguida, valida a presença de banco.sql, media.tar.gz e projeto.tar.gz; mantém ou recupera o .env; inicia o PostgreSQL, recria o banco e importa o dump; recria o volume de mídia e extrai as imagens; e inicia novamente o serviço web.

Se o arquivo não estiver localmente, o script tenta baixá-lo do Google Drive usando RCLONE_DESTINO do .env e o remoto configurado no rclone.

## Execução do cenário B

| Horário | Ação | Resultado |
|---|---|---|
| 18:11:33 | Conferência do ambiente e volumes | db healthy, web Up; volumes de banco e mídia presentes |
| 18:11:42 | Execução de backup.sh | Pacote completo criado |
| 18:11:45 | docker compose down -v | Containers, rede e volumes removidos; aplicação indisponível |
| 18:11:58 | Execução de restore.sh | Banco e imagens restaurados; quatro imagens recuperadas |
| 18:12:33 | Conferência final | Containers ativos, banco saudável e volumes recriados |

## Resultado antes e depois

| Dado | Antes | Depois |
|---|---:|---:|
| Usuários | 6 | 6 |
| Animes | 24 | 24 |
| Itens nas listas | 42 | 42 |
| Resenhas | 4 | 4 |
| Capas cadastradas no banco | 4 | 4 |
| Arquivos no volume de mídia | 4 | 4 |

A sessão de terminal registra a conferência inicial, a remoção dos volumes, a execução do restore e a conferência final. Depois da restauração, as contagens permaneceram iguais e os quatro caminhos de imagem foram verificados como existentes.

## Evidências

A evidência principal é a [sessão completa do terminal](../evidencias/restore/cenario-b-terminal.txt), que registra as etapas antes, durante e depois do desastre, incluindo `docker compose down -v`, `restore.sh`, as contagens e a verificação dos arquivos de mídia.

As capturas [R10-1 — catálogo](../evidencias/restore/prints/R10-1-antes-catalogo.png) e [R10-2 — anime com capa](../evidencias/restore/prints/R10-2-antes-anime-com-capa.png) são imagens ilustrativas do sistema em uso. A comprovação da sequência de restauração está no registro de terminal, não em uma comparação entre pares de capturas.

## Cuidados e limitações

- docker compose down -v remove os volumes nomeados e apaga os dados persistidos. Só deve ser executado em um teste planejado, após confirmar que há um backup válido.
- O pacote contém o .env, que pode ter senhas e chaves. A pasta local de backups não deve ser enviada ao GitHub.
- O cenário B foi restaurado com o backup local de 18:11. O envio ao Drive foi testado separadamente às 19:09 com outro arquivo. Portanto, o cenário B não deve ser descrito como restauração feita a partir do Drive.
- O cenário C (computador novo, usando exclusivamente o Drive) não foi executado e não deve ser apresentado como concluído.
- O cron só executa enquanto o computador está ligado e sem suspensão.

## Perguntas que podem surgir

**Por que não basta salvar o banco?** Porque os caminhos das imagens ficam registrados no banco, mas os arquivos estão no volume animelist_media. Sem esse volume, as capas não seriam recuperadas.

**Qual a diferença entre docker compose down e docker compose down -v?** O primeiro remove containers e rede, preservando volumes. A opção -v também remove os volumes e apaga os dados persistidos.

**Como confirmar que os dados voltaram?** Comparando as contagens antes e depois e verificando que os mesmos quatro arquivos de imagem estão presentes. A sessão do terminal registra essa conferência.
