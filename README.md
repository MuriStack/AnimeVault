# 🎌 AnimeList

**Organize seus animes, registre suas avaliações e compartilhe suas opiniões.**

O AnimeList é um projeto acadêmico desenvolvido para a disciplina de Administração de Servidores, do curso Técnico Integrado em Informática do IFCE – Campus Maranguape.

A aplicação consiste em um sistema web para organização de animes, permitindo o gerenciamento de listas pessoais, avaliações, resenhas e visualização de um ranking da turma.

## ✨ Sobre o projeto

O projeto utiliza uma aplicação desenvolvida em Django, integrada a um banco de dados PostgreSQL, para oferecer funcionalidades de cadastro e organização de animes.

Além do funcionamento da aplicação, o trabalho envolve a implantação de toda a infraestrutura utilizando Docker, a configuração de backups automatizados e a demonstração da recuperação do sistema após uma situação de perda de dados.

## 🎯 Objetivos

- Implantar a aplicação utilizando Docker e Docker Compose.
- Separar a aplicação web e o banco de dados em containers.
- Configurar uma rede própria para comunicação entre os serviços.
- Implementar backups completos e automatizados.
- Armazenar os backups no Google Drive.
- Testar a restauração do sistema e dos dados após um desastre.

## 🛠️ Tecnologias

- **Python e Django:** desenvolvimento da aplicação web.
- **PostgreSQL:** gerenciamento do banco de dados.
- **Docker e Docker Compose:** criação e gerenciamento dos containers.
- **Gunicorn:** servidor da aplicação.
- **Cron:** agendamento automático dos backups.
- **rclone:** integração e envio dos backups ao Google Drive.

## 📂 Estrutura do repositório

As pastas abaixo reúnem os componentes principais da aplicação e os materiais necessários para verificar o trabalho:

| Pasta / arquivo | Conteúdo |
|---|---|
| [animes/](animes/) | Aplicação Django responsável pelas funcionalidades relacionadas aos animes. |
| [contas/](contas/) | Aplicação Django relacionada às contas e usuários. |
| [config/](config/) | Configurações centrais do projeto Django. |
| [templates/](templates/) | Templates HTML utilizados na interface web. |
| [static/](static/) | Arquivos estáticos da aplicação. |
| [scripts/](scripts/) | Scripts de backup e restauração, além do exemplo de agendamento no cron. |
| [logs/](logs/) | Registros das execuções automatizadas do backup. Consulte o [backup.log](logs/backup.log). |
| [evidencias/](evidencias/) | Capturas e registros que comprovam os requisitos técnicos R1–R10. |
| [docs/](docs/) | Documentação técnica, relatório de restauração, modelo de entrega e checklist. |

### 📌 Arquivos importantes da infraestrutura

- [docker-compose.yml](docker-compose.yml) — definição dos serviços, rede e volumes Docker.
- [Dockerfile](Dockerfile) — configuração da imagem da aplicação.
- [entrypoint.sh](entrypoint.sh) — preparação e inicialização do container web.
- [.env.example](.env.example) — exemplo das variáveis de ambiente necessárias, sem credenciais reais.
- [.dockerignore](.dockerignore) e [.gitignore](.gitignore) — arquivos excluídos do contexto de build e do versionamento.

## 👨‍🏫 Por onde o professor pode começar

Para facilitar a avaliação, recomendamos esta sequência:

1. **[Modelo de entrega](docs/modelo-entrega.md):** visão geral dos requisitos, configurações, testes e respostas técnicas.
2. **[Checklist final](docs/checklist-final.md):** conferência dos requisitos R1–R10 e das evidências.
3. **[Evidências da infraestrutura (R1–R6)](evidencias/ambiente/prints/):** containers, rede, banco, volumes, credenciais e reinicialização.
4. **[Evidências do backup e agendamento (R7–R8)](evidencias/backup/prints/) e [cron (R8)](evidencias/cron/):** backup completo e execução automática.
5. **[Evidência do Google Drive (R9)](evidencias/google-drive/):** confirmação do envio do backup externo.
6. **[Evidências da restauração (R10)](evidencias/restore/):** sessão de terminal e registros do cenário de recuperação.
7. **[Scripts de backup e restauração](scripts/):** implementação utilizada nos testes.

## 📚 Documentação

- [Arquitetura do projeto](docs/arquitetura.md)
- [Relatório de restauração (R10)](docs/restauracao.md)
- [Modelo de entrega](docs/modelo-entrega.md)
- [Roteiro da apresentação](docs/apresentacao.md)
- [Checklist final](docs/checklist-final.md)

## 👥 Equipe de desenvolvimento

| Integrante | Responsabilidade |
|---|---|
| Murilo | Docker e infraestrutura |
| Miguel | Desenvolvimento e configuração dos backups |
| Caio | Automação, Cron e integração com Google Drive |
| Wilson | Restauração, documentação e testes |

## 📌 Status do projeto

✅ Concluído.

## 🎓 Instituição

**Instituto Federal de Educação, Ciência e Tecnologia do Ceará (IFCE)**

Campus Maranguape

**Disciplina:** Administração de Servidores

**Professor:** Alisson

---

*AnimeList — Organização, segurança e recuperação de dados em uma aplicação web.*
