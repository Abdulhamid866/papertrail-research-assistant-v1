# Papertrail

A local PDF research assistant: upload one paper, ask questions about it, and get answers drawn from that paper through OpenAI's file search.

![Papertrail start screen](docs/screenshot.png)

## What it does

- Serves one page with a drop zone for a PDF.
- Uploads the file to OpenAI Files and creates a vector store for it, one per upload.
- Waits for the paper to be indexed, then answers questions with the Responses API and the `file_search` tool scoped to that vector store.
- Returns the answer plus the passages the search returned, with the filename.
- The vector store expires a day after it was last used.

The backend is plain Node with the built-in `http` module. No framework, no dependencies. The front end is a single `index.html`.

## Requirements

- Node 20.6 or newer. `npm start` uses `--env-file`; Node 22 is what I run it on.
- An OpenAI API key with access to the Responses API and file search.

## Setup

```
git clone https://github.com/Abdulhamid866/papertrail-research-assistant-v1.git
cd papertrail-research-assistant-v1
cp .env.example .env.local
```

Put your key in `.env.local`:

```
OPENAI_API_KEY=sk-...
```

Then:

```
npm start
```

Open http://localhost:3000, drop in a PDF, wait for the "is ready to discuss" bar, and ask a question.

There are no dependencies, so `npm install` is not needed.

### Getting a key

Create one at https://platform.openai.com/api-keys. A session with a handful of questions costs a fraction of a cent.

## Configuration

| Variable | Default | What it does |
| --- | --- | --- |
| `OPENAI_API_KEY` | none, required | Your OpenAI key |
| `OPENAI_MODEL` | `gpt-6-luna` | Model used to answer questions |
| `PORT` | `3000` | Port the server listens on |

The model is read from one place, so when OpenAI retires one you change the env var instead of the code. `gpt-6-luna` is the cheapest model that supports file search on the Responses API. `gpt-5.4-mini` is a stronger one if answers feel thin, but it needs API credits on the account.

## Limits

- One PDF per session. "Replace" starts a new one.
- About 30 MB per file.
- The index expires a day after last use. After that, upload the paper again.
- Runs locally only. There is no hosted demo.

## What this does not do yet

- **Sources are the retrieved passages, not per-sentence citations.** Under an answer you see up to four chunks that the search returned, with the filename. They are what the answer was built from, but they are not tied to individual sentences, and there are no page or line numbers.
- **Indexing gives up after 30 seconds.** A large paper can still be indexing when the request times out. Small and medium PDFs are fine.
- **No conversation memory.** Each question is answered on its own, so a follow-up like "and the second experiment?" has no context.
- **Nothing is cleaned up.** Uploaded files and vector stores stay on the OpenAI account.
- **No auth and no rate limit.** Do not put this on a public URL as it stands; anyone who finds it can spend your credit.
- **No tests.**

## Layout

```
server.js            the whole backend: upload, indexing, questions
index.html           the page and its JavaScript
backend/app/main.py  empty placeholder from an earlier Python attempt
```

## License

MIT. See LICENSE.
