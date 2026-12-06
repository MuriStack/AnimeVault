# Arquitetura do AnimeVault

## Visão geral

O AnimeVault utiliza Docker Compose para executar a aplicação web e o banco de dados em containers separados.

## Serviços

### Web
- Tecnologia: Django e Gunicorn
- Container: animelist-web-1
- Porta interna: 8000
- Porta externa: 8001
- Responsável por executar a aplicação.

### Banco de dados
- Tecnologia: PostgreSQL 16
- Container: animelist-db-1
- Porta interna: 5432
- Não possui porta publicada no computador.
- Responsável por armazenar os dados da aplicação.

## Rede

- Nome: animelist-net
- Tipo: bridge
- Conecta os serviços web e db.

## Volumes

- animelist_pgdata: armazena os dados do PostgreSQL.
- animelist_media: armazena as imagens enviadas à aplicação.

## Comunicação

O serviço web acessa o banco de dados pelo nome `db`, utilizando a porta 5432, dentro da rede Docker.

## Recuperação

O projeto prevê backups do banco de dados, das imagens e dos arquivos do projeto, permitindo restaurar o ambiente em caso de perda.