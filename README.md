# 🎤 Karaoke GTG

### 💻 Projeto Integrador — 2º Semestre
### 🎓 Curso: Sistemas para Internet
### 🏫 Centro Universitário Santo Amaro

**🚀 Desenvolvimento Web | 🗄️ Banco de Dados | 💻 Desenvolvimento de Software**

O **Karaoke GTG** é um projeto acadêmico desenvolvido durante o segundo semestre do curso de Sistemas para Internet, com o objetivo de aplicar conhecimentos de programação, desenvolvimento web e gerenciamento de banco de dados.

A aplicação foi desenvolvida para permitir o gerenciamento de um catálogo musical, oferecendo recursos para cadastrar, visualizar, editar e excluir informações sobre músicas.

O projeto representa uma oportunidade de colocar em prática conceitos de desenvolvimento de aplicações web, integração com banco de dados, operações CRUD e gerenciamento de sessões.

---

## 🚀 Sobre o projeto

### 🎶 Karaoke GTG — Sistema de Gerenciamento Musical

O Karaoke GTG é uma aplicação web que permite administrar um catálogo de músicas por meio de uma interface intuitiva.

O sistema organiza informações musicais como:

- Título da música;
- Nome do cantor;
- Compositores;
- Ano de lançamento;
- Versão da música;
- Estilo musical;
- Restrição de conteúdo.

Além do gerenciamento do catálogo, a aplicação possui uma área de acesso administrativo para controlar o acesso às funcionalidades do sistema.

---

## ⚙️ Funcionalidades

O projeto apresenta as seguintes funcionalidades implementadas no código:

- 🔐 Tela de acesso administrativo;
- 👤 Gerenciamento de sessão do usuário;
- 🎵 Cadastro de músicas;
- 📋 Listagem de músicas cadastradas;
- ✏️ Edição de informações musicais;
- 🗑️ Exclusão de registros;
- 🎼 Organização de músicas por estilo musical;
- 🔞 Identificação de restrições de conteúdo;
- 🚪 Encerramento de sessão (logout).

---

## 🛠️ Tecnologias e ferramentas

O desenvolvimento do Karaoke GTG utiliza tecnologias voltadas à construção de aplicações web e gerenciamento de dados.

| Tecnologia | Aplicação no projeto |
|---|---|
| 🐘 PHP | Desenvolvimento da lógica e funcionalidades do sistema |
| 🌐 HTML5 | Estruturação das páginas web |
| 🎨 CSS3 | Estilização e identidade visual |
| 🅱️ Bootstrap 5.3 | Componentes e estrutura da interface |
| 🗄️ SQLite | Armazenamento e gerenciamento dos dados |
| 🔌 PDO | Conexão e operações com o banco de dados |
| 🔧 Git e GitHub | Versionamento e compartilhamento do projeto |

---

## 🗄️ Banco de dados

O projeto utiliza **SQLite** como sistema de gerenciamento de banco de dados, armazenando as informações no arquivo `karaoke.bd`.

O banco de dados possui três tabelas principais:

| Tabela | Finalidade |
|---|---|
| `administrador` | Armazenamento dos dados de acesso administrativo |
| `musica` | Armazenamento das informações das músicas |
| `estilo_musica` | Cadastro dos estilos musicais disponíveis |

A tabela de músicas possui relacionamento com a tabela de estilos musicais por meio do campo `estilo`.

---

## 📂 Estrutura do projeto

A aplicação está organizada da seguinte maneira:

```text
ProjetoIntegrador2Semestre/
│
├── README.md
│
└── ProjetoIntegrador2/
    │
    ├── index.php
    ├── menu.php
    ├── cadastro.php
    ├── cadAcao.php
    ├── editar.php
    ├── edAcao.php
    ├── excluir.php
    ├── conexao.php
    ├── protect.php
    ├── logout.php
    ├── estilo.css
    ├── karaoke.bd
    ├── image.jpg
    ├── icon.gif
    ├── setaazul.png
    └── setaroxa.png
```

---

## 🚀 Como executar o projeto

### Pré-requisitos

Antes de executar a aplicação, é necessário possuir:

- PHP instalado;
- Extensão PDO habilitada;
- Extensão PDO_SQLite habilitada;
- Navegador web;
- Conexão com a internet para carregar o Bootstrap via CDN.

### 1. Clone o repositório

```bash
git clone https://github.com/LucasNoedaSilva/ProjetoIntegrador2Semestre.git
```

### 2. Acesse a pasta da aplicação

```bash
cd ProjetoIntegrador2Semestre/ProjetoIntegrador2
```

### 3. Inicie o servidor PHP

```bash
php -S localhost:8000
```

### 4. Acesse no navegador

```text
http://localhost:8000
```

**Observação:** o arquivo `karaoke.bd` deve permanecer na pasta da aplicação, com permissão de leitura e escrita para o PHP.

---

## 🎯 Objetivos acadêmicos

O desenvolvimento do Karaoke GTG tem como principais objetivos:

- Aplicar conceitos de programação utilizando PHP;
- Desenvolver aplicações web dinâmicas;
- Compreender a integração entre aplicações e bancos de dados;
- Trabalhar com operações CRUD (Create, Read, Update e Delete);
- Utilizar consultas SQL para manipulação de informações;
- Implementar mecanismos de controle de acesso;
- Desenvolver interfaces utilizando HTML, CSS e Bootstrap;
- Aprimorar a organização e estruturação de projetos;
- Desenvolver habilidades de resolução de problemas.

---

## 🧠 Conhecimentos aplicados

Durante o desenvolvimento do projeto, foram trabalhados conceitos importantes para a formação em Sistemas para Internet:

- Desenvolvimento back-end com PHP;
- Manipulação de formulários HTML;
- Integração com banco de dados SQLite;
- Utilização de PDO para consultas SQL;
- Operações de inserção, consulta, atualização e exclusão;
- Controle de sessões em PHP;
- Organização de arquivos e responsabilidades da aplicação;
- Estilização de interfaces com CSS e Bootstrap.

---

## 📈 Em constante evolução

O Karaoke GTG representa mais uma etapa da minha evolução acadêmica e profissional na área de tecnologia.

Por meio desse projeto, tive a oportunidade de trabalhar com conceitos de desenvolvimento web, manipulação de dados e construção de funcionalidades que compõem uma aplicação dinâmica.

Cada projeto desenvolvido durante a graduação representa uma oportunidade de transformar conhecimento teórico em experiência prática.

> **Aprender → Planejar → Desenvolver → Testar → Evoluir 🚀**

---

## 🤝 Vamos nos conectar?

<a href="https://www.linkedin.com/in/lucasnoedasilva/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
&nbsp;
<a href="https://github.com/LucasNoedaSilva" target="_blank">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

---

<div align="center">

<img src="https://komarev.com/ghpvc/?username=LucasNoeDaSilva&color=blueviolet&style=flat-square&label=Visualizações+do+perfil" alt="Visualizações do perfil"/>

### Obrigado pela visita! 🚀

**Sempre aprendendo, desenvolvendo e evoluindo.**

</div>