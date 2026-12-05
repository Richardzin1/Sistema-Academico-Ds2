# Sistema Acadêmico - DS2

Sistema acadêmico full-stack desenvolvido para a disciplina **Desenvolvimento de Software para Servidores II** (Fatec São Roque). A aplicação implementa o CRUD completo de alunos (cadastro, consulta, atualização e exclusão) com arquitetura em camadas (Model, Repository, Service, Controller e Router) no backend, integração via `fetch()` no frontend e persistência em banco de dados **MySQL**.

---

## 👤 Identificação

- **Estudante:** Richard da Cruz Semo
- **Curso:** Sistemas para Internet — Fatec São Roque/SP
- **Disciplina:** Desenvolvimento para Servidores II (DS II)
- **Professores:** Marcos Costa

---

## 🚀 Tecnologias Utilizadas

- **Frontend:** HTML5, CSS3 e JavaScript ES6+ (organização em camadas com `fetch()`).
- **Backend:** Node.js, Express e driver MySQL (`mysql2`).
- **Banco de Dados:** MySQL (`sistema_academico`).
- **Ferramentas e Apoio:** Variáveis de ambiente (`dotenv`), CORS, JSON parser, Insomnia e Git/GitHub.

---

## 📁 Estrutura do Projeto

```text
sistema-academico-ds2/
├── backend/
│   ├── src/
│   │   ├── config/      # Configuração de conexão com o MySQL / variáveis de ambiente
│   │   ├── controller/  # Regras de fluxo e respostas HTTP
│   │   ├── model/       # Estrutura e validações de dados
│   │   ├── repository/  # Consultas SQL e acesso ao MySQL
│   │   ├── routes/      # Definição dos endpoints
│   │   ├── service/     # Regras de negócio
│   │   ├── app.js       # Configuração dos middlewares e Express
│   │   └── server.js    # Inicialização do servidor HTTP
│   ├── .env.example     # Modelo de variáveis de ambiente
│   └── package.json
├── frontend/            # Interface gráfica e integração via API
├── database/
│   └── schema.sql       # Criação do banco sistema_academico e da tabela alunos
└── docs/                # Documentação, coleção do Insomnia e evidências


## ⚙️ Instruções de Instalação e Execução

### 1. Banco de Dados (MySQL)
Execute o script de criação do banco e da tabela:

```bash
mysql -u root -p < database/schema.sql

## ⚙️ Instruções de Instalação e Execução

### 1. Banco de Dados (MySQL)
Execute o script de criação do banco e da tabela:

```bash
mysql -u root -p < database/schema.sql

2. Na pasta backend/, copie o arquivo de exemplo e configure suas credenciais locais (o arquivo backend/.env não é versionado no Git):

cd backend
cp .env.example .env

Exemplo de configuração (backend/.env.example):

PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=
DB_NAME=sistema_academico
DB_CONNECTION_LIMIT=10

3. Executando o Backend
cd backend
npm install
npm start