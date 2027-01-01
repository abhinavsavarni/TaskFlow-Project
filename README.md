# TaskFlow API

The REST API behind [TaskFlow](https://github.com/abhinavsavarni/TaskFlow-Frontend), a Kanban-style task manager.

**Stack:** Node.js, Express 5, MongoDB with Mongoose, JWT, bcryptjs

## Run it locally

You need Node.js and a MongoDB database.

```bash
git clone https://github.com/abhinavsavarni/TaskFlow-Project.git
cd TaskFlow-Project
npm install
```

Create `.env`:

```env
MONGODB_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=a-long-random-string
PORT=5000
```

Always set `JWT_SECRET`: without it the server uses a placeholder that isn't safe to host.

```bash
npm run dev
```

## Endpoints

Everything except register, login and health needs an `Authorization: Bearer <token>` header.

| Method | Path | What it does |
|---|---|---|
| POST | `/api/auth/register` | Create an account and its starter boards |
| POST | `/api/auth/login` | Log in and get a token |
| GET | `/api/auth/me` | Current user |
| GET, POST | `/api/boards` | List or create boards |
| DELETE | `/api/boards/:id` | Delete a board |
| GET, POST | `/api/tasks` | List or create tasks |
| PUT, DELETE | `/api/tasks/:id` | Update or delete a task |
| GET | `/api/health` | Health check |
