# Restauração do AnimeVault (R10)

## 1. Identificação

| Informação | Descrição |
|---|---|
| *Aplicação* | AnimeVault (projeto AnimeList) |
| *Documento* | Teste de restauração completa após desastre |
| *Requisito* | R10: restore completo após um desastre (não só do banco) |
| *Responsável* | Wilson |
| *Data do teste* | 09/12/2026 |
| *Cenário realizado* | B: "Perdemos os volumes" (obrigatório) |
| *Versão do documento* | 1.0 |
| *Referências* | [`scripts/restore.sh`](../scripts/restore.sh) · [`scripts/backup.sh`](../scripts/backup.sh) · [Arquitetura](arquitetura.md) |

## 2. Objetivo

Provar que o AnimeVault **sobrevive a um desastre**: depois de apagar os containers, a rede e os volumes, o sistema volta
a partir do arquivo de backup com **os mesmos dados no banco e as mesmas imagens** de antes.

> Um backup que nunca foi restaurado não é backup: só dá para confiar nele depois de testar o restore.

## 3. O que o `restore.sh` faz

Uso: `./scripts/restore.sh backups/backup_animelist_AAAA-MM-DD_HHMM.tar.gz` (pede para digitar `SIM` antes de apagar algo).

| Etapa | O que acontece | Por que assim |
|:---:|---|---|
| 1/5 | Abre o pacote e confere se tem `banco.sql`, `media.tar.gz` e `projeto.tar.gz` | Não começa a apagar nada se o backup estiver incompleto |
| 2/5 | Mantém o `.env` atual ou, se ele não existir, recupera o `.env` de dentro do `projeto.tar.gz` | Numa máquina nova as senhas também precisam voltar |
| 3/5 | Sobe o `db`, para o `web`, apaga o banco `animelist` e carrega o `banco.sql` | O banco volta exatamente como estava no momento do backup |
| 4/5 | Apaga o conteúdo do volume `animelist_media` e extrai as imagens do backup | Usa a própria imagem da aplicação, para os arquivos voltarem com o dono certo (usuário `app`) |
| 5/5 | Sobe o `web` de novo | O sistema volta a responder em `http://localhost:8001` |

Se o arquivo não estiver na pasta `backups/`, o script tenta baixá-lo do Google Drive com o `rclone`, usando a variável
`RCLONE_DESTINO` do `.env` (no modelo do professor: `RCLONE_DESTINO=gdrive:backups-animelist`, configurada no R9).

## 4. Cenário B: "Perdemos os volumes"

Antes do teste foi cadastrado um anime de teste **com capa**: *AnimeVault: Cenario B*, com nota 10 e uma resenha.

| # | Horário | Comando | Resultado |
|:---:|:---:|---|---|
| 1 | 18:11:33 | `docker compose ps` | `db (healthy)` e `web Up`; volumes `animelist_pgdata` e `animelist_media` existem |
| 2 | 18:11:42 | `./scripts/backup.sh` | `backups/backup_animelist_2026-12-09_1811.tar.gz` com `banco.sql`, `media.tar.gz`, `projeto.tar.gz` e `LEIAME.txt` |
| 3 | 18:11:45 | `docker compose down -v` | Containers, rede e **volumes apagados**; `docker volume ls` não mostra nada do animelist; site fora do ar |
| 4 | 18:11:58 | `./scripts/restore.sh backups/backup_animelist_2026-12-09_1811.tar.gz` | Restore concluído em 25 segundos; "4 arquivo(s) de imagem restaurado(s)" |
| 5 | 18:12:33 | `docker compose ps` e conferência | Containers no ar, volumes recriados, o log diz "banco já tem dados: nada a carregar" |

### Resultado: antes × depois

