# Arpit GPT — Project Report

## Project Overview

Arpit GPT is a lightweight React + Vite chat UI that lets users interact with large language models (the project includes a Gemini client). The app provides chat history persistence in the browser, a sidebar for chat selection, message rendering with rich formatting, and a settings modal to configure API key and model parameters.

## Goals

- Provide a simple, local-first chat interface for experimenting with Gemini/OpenAI-style models.
- Persist chat history in-browser and allow export/import of chats.
- Keep the UI minimal and easy to extend.

## Tech Stack

- Framework: React
- Bundler: Vite
- Styling: CSS + small utility classes
- Important libraries: `@google/generative-ai` (Gemini client), `react-markdown`, `react-syntax-highlighter`, `framer-motion`, `lucide-react`.

## Project Structure (important files)

- `index.html` — App HTML entry (mount point).
- `src/main.jsx` — React bootstrap.
- `src/App.jsx` — Top-level application wiring and state.
- `src/components/Layout.jsx` — Layout wrapper composing sidebar and main area.
- `src/components/Sidebar.jsx` — Chat list, new chat, and settings modal trigger.
- `src/components/ChatArea.jsx` — Main chat UI; sends messages to the model client.
- `src/components/InputZone.jsx` — Text input, send button, and keyboard handling.
- `src/components/MessageBubble.jsx` — Renders messages with Markdown & code highlighting.
- `src/components/SettingsModal.jsx` — Stores API key, model selection, and temperature in localStorage.
- `src/hooks/useChatHistory.js` — Hook to manage and persist chats in localStorage (`arpit_gpt_chats`).
- `src/utils/gemini.js` — Wrapper around `@google/generative-ai` to send messages and receive responses.
- `src/utils/openai.js` — Fetch-based OpenAI client (present but unused by default).

## How the app uses APIs and keys

- API keys and settings are stored in browser `localStorage` (UI exposes these in the settings modal). Notable keys:
  - `openai_api_key`: currently used to store the user's API key (UI label may mention Gemini); consider renaming to `gemini_api_key` to avoid confusion.
  - `gemini_model` and `gemini_temperature`: model selection and temperature.

- `src/utils/gemini.js` constructs Gemini-compatible messages and calls the `@google/generative-ai` client. `src/utils/openai.js` is an alternative REST client that is present but not wired into the UI.

## Setup & Run (development)

1. Install dependencies:

```bash
npm install
```

2. Start dev server:

```bash
npm run dev
```

3. Build for production:

```bash
npm run build
```

4. Preview production build:

```bash
npm run preview
```

Note: The project expects you to provide an API key via the Settings modal in the app UI — there is no .env file by default.

## Architecture & Component Responsibilities

- The top-level `App.jsx` coordinates which chat is active and contains application-level state. `Layout.jsx` splits the UI into the `Sidebar` (chat list and settings) and the main chat area.
- `useChatHistory.js` keeps an array of chat objects in `localStorage` under the key `arpit_gpt_chats` and exposes helpers to add, update, and delete chats.
- When the user sends a message, `ChatArea.jsx` prepares a message list and calls `sendMessageToGemini` from `src/utils/gemini.js`. The Gemini client returns a generated assistant message which is appended to the chat history.

## Design Decisions & Notes

- LocalStorage-first: simplifies running the app without any backend.
- Two client implementations: Gemini-focused (`src/utils/gemini.js`) and a fetch-based OpenAI client (`src/utils/openai.js`) — the OpenAI client is currently unused and can be removed or wired as an alternative provider.
- Storing API keys in browser storage is convenient but not secure for production — for a deployed app, use a server-side proxy and never expose production API keys to the client.

## Known Issues & Limitations

- The settings modal stores the API key under `openai_api_key` which is semantically confusing when using Gemini.
- No robust UI error banner or retry logic for API failures — errors are currently surfaced as assistant messages or console logs.
- No tests or CI configuration provided.

## Future Work / TODOs

- Rename `openai_api_key` to `gemini_api_key` for clarity and update all references.
- Add an option to switch between Gemini and OpenAI clients at runtime.
- Add UI error banners and rate-limit handling with retries.
- Add unit and integration tests for core hooks and API clients.
- Add a server-side proxy option for secure API key handling.

## Contribution & Contact

To contribute: fork the repo, create a feature branch, and submit a pull request. For questions or design discussion, open an issue or contact the author via the repo's issue tracker.

## License

This repository does not include a license file. Add a license (for example MIT) if you intend to make the code public.

---

If you'd like, I can also:

- Rename the `openai_api_key` key to `gemini_api_key` across the codebase.
- Wire `src/utils/openai.js` into the UI as an alternate provider.
- Update the main `README.md` to link to this `PROJECT.md`.

Tell me which follow-up actions you want me to take next.
