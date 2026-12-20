# Books API (Express)

Task 02 for UpStartInterns. A REST API with GET, POST, PUT and DELETE over one resource: books.

## How to run
Requires Node.js 18 or newer.

```
npm install
npm start
```

The server starts at http://localhost:3000. Set `PORT` to use another port.

## Endpoints

| Method | Path | What it does | Success | Errors |
|--------|------|--------------|---------|--------|
| GET | /books | List all books | 200 | |
| GET | /books/:id | Get one book | 200 | 404 |
| POST | /books | Create a book | 201 | 400 |
| PUT | /books/:id | Replace a book | 200 | 400, 404 |
| DELETE | /books/:id | Delete a book | 204 | 404 |

A book looks like `{ "id": 1, "title": "...", "author": "...", "year": 1999 }`.
`title` and `author` are required. `year` is optional and must be a whole number.

## Try it with curl

```
curl http://localhost:3000/books
curl http://localhost:3000/books/1
curl -X POST http://localhost:3000/books -H "Content-Type: application/json" -d '{"title":"Refactoring","author":"Martin Fowler","year":1999}'
curl -X PUT http://localhost:3000/books/1 -H "Content-Type: application/json" -d '{"title":"The Pragmatic Programmer","author":"Andrew Hunt","year":2019}'
curl -X DELETE http://localhost:3000/books/1
curl http://localhost:3000/books/999
```

The last command returns `404` with `{"error":"Book not found"}`.

## Decisions
- **In-memory storage:** books live in an array, so there is no database to set up. Data resets when the server restarts.
- **Status codes:** 201 for created, 204 for deleted, 400 for bad input, 404 for a missing book or unknown route.
- **JSON errors:** every error, including malformed JSON, returns a JSON body like `{"error":"..."}`.
- **PUT replaces the whole book:** `title` and `author` must be sent every time.
