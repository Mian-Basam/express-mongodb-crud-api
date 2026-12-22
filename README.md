# Express MongoDB CRUD API – Node.js REST API with Mongoose (Create, Read, Update, Delete)

> A clean, beginner-friendly **RESTful CRUD API built with Node.js, Express 5, MongoDB and Mongoose 9**. It includes complete **Create, Read, Update and Delete** endpoints for users, follows the **MVC pattern** (models, controllers, routes, config), enables **CORS** and loads its settings from **environment variables**. It works with **MongoDB Atlas** or a local MongoDB.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-9-880000)
![REST](https://img.shields.io/badge/API-REST-blue)

---

## Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Request Flow Diagram](#request-flow-diagram)
- [Testing with cURL](#testing-with-curl)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

This project is a **template for building REST APIs with Express and MongoDB**. Each layer has one job:

- **Routes** map HTTP verbs and paths to controller functions
- **Controllers** handle requests and responses, plus error status codes
- **Models** define the Mongoose schema and its validation
- **Config** connects to the database

## Screenshots

<img src="screenshots/server-start.png" alt="Starting the Express MongoDB CRUD API and creating a user with curl" width="100%">
<p align="center"><sub>Starting the server and creating a user (<code>201 Created</code>)</sub></p>

<table>
  <tr>
    <td width="50%" align="center"><img src="screenshots/crud-requests.png" alt="GET all users and GET user by id responses" width="100%"><br><sub>List all users and get one by ID</sub></td>
    <td width="50%" align="center"><img src="screenshots/update-delete.png" alt="PUT update, DELETE and duplicate email validation responses" width="100%"><br><sub>Update, delete, and duplicate-email rejection (<code>400</code>)</sub></td>
  </tr>
</table>

> Real requests and responses, captured against a local MongoDB instance.

## Features

- ✅ Full **CRUD** for the `User` resource
- ✅ **Mongoose schema validation** (`name` and `email` are required; `email` must be unique)
- ✅ Automatic `createdAt` / `updatedAt` **timestamps**
- ✅ **CORS** enabled for frontend clients (React, Vue, Angular)
- ✅ JSON body parsing with `express.json()`
- ✅ Settings in `.env` (`MONGO_URI`, `PORT`)
- ✅ Correct HTTP status codes (`201`, `200`, `400`, `404`, `500`)
- ✅ Auto-reload in development with **nodemon**

## Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js 18+ |
| Web framework | Express 5 |
| Database | MongoDB (Atlas or local) |
| ODM | Mongoose 9 |
| Middleware | cors, express.json |
| Config | dotenv |
| Dev tooling | nodemon |

## Quick Start

### Prerequisites

- [Node.js](https://nodejs.org) 18+
- A MongoDB connection string: a free cluster on [MongoDB Atlas](https://www.mongodb.com/atlas) or a local `mongod`

### One-command launcher

```bash
git clone https://github.com/Mian-Basam/express-mongodb-crud-api.git
cd express-mongodb-crud-api
chmod +x run.sh
./run.sh          # first run creates .env from .env.example and asks you to fill it in
# edit .env and set MONGO_URI
./run.sh          # installs dependencies and starts with nodemon
```

| Command | What it does |
| --- | --- |
| `./run.sh` | Check Node and `.env`, install dependencies, start with auto-reload (nodemon) |
| `./run.sh start` | Start with plain `node` (production style) |

### Manual setup

```bash
npm install
cp .env.example .env      # then edit MONGO_URI
npx nodemon Server.js     # or: node Server.js
```

You should see:

```
Server running on port 5000
MongoDB Connected
```

## Environment Variables

| Variable | Required | Example | Description |
| --- | :---: | --- | --- |
| `MONGO_URI` | ✅ | `mongodb+srv://user:pass@cluster0.mongodb.net/crud` | MongoDB connection string |
| `PORT` | ✅ | `5000` | Port the API listens on |

> ⚠️ Never commit your `.env` file. It is listed in `.gitignore`.

## API Reference

Base URL: `http://localhost:5000/api/users`

| Method | Endpoint | Description | Body | Success |
| --- | --- | --- | --- | --- |
| `POST` | `/api/users` | Create a user | `{ "name", "email" }` | `201 Created` |
| `GET` | `/api/users` | List all users | – | `200 OK` |
| `GET` | `/api/users/:id` | Get one user by ID | – | `200 OK` / `404` |
| `PUT` | `/api/users/:id` | Update a user | `{ "name"?, "email"? }` | `200 OK` |
| `DELETE` | `/api/users/:id` | Delete a user | – | `200 OK` |

### User schema

```js
{
  name:  { type: String, required: true },
  email: { type: String, required: true, unique: true },
  createdAt: Date,  // auto
  updatedAt: Date   // auto
}
```

## Project Structure

```
express-mongodb-crud-api/
├── Server.js                   # Entry point: loads env, connects DB, registers middleware and routes
├── config/
│   └── db.js                   # mongoose.connect(MONGO_URI); exits the process on failure
├── models/
│   └── User.js                 # Mongoose schema + model with timestamps
├── controllers/
│   └── userController.js       # createUser, getUsers, getUser, updateUser, deleteUser
├── routes/
│   └── userRoutes.js           # Express Router: maps REST verbs to controllers
├── .env.example                # Template for environment variables
├── .gitignore                  # Ignores node_modules, .env, OS files
├── package.json
└── run.sh                      # One-command launcher
```

## Request Flow Diagram

```mermaid
flowchart LR
    C[Client: Postman / React / cURL] -->|HTTP request| S[Server.js]
    S --> MW1[cors]
    MW1 --> MW2[express.json]
    MW2 --> R[routes/userRoutes.js]
    R -->|POST /| C1[createUser]
    R -->|GET /| C2[getUsers]
    R -->|GET /:id| C3[getUser]
    R -->|PUT /:id| C4[updateUser]
    R -->|DELETE /:id| C5[deleteUser]
    C1 & C2 & C3 & C4 & C5 --> M[models/User.js: Mongoose]
    M <--> DB[(MongoDB Atlas)]
    M --> RES[JSON response + status code]
    RES --> C
```

### Startup Sequence

```mermaid
sequenceDiagram
    participant N as node Server.js
    participant E as dotenv
    participant D as config/db.js
    participant M as MongoDB
    participant X as Express

    N->>E: load .env
    N->>D: connectDB()
    D->>M: mongoose.connect(MONGO_URI)
    alt success
        M-->>D: connected
        D-->>N: "MongoDB Connected"
    else failure
        M-->>D: error
        D-->>N: process.exit(1)
    end
    N->>X: app.use(cors, json, /api/users)
    N->>X: app.listen(PORT)
```

## Testing with cURL

```bash
# Create
curl -X POST http://localhost:5000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com"}'

# Read all
curl http://localhost:5000/api/users

# Read one
curl http://localhost:5000/api/users/<id>

# Update
curl -X PUT http://localhost:5000/api/users/<id> \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Smith"}'

# Delete
curl -X DELETE http://localhost:5000/api/users/<id>
```

## Roadmap

- [ ] Return `404` from update and delete when the user doesn't exist
- [ ] Validate requests (Joi / express-validator)
- [ ] Pagination and filtering on `GET /api/users`
- [ ] JWT authentication
- [ ] Unit and integration tests (Jest + Supertest)

## Author

**Mian Basam**: [GitHub @Mian-Basam](https://github.com/Mian-Basam)

⭐ Star the repo if it helped you build your first REST API!

---

**Keywords:** express mongodb crud api, node js rest api, mongoose crud example, express 5 tutorial, mongodb atlas node js, mern backend, rest api boilerplate, node express mvc, crud operations javascript, backend api starter
