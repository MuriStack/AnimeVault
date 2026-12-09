# Arquitetura do AnimeVault

## Visão geral

O AnimeList utiliza Docker Compose para executar a aplicação web e o banco de dados em containers separados, conectados por uma rede bridge própria.

```mermaid
flowchart TB
    navegador["Navegador<br/>localhost:8001"]
    subgraph docker["Docker Compose — animelist"]
      subgraph rede["Rede bridge: animelist-net"]
        web["web<br/>Django + Gunicorn<br/>porta interna 8000"]
        db["db<br/>PostgreSQL 16<br/>porta interna 5432"]
      end
      media[("Volume animelist_media")]
      pg[("Volume animelist_pgdata")]
      web --- media
      db --- pg
    end
    navegador -->|"porta publicada 8001 → 8000"| web
    web -->|"DB_HOST=db:5432"| db
```

## Serviços

### Web
- Serviço: web; container: animelist-web-1.
- Tecnologias: Django e Gunicorn.
- Porta interna: 8000; porta publicada no host: 8001.
- Volume animelist_media montado em /app/media.
- Política de reinício: unless-stopped.

### Banco de dados
- Serviço: db; container: animelist-db-1.
- Tecnologia: PostgreSQL 16.
- Porta interna: 5432, sem publicação no host.
- Volume animelist_pgdata montado em /var/lib/postgresql/data.
- Healthcheck com pg_isready.
- Política de reinício: unless-stopped.

## Rede e comunicação

- Nome: animelist-net.
- Driver: bridge.
- Os serviços web e db estão conectados à mesma rede.
- A aplicação acessa o banco pelo nome do serviço db, na porta 5432. O DNS interno do Docker resolve esse nome.

## Persistência

| Volume | Conteúdo |
|---|---|
| animelist_pgdata | Dados do PostgreSQL |
| animelist_media | Imagens enviadas pela aplicação |

Os dados persistem quando os containers são removidos com docker compose down. A opção docker compose down -v também remove os volumes e apaga os dados persistidos.

## Segurança

As credenciais e a chave do Django ficam no arquivo local .env, ignorado pelo Git e pelo Docker build. O banco não publica a porta 5432 no host; somente a aplicação web publica a porta 8001.

## Backup e recuperação

O backup inclui banco.sql, media.tar.gz e projeto.tar.gz. O pacote é armazenado localmente e enviado ao Google Drive com rclone. Consulte [Restauração R10](restauracao.md).
