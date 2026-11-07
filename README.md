# Alias — AI-Assisted Binary Decompiler

**Best Cybersecurity Hack (1Password track), UofTHacks 13**

Upload a Windows (PE) or Linux (ELF) executable and get readable C back. Alias
runs Ghidra's decompiler, filters out library and runtime code so only the
developer's own functions remain, then uses LLMs to turn Ghidra's pseudo-C
into clean, commented C — shown side by side with the original output.

## How it works

```
 binary ──▶ FastAPI ──▶ PyGhidra auto-analysis ──▶ user-function filter ──▶ LLM refactor ──▶ split view
 (upload or            (background job,          (drops libc/STL/CRT,       │
  Chrome extension)     live progress + logs)     thunks, trivial stubs)    ├─ default: LLM4Decompile-9B on Modal GPU
                                                                            └─ Gemini mode: Pro (logic) → Flash (readability)
```

1. **Decompile.** PyGhidra loads the binary and decompiles every function to pseudo-C. Binaries are only analyzed statically and are never executed.
2. **Filter.** Heuristics remove external/thunk functions, known C/C++ runtime and STL symbols, and trivial stubs, so the model spends its budget on code a person actually wrote.
3. **Refactor.** Each function is rewritten by either:
   - **LLM4Decompile-9B** (a model trained on Ghidra output) on a Modal cloud GPU, or
   - **Two-pass Gemini**: Gemini Pro fixes control flow and data structures, then Gemini Flash renames variables and adds comments.
4. **Review.** The UI streams progress and logs, shows raw vs. refactored code in a Monaco split view, can flag malware indicators (keyloggers, backdoors, etc.), and exports the result as a `.c` file.

A **Chrome extension** can intercept downloaded executables and send them straight to Alias for analysis.

## Tech stack

| Layer      | Tools |
|------------|-------|
| Frontend   | Next.js, TypeScript, Tailwind CSS, Monaco Editor |
| Backend    | Python, FastAPI (background jobs), PyGhidra |
| Models     | LLM4Decompile-9B (llama.cpp on Modal GPUs), Gemini Pro + Flash |
| Deployment | Docker Compose (non-root containers, tmpfs scratch space), Caddy |

## Quick start

Requires Python 3.10+, Node 18+, Java 17+, Ghidra 11.x, and a Gemini API key.

```bash
git clone https://github.com/Leo-Zh9/Static_Binary_Decompiler_Framework.git
cd Static_Binary_Decompiler_Framework

# backend
cd server
echo "GEMINI_API_KEY=your-key" > .env
echo "GHIDRA_INSTALL_DIR=/path/to/ghidra" >> .env
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# frontend (new terminal)
cd client && npm install && npm run dev   # http://localhost:3000
```

Or run everything in containers: `docker compose up --build`.

To use the LLM4Decompile path, deploy the model with `modal deploy modal_app.py`
and set `MODAL_ENDPOINT_URL` in `server/.env`. See
[`vertex-llama-server/`](vertex-llama-server/) for an alternative Vertex AI deployment.

## API

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/upload` | POST | Upload a binary; starts a background decompilation job |
| `/api/job/{id}` | GET | Job status, progress, and logs |
| `/api/job/{id}/result` | GET | Raw and refactored code |
| `/api/analyze-malware` | POST | LLM scan of decompiled code for malicious patterns |

## Authors

Built at UofTHacks 13 by Leo Zhang, Sean Zhao, and Lukas Li.
