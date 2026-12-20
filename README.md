# Exercise Tracker (MERN)

A small MERN application for logging exercises per user. A React client talks to an Express API that stores users and exercises in MongoDB.

## Features

- Create users
- Add an exercise log with user, description, duration in minutes and date
- List all logged exercises in a table
- Edit and delete exercises

## Built with

- Client: React, React Router, Axios, Bootstrap, react-datepicker
- Server: Node.js, Express, Mongoose, cors, body-parser, dotenv, nodemon
- Database: MongoDB

## Project structure

```
backend/
  server.js      Express app and database connection
  models/        User and Exercise schemas
  routes/        /users and /exercises endpoints
client/
  src/components/  list, create and edit forms, navigation bar
```

## Getting started

A MongoDB database is required.

Set `MONGO_URI` in `backend/.env`, then start the API:

```bash
cd backend
npm install
npm start
```

In a second terminal, start the client:

```bash
cd client
npm install
npm start
```

The API uses port 8080 and the client uses http://localhost:3000.

## Environment variables

| Name | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection string |
| `PORT` | API port, 8080 if not set |

`backend/.env` is tracked by Git and contains only a placeholder. Do not commit a real connection string.

## API

| Method | Path | Action |
| --- | --- | --- |
| GET | `/users` | List users |
| POST | `/users/add` | Create a user |
| GET | `/exercises` | List exercises |
| POST | `/exercises/add` | Create an exercise |
| GET | `/exercises/:id` | Get one exercise |
| POST | `/exercises/update/:id` | Update an exercise |
| DELETE | `/exercises/:id` | Delete an exercise |

## Status and limitations

- Learning project from 2020. It uses older library versions and is not actively developed.
- There is no login, so anyone who can reach the API can change all records.
- The client calls `http://localhost:8080` directly. Changing the API port or host requires editing the components.
- The build tooling (`react-scripts`) predates current Node.js releases, so an older Node.js version may be needed.
