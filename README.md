# To-Do List API

## API documentation (Swagger)

![Swagger UI showing the to-do API endpoints](swagger.png)
![Swagger schemas](swaggerbottom.png)

A small REST API built with [FastAPI](https://fastapi.tiangolo.com/) that manages a to-do list. It supports full CRUD: create, read, update and delete tasks. Tasks are kept in memory, so the list resets to its three starting tasks whenever the server restarts.

## Install and run

From the project folder, one command installs the dependencies and starts the server:

```
python -m pip install -r requirements.txt; python -m fastapi dev main.py
```

When you see `Application startup complete`, the API is live at <http://127.0.0.1:8000>. Interactive docs, where you can try every endpoint, are at <http://127.0.0.1:8000/docs>. Press `Ctrl+C` to stop the server.

Notes:

- Requires Python 3.10 or newer.
- The `;` works in PowerShell, bash and zsh. In Command Prompt, run the two commands separately.
- Replace `main.py` with your file's name if it is different.

## Endpoints

| Method | Path | Description | Success | Errors |
|--------|------|-------------|---------|--------|
| GET | `/tasks` | List all tasks | 200 | none |
| POST | `/tasks` | Create a task. Body: `{"title": "..."}`. The server assigns `id` and sets `done` to `false` | 201 | 400 if `title` is missing or empty |
| PUT | `/tasks/{task_id}` | Update a task's `title` and/or `done`. Body: `{"title": "...", "done": true}` (either field) | 200 | 400 for an empty or invalid body, 404 for an unknown id |
| DELETE | `/tasks/{task_id}` | Delete a task | 204 (empty body) | 404 for an unknown id |

A task looks like this:

```json
{ "id": 1, "title": "Set up GitHub", "done": true }
```

## Example: create a task

Request:

```
curl -i -X POST http://127.0.0.1:8000/tasks -H "Content-Type: application/json" -d '{"title": "Buy milk"}'
```

Output:

```
HTTP/1.1 201 Created
date: Tue, 08 Dec 2026 11:50:01 GMT
server: uvicorn
content-length: 40
content-type: application/json

{"id":4,"title":"Buy milk","done":false}
```

On Windows PowerShell, use `curl.exe` instead of `curl` and escape the quotes in the body:

```
curl.exe -i -X POST http://127.0.0.1:8000/tasks -H "Content-Type: application/json" -d "{\"title\": \"Buy milk\"}"
```
