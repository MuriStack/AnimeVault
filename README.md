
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

O projeto utiliza as seguintes tecnologias:

- **Python e Django:** desenvolvimento da aplicação web.
- **PostgreSQL:** gerenciamento do banco de dados.
- **Docker:** criação e execução dos containers.
- **Docker Compose:** gerenciamento dos serviços.
- **Gunicorn:** servidor de aplicação.
- **Cron:** agendamento automático dos backups.
- **rclone:** integração e envio dos backups ao Google Drive.

## 👥 Equipe de desenvolvimento

| Integrante | Responsabilidade |
|---|---|
| Murilo | Docker e infraestrutura |
| Miguel | Desenvolvimento e configuração dos backups |
| Caio | Automação, Cron e integração com Google Drive |
| Wilson | Restauração, documentação e testes |

## 📌 Status do projeto

🚧 Em desenvolvimento.

## 🎓 Instituição

**Instituto Federal de Educação, Ciência e Tecnologia do Ceará (IFCE)**

Campus Maranguape

**Disciplina:** Administração de Servidores

**Professor:** Alisson

---

*AnimeList — Organização, segurança e recuperação de dados em uma aplicação web.*
