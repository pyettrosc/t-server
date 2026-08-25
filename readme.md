# t-server

API desenvolvida com Node.js e Express.

## 🚀 Tecnologias

* Node.js
* Express
* PostgreSQL
* Sequelize
* JWT
* bcryptjs

## 📌 Rotas da API

### 👤 Registrar usuário

**POST** `/registrar`

Responsável por cadastrar um novo usuário.

**Body:**

```json
{
  "nome": "João",
  "email": "joao@email.com",
  "senha": "123456"
}
```

---

### 🔐 Login

**POST** `/login`

Realiza o login do usuário e gera um token de autenticação JWT.

**Body:**

```json
{
  "email": "joao@email.com",
  "senha": "123456"
}
```

**Resposta esperada:**

```json
{
  "token": "seu_token_jwt"
}
```

---

### 🏠 Painel

**GET** `/painel`

Rota protegida. É necessário estar autenticado para acessar.

**Header:**

```text
Authorization: Bearer SEU_TOKEN
```

---

### 👑 Administrador

**GET** `/admin`

Rota protegida destinada ao administrador.

**Header:**

```text
Authorization: Bearer SEU_TOKEN
```

## ▶️ Como executar

Instale as dependências:

```bash
npm install
```

Inicie o servidor:

```bash
node server.js
```

## 🧪 Testando

As rotas podem ser testadas utilizando:

* Postman
* Insomnia
* Thunder Client

## 🔗 Repositório

https://github.com/pyettrosc/t-server
