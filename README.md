# Node.js Server Examples

A simple Node.js HTTP server that returns JSON responses.

## Requirements

- Node.js

## Running the Server

Start the server with:

```bash
node server.js
```

By default, the server listens on port `3000`:

```text
http://localhost:3000
```

You can override the port with the `PORT` environment variable:

```bash
PORT=4310 node server.js
```

## Routes

### `GET /`

Returns a JSON greeting:

```json
{
  "message": "Hello from Node.js!"
}
```

### Unknown routes

Returns a JSON 404 response:

```json
{
  "error": "Not found"
}
```

## Project Files

- `server.js` - The Node.js HTTP server implementation.