| Item | Antes do desastre | Depois do restore |
|---|:---:|:---:|
| Usuários | 6 | 6 |
| Animes | 24 | 24 |
| Itens nas listas (com notas) | 42 | 42 |
| Resenhas | 4 | 4 |
| Capas cadastradas no banco | 4 | 4 |
| Arquivos no volume de imagens | 4 | 4 |
| Capa do *AnimeVault: Cenario B* abre no navegador | ✅ | ✅ |

**✅ Resultado esperado alcançado:** o sistema voltou com os mesmos dados **e** as mesmas imagens de antes.

Para conferir os números antes e depois, sem nenhum script extra:

```bash
docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM animes_anime) AS animes, (SELECT count(*) FROM animes_itemlista) AS itens_lista, (SELECT count(*) FROM animes_resenha) AS resenhas, (SELECT count(*) FROM auth_user) AS usuarios;"'
docker compose exec -T web sh -c 'find /app/media -type f | wc -l'     # arquivos de imagem no volume
```

## 5. Evidências

| Arquivo | O que mostra |
|---|---|
| [`cenario-b-terminal.txt`](../evidencias/restore/cenario-b-terminal.txt) | Sessão do terminal gravada com `script`, com data e hora de cada etapa: antes, backup, `down -v`, restore e conferência |
| [`R10-1-antes-catalogo.png`](../evidencias/restore/prints/R10-1-antes-catalogo.png) | Catálogo no navegador antes do desastre |
| [`R10-2-antes-anime-com-capa.png`](../evidencias/restore/prints/R10-2-antes-anime-com-capa.png) | Anime cadastrado pela equipe, com capa, nota e resenha, antes do desastre |
| [`R10-3-depois-catalogo.png`](../evidencias/restore/prints/R10-3-depois-catalogo.png) | Catálogo no navegador depois do restore |
| [`R10-4-depois-anime-com-capa.png`](../evidencias/restore/prints/R10-4-depois-anime-com-capa.png) | O mesmo anime depois do restore: capa, nota e resenha de volta |

## 6. Como repetir o teste

```bash
cd ~/AnimeVault
./scripts/backup.sh                                   # 1. backup completo
docker compose down -v                                # 2. desastre: apaga containers, rede e volumes
docker volume ls | grep animelist                     #    (nada aparece)
./scripts/restore.sh backups/<backup-mais-recente>.tar.gz   # 3. restore (digitar SIM)
docker compose ps                                     # 4. db (healthy) e web Up
docker compose logs web | grep "banco já tem dados"   #    não recarregou os dados de exemplo
```

E no navegador: os cadastros da equipe estão lá e **as imagens abrem**.

## 7. Observações

- O `docker compose down` só remove containers e rede; o `down -v` remove **também os volumes**, ou seja, apaga o banco e as imagens. Por isso ele foi usado para simular o desastre.
- O pacote de backup leva uma cópia do `.env` (com as senhas). Por isso a pasta `backups/` está no `.gitignore` e o arquivo nunca vai para o GitHub.
- **Cenário C (bônus, "computador novo")**: depende do backup já estar no Google Drive (R9). Quando o envio estiver funcionando, o restore pode baixar o arquivo direto do Drive com `./scripts/restore.sh <nome-do-backup>.tar.gz`.

## 8. Perguntas que a banca pode faze

**O que aconteceria se o backup guardasse só o banco?**
O banco voltaria apontando para arquivos como `capas/animevault-cenario-b.png` que não existem mais no volume de imagens:
os cadastros aparecem, mas as capas ficam quebradas. Pela rubrica, isso limita o critério de restore a 0,5.

**O que faz o `docker compose down -v` que o `docker compose down` não faz?**
Apaga os volumes nomeados (`animelist_pgdata` e `animelist_media`), onde ficam o banco e as imagens.

**Como saber que o restore não recarregou só os dados de exemplo?**
O `entrypoint.sh` só carrega os dados iniciais se o banco estiver vazio. Depois do restore, o log mostra
"banco já tem dados: nada a carregar", e o anime cadastrado pela equipe está lá.
