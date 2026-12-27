# Bookstore API

REST API for books and their authors, protected by an API key.

I built it in 2020 for the Cloud-Based Web Applications module at CCT College Dublin.

## Technologies

- Node.js and Express 4
- MongoDB, with aggregation pipelines that join books and authors

## Run it

You need Node.js and a MongoDB database.

```bash
git clone https://github.com/allancampos/bookstore-api.git
cd bookstore-api
npm install
MONGO_URI="mongodb://localhost:27017" npm start
```

The API runs at <http://localhost:3000> and uses a database called `book-store`. Set `PORT` to use another port.

Every endpoint needs a key. Add one to the `users` collection:

```js
db.users.insertOne({ key: "my-key" })
```

Then send it in the `x-api-key` header:

```bash
curl http://localhost:3000/books -H "x-api-key: my-key"
```

Without a valid key, the reply is `401`.

## Endpoints

| Method and path | Purpose |
| --- | --- |
| `GET /books` | List all books |
| `GET /books/:id` | Find a book |
| `GET /books/populated` | List the books with their author's details |
| `POST /books` | Add a book, with `name` and `author` (the author's id) |
| `GET /authors` | List all authors |
| `GET /authors/:id` | Find an author |
| `GET /authors/populated` | List the authors with their books |
| `POST /authors` | Add an author, with `name` |

## Structure

```text
index.js       routes, API key check and server
controllers/   read the request and send the reply
models/        collections and aggregation pipelines
db.js          MongoDB queries
static/        a small test page
```

## Known limits

- The test page does not send an API key, so its lists stay empty.
- Keys are stored as plain text.
- There are no automated tests.
