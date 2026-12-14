# Writing Chat

A personal AI writing workspace for projects that outlast a single conversation.

I built this while writing a fantasy serial. I didn't want to re-explain the
characters, the rules of the world, or where the last chapter ended every time
I opened a new chat. Writing Chat keeps that information in an editable
`HANDOFF.md` file and includes it automatically with each request.

## What it does

- Chat with an OpenAI model using your own API key.
- Keep a handoff, drafts, and chat history in your browser.
- Import, edit, and download Markdown documents.
- Ask the assistant to create or update a document. You review the proposed
  write before it replaces anything.
- Attach a PDF to a chat message without adding the PDF to your workspace.
- Export and restore your workspace as a JSON backup.

## Run locally

You'll need Node.js 24 and an OpenAI API key with API billing set up. The app
has no npm dependencies.

Create a `.env` file in the project root:

```dotenv
OPENAI_API_KEY=your_api_key_here
OPENAI_MODEL=gpt-5-mini
APP_PASSWORD=your_unique_app_password_here
```

Start the server:

```bash
node --env-file=.env server.mjs
```

Open `http://127.0.0.1:3000` and sign in as `writer` using `APP_PASSWORD`.

## Deploy on Render

Create a **Web Service** connected to this repo. Use `npm install` as the build
command, `npm start` as the start command, and `/healthz` as the health check
path. Set `OPENAI_API_KEY`, `OPENAI_MODEL`, and `APP_PASSWORD` in the service's
environment settings. Never commit your `.env` file.

## Where your writing lives

The workspace is saved in your browser, not in a hosted database. It does not
sync across devices, and clearing site data can erase it. Use **Back up
workspace** to keep a copy or move your work to another browser.

Your prompt, handoff, recent chat messages, and any selected attachments are
sent to OpenAI to generate a reply. The API key stays on the server. This is a
single-user app, not a hosted service with separate accounts.
