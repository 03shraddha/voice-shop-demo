<h1 align="center">🎙️ Control your screen completely without clicking the mouse</h1>

<p align="center"><b>Shop by talking. No clicking needed.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="The demo storefront with a product list, a shopping cart and a voice button"></p>

<p align="center"><a href="https://github.com/03shraddha/voice-shop-demo"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/voice-shop-demo?logo=github&label=stars"></a> <a href="https://platform.openai.com"><img alt="works with OpenAI" src="https://img.shields.io/badge/works_with-OpenAI-1e1b4b"></a></p>

## Features

This is a fake Amazon storefront where you control everything with your voice. Add items to cart, apply promo codes, fill out shipping fields, navigate pages - all hands-free using OpenAI's Realtime API over WebRTC.

<p align="center">🗣️<br><b>Say it, it happens</b><br>The AI does not just talk back, it <b>acts on the UI</b>.</p>

<p align="center">👻<br><b>Watch it work</b><br>A ghost cursor animates to each element as the AI fills it in.</p>

<p align="center">🧑‍💻<br><b>Hands-free shopping</b><br>It feels like someone else is using your browser for you.</p>

<p align="center">🔑<br><b>Key stays hidden</b><br>A small local server keeps the API key off the browser.</p>

## Tech stack

| Layer | What |
|---|---|
| Frontend | React + Vite + Tailwind |
| Voice transport | WebRTC via `realtime-voice-component` |
| AI model | `gpt-realtime-1.5` (OpenAI Realtime API) |
| VAD | Server-side VAD, threshold 0.65, 600ms silence |
| Session proxy | Node.js (`session-server.mjs`) keeps API key off the browser |
| Routing | React Router v6 |
| State | React Context (cart + shipping) |

```
You speak --> OpenAI Realtime (WebRTC) --> tool call --> React state update --> UI changes
```

## Fit

- Use it when: you want to see a voice assistant operate a web page while you talk.
- Use it when: you want a working example of voice commands that change the state of a React app.
- Look elsewhere when: you want a real store, the storefront is fake and takes no payment.
- Look elsewhere when: you have no OpenAI API key with Realtime API access.

Clone the repository, add your key and start the two servers, the steps are in [CONTRIBUTING](.github/CONTRIBUTING.md). Phrases to try are in [Voice commands](docs/voice-commands.md).

## How it compares

| | [03shraddha/voice-shop-demo](https://github.com/03shraddha/voice-shop-demo) | [cameronking4/openai-realtime-api-nextjs](https://github.com/cameronking4/openai-realtime-api-nextjs) | [mahmoud-emad-dev/voice-commerce-agent](https://github.com/mahmoud-emad-dev/voice-commerce-agent) |
|---|---|---|---|
| Voice model | OpenAI Realtime | OpenAI Realtime | Gemini Live |
| Shopping cart | ✅ | ❌ | ✅ |
| Server | Node | Next.js | FastAPI |

## Security and limits

You need one credential: your OpenAI API key with Realtime API access, kept in a local file that git ignores and sent to OpenAI in a request header only. The session server reads it, and the browser never does.

- ❌ sends your API key to the browser
- ❌ places a real order or takes a payment, the order button only shows a confirmation page
- ❌ updates itself
- ❌ sends telemetry
