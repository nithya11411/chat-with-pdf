# It's RAG Javascript App from Error Makes Clever GENAI course

# Chat with your PDF

A small Retrieval-Augmented Generation (RAG) app in JavaScript. Upload a PDF, ask questions about it, and see which parts of the document each answer came from.

## Features

- Upload a text-based PDF (up to 20 MB) by clicking or dragging it in
- Answers are prompted to use only the retrieved text, and to reply "Not in your notes." otherwise
- Each answer shows its source chunks and their match distance
- Embeddings run on the server with a free model, so only the LLM call needs an API key

## Tech stack

| Layer | Choice |
|---|---|
| Runtime | Node.js 22+ (ES modules) |
| Server | Express, Multer (in-memory uploads) |
| PDF parsing | `unpdf` |
| Embeddings | `Xenova/all-MiniLM-L6-v2` via `@huggingface/transformers` (384 dimensions) |
| LLM | `openai/gpt-oss-20b` on Groq |
| Frontend | Plain HTML, CSS and JavaScript |

## How it works

1. **Read:** extract the text from the PDF.
2. **Chunk:** split it into overlapping pieces.

   | Document length | Chunk size | Overlap |
   |---|---|---|
   | Under 3,000 characters | 100 | 20 |
   | 3,000 characters or more | 1,000 | 200 |

3. **Embed:** turn each chunk into a vector and keep it in memory.
4. **Retrieve:** embed the question and rank chunks by cosine distance.
5. **Generate:** send the top 2 chunks and the question to the LLM.

## Getting started

### Prerequisites

- Node.js 22 or later
- A free [Groq API key](https://console.groq.com/keys)

### Installation

```bash
git clone https://github.com/<your-username>/chat-with-pdf.git
cd chat-with-pdf
npm install
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your-groq-api-key
```

### Run

```bash
node --env-file=.env server.js
```

Open http://localhost:3000. The first upload is slower because the embedding model (about 90 MB) has to download.

> `npm start` does not load `.env`. Use it where the environment variables are already set, such as on Render.

## Configuration

| Variable | Required | Default | Description |
|---|---|---|---|
| `GROQ_API_KEY` | Yes | none | Key used for the LLM call |
| `PORT` | No | `3000` | Port the server listens on |

## Project structure

```
.
├── public/
│   └── index.html    # Web UI
├── server.js         # API and RAG pipeline
├── app.js            # Step-by-step CLI version of the pipeline, for learning
├── story.pdf         # Sample document
└── package.json
```

To run the CLI version:

```bash
node --env-file=.env app.js
```

## API

### `POST /api/upload`

Send `multipart/form-data` with the file in the `pdf` field.

```json
{
  "fileId": "9f2c1a7b4e8d0c35",
  "pages": 1,
  "characters": 228,
  "totalChunks": 3,
  "stored": 3,
  "chunks": ["..."]
}
```

`chunks` holds at most the first 50.

### `POST /api/ask`

```json
{ "fileId": "9f2c1a7b4e8d0c35", "question": "What does Meena want to become?" }
```

Response:

```json
{
  "question": "What does Meena want to become?",
  "answer": "Meena wants to become an astronaut.",
  "error": false,
  "found": [{ "text": "...", "distance": 0.42 }]
}
```

`found` lists up to 3 closest chunks. Only the first 2 are sent to the LLM. If the LLM call fails, `error` is `true`.

## Deployment (Render)

Create a **Web Service** from this repository with these settings:

| Setting | Value |
|---|---|
| Language | Node |
| Build command | `npm install` |
| Start command | `npm start` |
| Environment variable | `GROQ_API_KEY` |

On the free plan, the service sleeps after a period of inactivity, so the next request is slow.

## Known limitations

- **Storage is in memory.** Processed PDFs are lost on restart, and only 20 are kept at a time.
- **No authentication or rate limiting.** Anyone with a deployed link can use up your Groq quota.
- **No OCR.** Scanned or image-only PDFs have no text to search.
- **No conversation memory.** Each question is answered on its own, so follow-ups like "and his daughter?" may fail.
- **Oversized files are not handled cleanly.** A file over 20 MB triggers a server error instead of a friendly message.
- **Privacy:** the retrieved excerpts and your question are sent to Groq. Avoid uploading confidential documents.

## Possible improvements

- Return a JSON error for upload limit violations
- Validate the `question` input and add rate limiting
- Store vectors in a vector database
- Split chunks on sentence or paragraph boundaries
- Add tests for chunking, retrieval and the API routes

## Acknowledgements

Built by following the **Error Makes Clever** student guide, "Chat with your PDF".
