# 🎌 AnimeList

**Organize seus animes, registre suas avaliações e compartilhe suas opiniões.**

O AnimeList é um projeto acadêmico desenvolvido para a disciplina de Administração de Servidores do curso Técnico Integrado em Informática do IFCE — Campus Maranguape.

A aplicação web usa Django e PostgreSQL para organizar animes, listas pessoais, avaliações, resenhas e o ranking da turma. A infraestrutura é executada com Docker Compose e inclui backup completo, agendamento, cópia externa no Google Drive e restauração testada.

## Tecnologias

- Python, Django e Gunicorn
- PostgreSQL 16
- Docker e Docker Compose
- Cron
- rclone e Google Drive

## Arquitetura

| Componente | Configuração |
|---|---|
| Aplicação web | Container web, porta interna 8000 / host 8001 |
| Banco de dados | Container db, PostgreSQL 16, sem porta publicada no host |
| Rede | animelist-net (bridge) |
| Volume do banco | animelist_pgdata |
| Volume de mídia | animelist_media |

## Backup e recuperação

O script scripts/backup.sh cria um pacote com banco, imagens e arquivos do projeto, mantém os sete backups locais mais recentes e envia o arquivo ao Google Drive por meio do rclone. O cron está configurado para executar diariamente às 02:00.

O script scripts/restore.sh recupera banco e imagens a partir de um pacote local ou, se necessário, tenta baixá-lo do destino configurado no rclone.

## Documentação

- [Arquitetura](docs/arquitetura.md)
- [Relatório de restauração R10](docs/restauracao.md)
- [Modelo de entrega](docs/modelo-entrega.md)
- [Roteiro da apresentação](docs/apresentacao.md)
- [Checklist final](docs/checklist-final.md)

## Evidências

- [Ambiente R1–R6](evidencias/ambiente/prints/)
- [Backup R7](evidencias/backup/prints/)
- [Cron R8](evidencias/cron/)
- [Google Drive R9](evidencias/google-drive/)
- [Restore R10](evidencias/restore/)

## Equipe

Murilo · Miguel · Caio · Wilson

**Instituição:** IFCE — Campus Maranguape  
**Disciplina:** Administração de Servidores  
**Professor:** Alisson

---

*AnimeList — Organização, segurança e recuperação de dados em uma aplicação web.*
