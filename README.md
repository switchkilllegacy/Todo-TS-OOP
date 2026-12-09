# Todo TS OOP

A simple Todo REST API written in **TypeScript** with **Express**, using an object-oriented structure (model class + controller class). Todos are stored **in memory**, so they are lost when the server restarts.

> 📚 This project is a school assignment and is made for learning purposes only.

## Features

- Create, list, update and delete todos
- Controller written as a class (`TodosController`) and model as a class (`Todo`)
- Central error-handling middleware
- Strict TypeScript configuration, compiled to ES modules (`NodeNext`)

## Tech stack

| Part          | Technology            |
| ------------- | --------------------- |
| Language      | TypeScript            |
| Runtime       | Node.js (ES modules)  |
| Web framework | Express 5             |
| Dev tooling   | nodemon               |

## Project structure

```
.
├── package.json
├── tsconfig.json             # rootDir: src, outDir: dist
└── src/
    ├── app.ts                # Express app, middleware, error handler, server start
    ├── controllers/
    │   └── todos.ts          # TodosController (in-memory list of todos)
    ├── models/
    │   └── todo.ts           # Todo class (id, task)
    └── routes/
        └── todos.ts          # Routes for /todos
```

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Compile TypeScript

```bash
npx tsc
```

This compiles `src/` into `dist/`.

### 3. Start the server

```bash
npm start
```

The server runs at <http://localhost:3011> and restarts automatically when files in `dist/` change.

## API endpoints

Base path: `/todos`

| Method | Endpoint      | Description          | Body                    |
| ------ | ------------- | -------------------- | ----------------------- |
| POST   | `/todos`      | Create a new todo    | `{ "task": "..." }`     |
| GET    | `/todos`      | Get all todos        | –                       |
| PATCH  | `/todos/:id`  | Update a todo's task | `{ "task": "..." }`     |
| DELETE | `/todos/:id`  | Delete a todo        | –                       |

The JSON parser accepts the content types `application/json` and `text/plain`.

### Example: create a todo

```http
POST /todos
Content-Type: application/json

{ "task": "Finish the homework" }
```

Response:

```json
{
  "message": "Created new todo",
  "createdTask": { "id": "0.123456789", "task": "Finish the homework" }
}
```

### Errors

If a todo with the given id does not exist, the error handler returns:

```json
{ "message": "Could not find todo with such id" }
```

## Notes

- Data is kept only in memory (no database).
- There is no authentication or input validation beyond the basic request handling.
