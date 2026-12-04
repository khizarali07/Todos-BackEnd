# Todos List API

This repository contains the backend for the Todos List project. The React frontend is maintained separately in the Todos-FrontEnd repository.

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

The server currently reads its MongoDB connection string from the source file. Move it to a server environment variable and rotate the existing credential before running or deploying this API. The create, complete, and delete routes do not currently send responses, so those operations can leave clients waiting. Tasks are identified by task text or date rather than a unique ID. Treat this as a learning project; full API behavior has not been verified against a database.

## Local setup

Install the dependencies in this folder, configure a private MongoDB connection string in the backend, then start the server with npm start. The server listens on port 3000 by default. The frontend is a separate repository and must be configured to use the backend URL.

## Deployment

A free personal demo can use a serverless or small Node.js host with MongoDB Atlas Free. Fix the response handling and move secrets to environment variables before deploying. Free services can have usage limits and cold starts.
