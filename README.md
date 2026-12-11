# 🎌 AnimeList

**Organize seus animes, registre suas avaliações e compartilhe suas opiniões.**

O AnimeList é um projeto acadêmico desenvolvido para a disciplina de Administração de Servidores, do curso Técnico Integrado em Informática do IFCE – Campus Maranguape.

A aplicação consiste em um sistema web para organização de animes, permitindo o gerenciamento de listas pessoais, avaliações, resenhas e visualização de um ranking da turma.

## ✨ Sobre o projeto

O projeto utiliza Django e PostgreSQL. O trabalho envolve a implantação da infraestrutura com Docker, a configuração de backups automatizados e a demonstração da recuperação do sistema após uma situação de perda de dados.

## 🛠️ Tecnologias

- **Python e Django:** aplicação web.
- **PostgreSQL:** banco de dados.
- **Docker e Docker Compose:** containers e infraestrutura.
- **Gunicorn:** servidor da aplicação.
- **Cron:** agendamento dos backups.
- **rclone:** integração com o Google Drive.

## 📦 Arquivos principais para avaliação

Esta é a parte mais importante para a conferência da entrega. O professor pode começar pelos documentos abaixo, sem precisar analisar inicialmente todo o código-fonte da aplicação.

| Arquivo ou pasta | O que verificar |
|---|---|
| [docs/modelo-entrega.md](docs/modelo-entrega.md) | **Documento principal da entrega:** descrição da implementação, comprovações dos requisitos e respostas às perguntas técnicas do trabalho. |
| [docs/checklist-final.md](docs/checklist-final.md) | Checklist de conclusão dos requisitos R1–R10. |
| [docs/restauracao.md](docs/restauracao.md) | Relato do teste de restauração, incluindo o cenário executado e os dados conferidos. |
| [evidencias/](evidencias/) | Capturas de tela e registros usados para comprovar a execução dos requisitos. |
| [logs/backup.log](logs/backup.log) | Registros disponíveis das execuções do script de backup. |
| [scripts/backup.sh](scripts/backup.sh) | Script responsável pela criação dos backups. |
| [scripts/restore.sh](scripts/restore.sh) | Script utilizado para restaurar o sistema. |
| [scripts/crontab.exemplo](scripts/crontab.exemplo) | Exemplo da configuração de agendamento automático. |
| [docker-compose.yml](docker-compose.yml) | Configuração dos serviços, da rede e dos volumes Docker. |

### Ordem recomendada de consulta

1. Leia o [modelo de entrega](docs/modelo-entrega.md), que reúne as informações necessárias para avaliar o trabalho.
2. Consulte o [checklist final](docs/checklist-final.md) para localizar os requisitos R1–R10.
3. Abra a pasta [evidencias/](evidencias/) para conferir as comprovações de cada etapa.
4. Confira o [relatório de restauração](docs/restauracao.md) e o [log de backup](logs/backup.log).
5. Se desejar verificar a implementação, consulte os scripts e o arquivo `docker-compose.yml` indicados acima.

### Backup externo

A pasta de backups no Google Drive está disponível para consulta em [backups-animelist](https://drive.google.com/drive/folders/1-qwvSzSnmuYdyoVyKIJnmO178T1ML2zC?usp=drive_link). O acesso foi configurado como leitor para quem possui o link.

## 🗂️ Código-fonte da aplicação

As pastas `animes/`, `contas/`, `config/`, `templates/` e `static/` contêm o código e os recursos da aplicação web. Elas fazem parte do projeto, mas não são o ponto de partida para a conferência dos requisitos de infraestrutura.

Outros arquivos de configuração relevantes:

- [Dockerfile](Dockerfile) — configuração da imagem da aplicação.
- [entrypoint.sh](entrypoint.sh) — inicialização do container web.
- [.env.example](.env.example) — exemplo das variáveis de ambiente, sem credenciais reais.
- [.dockerignore](.dockerignore) e [.gitignore](.gitignore) — regras de exclusão de arquivos.

## 👥 Equipe de desenvolvimento

| Integrante | Responsabilidade |
|---|---|
| Murilo | Docker e infraestrutura |
| Miguel | Desenvolvimento e configuração dos backups |
| Caio | Automação, Cron e integração com Google Drive |
| Wilson | Restauração, documentação e testes |

## 🎓 Instituição

**Instituto Federal de Educação, Ciência e Tecnologia do Ceará (IFCE)**  
Campus Maranguape  
**Disciplina:** Administração de Servidores  
**Professor:** Alisson

---

*AnimeList — Organização, segurança e recuperação de dados em uma aplicação web.*
