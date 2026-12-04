# Todos List API

This repository contains the backend for the Todos List project. The React frontend is maintained separately in the Todos-FrontEnd repository.

Production API: [Todos backend on Vercel](https://todos-back-end.vercel.app). The frontend is [Todos frontend](https://todos-black-delta.vercel.app).

## Features

- Create tasks with a task name, date, and completion state.
- List all tasks, pending tasks, or completed tasks.
- Mark a task complete and delete a task.

## API routes

| Method | Route | Purpose |
|---|---|---|
| GET | / | Basic service response |
| GET | /tasks | List all tasks |
| GET | /pending | List pending tasks |
| GET | /completing | List completed tasks |
| POST | /task | Create a task |
| POST | /complete | Change a task's completion state |
| POST | /delete | Delete a task by date |

## Stack

Node.js, Express, and MongoDB.

## Current status

The Vercel deployment's root endpoint responds, but full task operations have not been verified against MongoDB. The server currently reads its MongoDB connection string from source; rotate that credential and move the new value to an environment variable. The create, complete, and delete routes do not currently send responses, so those operations can leave clients waiting. Tasks are identified by task text or date rather than a unique ID. Treat this as a learning project.

## Local setup

Install the dependencies in this folder, configure a private MongoDB connection string in the backend, then start the server with npm start. The server listens on port 3000 by default. The frontend is a separate repository and must be configured to use the backend URL.

## Deployment

This API is deployed on Vercel. Fix response handling, move the database credential to a server environment variable, and use unique task IDs before relying on task operations. Free services can have usage limits and cold starts.
