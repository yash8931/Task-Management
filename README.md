# Task Management API

A REST API to create, read, update and delete tasks, built with Node.js, Express and MongoDB.

## Run it locally

You need Node.js 18 or newer and MongoDB running on your machine.

```bash
git clone https://github.com/yash8931/Task-Management.git
cd Task-Management
npm install
cp .env.example .env
npm run dev
```

The API runs at `http://localhost:8000`.

| Variable | What it is |
|---|---|
| `PORT` | Port the server listens on (default `8000`) |
| `MONGO_URI` | MongoDB connection string |

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/tasks` | List all tasks |
| `GET` | `/api/tasks/:id` | Get one task |
| `PUT` | `/api/tasks/:id` | Update a task |
| `DELETE` | `/api/tasks/:id` | Delete a task |

## Task fields

| Field | Type | Notes |
|---|---|---|
| `title` | String | Required |
| `description` | String | Optional |
| `status` | String | `pending` (default), `in-progress` or `completed` |
| `createdAt` | Date | Set automatically |

## Example

```bash
curl -X POST http://localhost:8000/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Write the README", "status": "in-progress"}'
```

## Project structure

```
config/        database connection
controllers/   request handlers
models/        Mongoose schema
routes/        API routes
app.js         Express app
server.js      starts the server
```
