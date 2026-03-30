# API Fullstack Stack - Gerenciamento de Usuários e Carros

## 📋 Descrição

Projeto backend Node.js com Express.js para CRUD de **Usuários** e **Carros**.  
Utiliza **MongoDB** (para dados não relacionais) e **MySQL** (para loja de carros).  
Estrutura MVC com middlewares de validação e logger.

**Portas principais:**

- Servidor API: `http://localhost:3000`
- MongoDB: `localhost:27019`
- MySQL: `localhost:3307`

## 🛠️ Pré-requisitos

- Node.js (v18+)
- Docker & Docker Compose
- VS Code com extensão **Thunder Client**
- Git (para clonar)

## 🚀 Passo a Passo para Executar

### 1. Clonar o Repositório

```bash
cd c:/Users/renan/Downloads/Fullstack_Stack
```

### 2. Instalar Dependências

```bash
npm install
```

### 3. Iniciar Bancos de Dados (Docker)

```bash
docker-compose up -d
```

- Isso inicia MongoDB (container: `fullstack`) e MySQL (container: `mysql_fullstack`).
- Verifique: `docker ps`

### 4. Executar o Servidor

```bash
# Produção
npm start

# Desenvolvimento (com hot reload)
npm run dev
```

- Aguarde logs: `Servidor rodando na porta: 3000` e `MongoDB Conectado`.

### 5. Verificar Conexões

- MongoDB: `mongodb://localhost:27019/fullstack`
- MySQL: Host `localhost:3307`, DB `loja_de_carros`, User `root`, PW `root`

## 🧪 Testando com Thunder Client

Instale Thunder Client no VS Code. Base URL: `http://localhost:3000/api`

### Endpoints Disponíveis

#### 👥 Usuários (/users)

| Método | Endpoint     | Descrição             |
| ------ | ------------ | --------------------- |
| GET    | `/users`     | Listar todos          |
| GET    | `/users/:id` | Buscar por ID         |
| POST   | `/users`     | Criar (com validação) |
| PUT    | `/users/:id` | Atualizar             |
| DELETE | `/users/:id` | Deletar               |

**Exemplo POST /users:**

```
Body (JSON):
{
  "name": "João Silva",
  "email": "joao@email.com",
  "age": 30
}
```

#### 🚗 Carros (/cars)

| Método | Endpoint    | Descrição             |
| ------ | ----------- | --------------------- |
| GET    | `/cars`     | Listar todos          |
| GET    | `/cars/:id` | Buscar por ID         |
| POST   | `/cars`     | Criar (com validação) |
| PUT    | `/cars/:id` | Atualizar             |
| DELETE | `/cars/:id` | Deletar               |

**Exemplo POST /cars:**

```
Body (JSON):
{
  "model": "Civic",
  "brand": "Honda",
  "year": 2023,
  "price": 120000,
  "color": "Prata"
}
```

### Como Testar Sequencialmente no Thunder Client:

1. **New Collection** > Nome: `Fullstack API Tests`.
2. **POST /api/users** (criar usuário, salve ID da response).
3. **GET /api/users** (listar).
4. **POST /api/cars** (criar carro).
5. **GET /api/cars** (listar).
6. **DELETE /api/cars/{{id-carro}}** (use variáveis do Thunder Client).

## 🔧 Troubleshooting

- **Porta ocupada?** Mude `PORT` em `server.js`.
- **DB não conecta?** Verifique `docker ps`, pare containers: `docker-compose down`.
- **Validação falha?** Verifique schemas em middlewares/validateUser.js e validateCar.js.
- **Logs:** Middleware logger intercepta todas as requests.

## 📂 Estrutura do Projeto

```
src/
├── app.js          # Config Express
├── config/         # Conexões DB
├── controllers/    # Lógica de negócio
├── middlewares/    # Validações e logger
├── models/         # Schemas Mongoose/Sequelize
├── repositories/   # Acesso DB
└── routes/         # Rotas API
server.js           # Entry point
docker-compose.yml  # Serviços DB
```

## 📝 Scripts NPM

- `npm start` → Produção
- `npm run dev` → Desenvolvimento
- `npm install` → Deps

Projeto pronto para rodar! Qualquer dúvida, verifique logs do terminal.
