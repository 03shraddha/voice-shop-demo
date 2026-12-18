# Session server

`session-server.mjs` is a Node server that keeps the OpenAI API key off the browser. The [README](../README.md) says why a reader cares.

| Item | Value |
|---|---|
| Port | 3211 |
| Key | `OPENAI_API_KEY`, read from `.env.local` next to the script |
| `POST /session` | Forwards the request body to the OpenAI realtime calls endpoint with the key in an Authorization header, and returns the answer |
| `GET /health` | Returns `ok` and whether the key loaded |
| Any other request | Returns 404 |

The Vite dev server proxies `/session` to port 3211. Without the key, `POST /session` returns a 500 error that says to add it to `.env.local`.

Check that the server runs:

```bash
curl http://localhost:3211/health
```
