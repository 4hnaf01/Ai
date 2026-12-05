# Ahnaf's Personal Profile + AI Chatbox

This project adds a floating, responsive AI chatbox to the existing profile website.

## Important: the chatbox needs a backend

The HTML/CSS/JavaScript frontend cannot safely call the AI API directly. This project uses a small Node.js + Express backend. The API key stays on the server and is never placed in `script.js`.

## Files

- `index.html`, `style.css`, `script.js` — updated website
- `server.js` — secure API endpoint and website server
- `package.json` — backend dependencies
- `.env.example` — environment variable names (do not put a real key in this file before uploading)

Keep your existing `photo.webp` in the same folder as `index.html`.

## Run locally

1. Install a current Node.js LTS version.
2. Open a terminal in this project folder.
3. Run `npm install`.
4. Set `OPENAI_API_KEY` in your terminal/server environment. Do not commit it to GitHub.
   - Windows PowerShell (current terminal only): `$env:OPENAI_API_KEY="your-key"`
   - macOS/Linux (current terminal only): `export OPENAI_API_KEY="your-key"`
5. Optional: set `OPENAI_MODEL` if the model configured for your API account is different from the default in `.env.example`.
6. Run `npm start`.
7. Open `http://localhost:3000`.

An API key and API billing/access are separate from a ChatGPT subscription. Have an eligible adult account owner handle API account setup and billing; do not share the secret key with visitors or put it in public website files.

## Hosting

A static-only host such as GitHub Pages cannot run `server.js`. The frontend and backend must be hosted together on a Node.js-capable host, or the frontend's `/api/chat` request must be configured to point to a separately hosted backend with suitable CORS protection. Add the API key as a private environment variable in the hosting provider's dashboard.

## Privacy and limits

- The chat history is kept in the visitor's page memory and is not saved to a database.
- Messages are sent to the configured AI provider to generate replies.
- The backend requests `store: false`, but this does not mean the hosting provider or API provider has no operational logs.
- The server has a basic in-memory limit of 12 chat requests per IP per minute. This resets when the server restarts and is not a substitute for production abuse protection.
- The assistant is instructed to use only the public profile details listed in `server.js` and not to reveal private information.
