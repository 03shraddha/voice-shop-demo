# Agent notes for voice-shop-demo

A fake storefront in React and Vite that you operate by voice, through the OpenAI Realtime API over WebRTC. A small Node server keeps the API key off the browser.

- Setup, commands, file roles: `.github/CONTRIBUTING.md`
- Phrases to say: `docs/voice-commands.md`
- Each voice tool and its parameters: `docs/voice-tools.md`
- The session server: `docs/session-server.md`
- Changes: `docs/changelog.md`

## Rules

- Install with `npm install`, type-check with `npx tsc`, build with `npx vite build`. The repository has no tests. `npm run build` stops at two known `import.meta.env` type errors.
- The OpenAI API key lives in `.env.local`, which git ignores. Never print, commit or send it to the browser.
- Add a voice tool in `src/voice/tools.ts`, and list it in `src/voice/instructions.ts` when the assistant needs to know the rules.
- Keep the products in `src/data/products.ts` in step with the product list in `src/voice/instructions.ts`.
- `realtime-voice-component/` is vendored. Change the app in `src/` first.
- Keep README sentences plain and short. Commands go in CONTRIBUTING.
