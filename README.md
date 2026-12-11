# AnimeList

Aplicação web para organizar animes, acompanhar listas pessoais, avaliar títulos e compartilhar resenhas.

## Funcionalidades

- Catálogo de animes com busca e filtros por gênero.
- Página de detalhes com sinopse, informações e avaliações.
- Lista pessoal com status de acompanhamento e progresso de episódios.
- Avaliações e resenhas associadas à conta do usuário.
- Rankings de animes mais bem avaliados e populares.
- Cadastro de animes e capas por usuários autenticados.

## Tecnologias

- Python 3
- Django 5.2
- PostgreSQL 16
- Docker e Docker Compose
- Gunicorn
- WhiteNoise
- Pillow

## Executar com Docker

### Pré-requisitos

- Docker Engine
- Docker Compose v2

### Configuração

Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/MuriStack/AnimeVault.git
cd AnimeVault
```

Crie o arquivo de ambiente a partir do modelo:

```bash
cp .env.example .env
```

Edite o arquivo `.env` e defina, no mínimo, uma chave `SECRET_KEY` própria e uma senha segura para `POSTGRES_PASSWORD`. Não compartilhe nem versione esse arquivo.

### Inicialização

```bash
docker compose up -d --build
```

A aplicação ficará disponível em:

```
http://localhost:8001
```

O container web executa as migrações e carrega os dados iniciais quando o banco está vazio. Para criar um usuário administrador, defina também `DJANGO_SUPERUSER_USERNAME` e `DJANGO_SUPERUSER_PASSWORD` no arquivo `.env` antes de iniciar os containers.

### Comandos úteis

```bash
docker compose ps
docker compose logs -f web
docker compose down
```

Os dados do PostgreSQL e os arquivos enviados são armazenados em volumes Docker nomeados. O comando `docker compose down` preserva esses volumes. **Evite `docker compose down -v`**, pois ele também remove os volumes e apaga os dados persistidos.

## Backup e restauração

O projeto inclui scripts para backup do banco, dos arquivos de mídia e dos arquivos necessários à aplicação:

- `scripts/backup.sh`: gera um pacote de backup e aplica retenção local.
- `scripts/restore.sh`: restaura o banco e os arquivos de mídia a partir de um pacote.
- `scripts/crontab.exemplo`: exemplo de agendamento diário do backup.

Para gerar um backup:

```bash
./scripts/backup.sh
```

Para restaurar um pacote existente:

```bash
./scripts/restore.sh backups/nome-do-backup.tar.gz
```

A restauração substitui dados existentes e exige confirmação. Leia [docs/restauracao.md](docs/restauracao.md) antes de executá-la. Os pacotes de backup podem conter configurações sensíveis: mantenha-os fora do Git e em armazenamento com acesso restrito.

O envio para armazenamento remoto pode ser configurado com `rclone` e a variável `RCLONE_DESTINO` no arquivo local `.env`.

## Estrutura do projeto

```
.
├── animes/              # Catálogo, listas, avaliações e resenhas
├── contas/              # Funcionalidades de conta
├── config/              # Configurações do Django
├── docs/                # Documentação técnica
├── scripts/             # Backup, restauração e agendamento
├── static/              # Arquivos estáticos
├── templates/           # Templates HTML
├── Dockerfile
├── docker-compose.yml
├── entrypoint.sh
├── manage.py
└── requirements.txt
```

## Configuração local

As variáveis de ambiente necessárias estão documentadas em [.env.example](.env.example). O arquivo `.env` real, credenciais, tokens, arquivos de backup e dados de usuários não devem ser adicionados ao repositório.

## Licença

Consulte o arquivo [LICENSE](LICENSE).
