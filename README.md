# Node.js HTTP Server Practice

A small Node.js project exploring the built-in `http` and `fs` modules without Express.

## What it demonstrates

- Creating an HTTP server with Node.js.
- Reading a text file and rendering its contents in a basic HTML response.
- Accepting a form submission through a POST request.
- Writing submitted form data back to a local text file.
- Redirecting the browser after the form submission.

## Run locally

```bash
npm install
npm start
```

The server listens on port `6009`. Open `http://localhost:6009/`.

## Main files

- `app.js` — creates and starts the HTTP server.
- `routes.js` — handles the home page and form submission.
- `data.txt` — text file read by the home page and overwritten by submissions.

## Routes

| Method | Path | Behaviour |
|---|---|---|
| GET | `/` | Displays the current text and a name form. |
| POST | `/msg` | Reads submitted form data, writes it to `data.txt`, then redirects to `/`. |

## Notes

This is a learning exercise, not a production-ready service. Input parsing and validation are intentionally minimal; the POST handler currently extracts the submitted value directly from the encoded request body.
