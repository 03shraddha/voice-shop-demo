# Contributing to voice-shop-demo

This page holds the setup, the commands, how the pieces fit and the order of work. The README says what the demo gives a reader.

## Setup

You need an OpenAI API key with Realtime API access.

**1. Clone and install**
```bash
git clone https://github.com/03shraddha/voice-shop-demo.git
cd voice-shop-demo
npm install
```

**2. Add your key**
```bash
# create .env.local (never committed)
echo "OPENAI_API_KEY=sk-..." > .env.local
```

**3. Start both servers**
```bash
# terminal 1 - session proxy (keeps key off browser)
node session-server.mjs

# terminal 2 - frontend
npm run dev
```

Open `http://localhost:5173` and click the mic button.

## Commands

These are the scripts in `package.json`.

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Vite dev server on port 5173 and proxies `/session` to the session server |
| `npm run server` | Starts the session server, the same as `node session-server.mjs` |
| `npm run build` | Type-checks with `tsc`, then builds the frontend into `dist` |
| `npm run preview` | Serves the built frontend with Vite |

The repository has no test script. At this commit `tsc` reports two errors, `Property 'env' does not exist on type 'ImportMeta'` in `src/pages/CheckoutPage.tsx` and `src/pages/ProductPage.tsx`, so `npm run build` stops before Vite runs. `npx vite build` builds the frontend.

## Tech stack

The tech stack table is in the [README](../README.md).

## How the pieces fit

The README draws the flow from your voice to the UI. The browser opens a WebRTC call to OpenAI. It posts the call setup to `/session`, and the session server adds the API key and forwards the request to OpenAI. The model answers with tool calls. The tools in `src/voice/tools.ts` change the cart, the route or a shipping field, and the ghost cursor moves to the element first.

| Path | Role |
|---|---|
| `session-server.mjs` | Node server on port 3211: `POST /session` forwards to OpenAI, `GET /health` reports whether the key loaded |
| `src/voice/tools.ts` | The seven voice tools |
| `src/voice/instructions.ts` | The assistant instructions: products, rules and the promo code |
| `src/pages/ProductPage.tsx` | Product list, mini cart and the voice controller setup |
| `src/pages/CheckoutPage.tsx` | Shipping form, order summary and the voice controller setup |
| `src/context/CartContext.tsx` | Cart, promo codes and shipping fields |
| `src/data/products.ts` | The four products |
| `realtime-voice-component/` | The voice widget, ghost cursor and transport, vendored with its own Apache 2.0 license |

## Order of work

1. Change the code in `src/`.
2. Run `npx tsc` to type-check, and `npx vite build` to build.
3. Start both servers and say the phrases in [Voice commands](../docs/voice-commands.md).

## Docs

- [Voice commands](../docs/voice-commands.md)
- [Voice tools](../docs/voice-tools.md)
- [Session server](../docs/session-server.md)
- [Changelog](../docs/changelog.md)
