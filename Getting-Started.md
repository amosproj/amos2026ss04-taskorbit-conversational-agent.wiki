<html><head></head><body><h1>Getting Started</h1>
<p>Two ways to run TaskOrbit locally — pick one:</p>

Path | What you need | Best for
-- | -- | --
Docker (recommended) | Docker only | Running the full stack quickly
Local dev | Python + Poetry + Node.js | Active development, running tests


<hr>
<h2>1. Install Docker</h2>
<p>The only hard requirement for the Docker path.</p>
<p><strong>Mac</strong></p>
<pre><code class="language-bash"># Install Docker Desktop from https://docs.docker.com/desktop/install/mac-install/
# Then verify:
docker --version
docker compose version
</code></pre>
<p><strong>Windows</strong></p>
<pre><code class="language-powershell"># Install Docker Desktop from https://docs.docker.com/desktop/install/windows-install/
# Enable WSL2 backend when prompted (recommended).
# Then verify in PowerShell or WSL2 terminal:
docker --version
docker compose version
</code></pre>
<p><strong>Linux (Ubuntu/Debian)</strong></p>
<pre><code class="language-bash">sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker $USER   # allows running docker without sudo
newgrp docker                   # apply group change without logout
docker --version
docker compose version
</code></pre>
<hr>
<h2>2. Clone the repo</h2>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">git clone https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent.git
cd amos2026ss04-taskorbit-conversational-agent
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">git clone https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent.git
cd amos2026ss04-taskorbit-conversational-agent
</code></pre>
<hr>
<h2>3. Start the full stack (Docker — no other installs needed)</h2>
<p>Python, Poetry, Node.js, and PostgreSQL are all handled inside the containers automatically.</p>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">docker compose up --build
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">docker compose up --build
</code></pre>
<p>This starts three containers:</p>
<ul>
<li><strong>PostgreSQL</strong> on port <code>5432</code></li>
<li><strong>Backend</strong> (FastAPI) on port <code>8000</code></li>
<li><strong>Frontend</strong> (Vite) on port <code>5173</code></li>
</ul>
<blockquote>
<p>First run takes a few minutes while Docker pulls base images and installs dependencies. Subsequent runs are much faster.</p>
</blockquote>
<hr>
<h2>4. Run the backend locally (outside Docker)</h2>
<p>Only needed for active backend development.</p>
<h3>Install Python 3.11</h3>
<p><strong>Mac</strong></p>
<pre><code class="language-bash">brew install python@3.11
python3.11 --version
</code></pre>
<p><strong>Windows</strong></p>
<pre><code class="language-powershell"># Download from https://www.python.org/downloads/
# During install — check "Add Python to PATH"
python --version
</code></pre>
<p><strong>Linux (Ubuntu/Debian)</strong></p>
<pre><code class="language-bash">sudo apt update
sudo apt install -y python3.11 python3.11-venv
python3.11 --version
</code></pre>
<h3>Install Poetry</h3>
<p><strong>Mac / Linux</strong></p>
<pre><code class="language-bash">curl -sSL https://install.python-poetry.org | python3 -
export PATH="$HOME/.local/bin:$PATH"   # add to ~/.bashrc or ~/.zshrc to persist
poetry --version
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -
# Then add Poetry to PATH via System Properties → Environment Variables
# Default location: %APPDATA%\Python\Scripts
poetry --version
</code></pre>
<h3>Start the backend</h3>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">cd backend
poetry install
poetry run uvicorn taskorbit.api.main:app --reload --port 8000
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">cd backend
poetry install
poetry run uvicorn taskorbit.api.main:app --reload --port 8000
</code></pre>
<p>Check it's alive:</p>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/health
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">Invoke-WebRequest http://localhost:8000/health
</code></pre>
<hr>
<h2>5. Run the test suite</h2>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">cd backend
poetry run pytest tests/ -v
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">cd backend
poetry run pytest tests/ -v
</code></pre>
<p>Expected output — all tests passing:</p>
<pre><code>tests/test_task_loader.py::test_load_valid_task              PASSED
tests/test_task_loader.py::test_load_missing_file            PASSED
tests/test_task_loader.py::test_load_invalid_json            PASSED
tests/test_engine.py::test_first_turn_returns_first_message  PASSED
tests/test_engine.py::test_session_marked_complete           PASSED
... (16 total)
</code></pre>
<hr>
<h2>6. Try the pipeline endpoint</h2>
<p>The sprint 1 pipeline runs without API keys — it uses a stubbed LLM response.</p>
<p><strong>First call — starts a new session, returns the agent greeting:</strong></p>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json"
  }'
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">Invoke-RestMethod -Method POST http://localhost:8000/pipeline/run `
  -ContentType "application/json" `
  -Body '{"task_path": "tasks/book_appointment.json"}'
</code></pre>
<p>Response:</p>
<pre><code class="language-json">{
  "session_id": "a3f2c1d0-...",
  "reply": "Hi, thanks for calling Mueller Plumbing. How can I help you today?",
  "current_step": 1,
  "is_complete": false
}
</code></pre>
<p><strong>Subsequent calls — continue the conversation:</strong></p>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json",
    "session_id": "a3f2c1d0-...",
    "message": "My name is Ana and I need to book a plumbing appointment"
  }'
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">Invoke-RestMethod -Method POST http://localhost:8000/pipeline/run `
  -ContentType "application/json" `
  -Body '{"task_path": "tasks/book_appointment.json", "session_id": "a3f2c1d0-...", "message": "My name is Ana and I need to book a plumbing appointment"}'
</code></pre>
<hr>
<h2>7. Run the frontend locally (outside Docker)</h2>
<p>Only needed for active frontend development.</p>
<h3>Install Node.js 20+</h3>
<p><strong>Mac</strong></p>
<pre><code class="language-bash">brew install node@20
node --version
</code></pre>
<p><strong>Windows</strong></p>
<pre><code class="language-powershell"># Download from https://nodejs.org/en/download
# LTS version recommended. Installer adds Node to PATH automatically.
node --version
</code></pre>
<p><strong>Linux (Ubuntu/Debian)</strong></p>
<pre><code class="language-bash">curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node --version
</code></pre>
<h3>Start the frontend</h3>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">cd frontend
npm install
npm run dev
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">cd frontend
npm install
npm run dev
</code></pre>
<p>Frontend available at <code>http://localhost:5173</code>.</p>
<hr>
<h2>Environment variables</h2>
<p>Create a <code>backend/.env</code> file. Docker Compose picks this up automatically.</p>
<p><strong>Mac / Linux / Windows WSL2</strong></p>
<pre><code class="language-bash">cp backend/.env.example backend/.env
# then edit backend/.env with your values
</code></pre>
<p><strong>Windows (PowerShell)</strong></p>
<pre><code class="language-powershell">Copy-Item backend\.env.example backend\.env
# then edit backend\.env with your values
</code></pre>
<pre><code class="language-env"># Database
DATABASE_URL=postgresql://taskorbit:taskorbit@localhost:5432/taskorbit

# Sprint 2 — add these when API keys are available
# OPENAI_API_KEY=sk-...
# DEEPGRAM_API_KEY=...
# ELEVENLABS_API_KEY=...
# LIVEKIT_URL=...
# LIVEKIT_API_KEY=...
# LIVEKIT_API_SECRET=...
</code></pre>
<blockquote>
<p>⚠️ <strong>Never commit API keys to the repo.</strong> The <code>.env</code> file is in <code>.gitignore</code>.</p>
</blockquote>
<hr>
<h2>Common issues</h2>
<p><strong>Port 5432 already in use (<code>docker compose up</code> fails)</strong></p>
<p>Mac:</p>
<pre><code class="language-bash">brew services stop postgresql
</code></pre>
<p>Linux:</p>
<pre><code class="language-bash">sudo service postgresql stop
</code></pre>
<p>Windows (PowerShell as Administrator):</p>
<pre><code class="language-powershell">net stop postgresql
</code></pre>
<p><strong><code>poetry: command not found</code> (Mac/Linux)</strong></p>
<pre><code class="language-bash">export PATH="$HOME/.local/bin:$PATH"
</code></pre>
<p>Add this line to <code>~/.bashrc</code> or <code>~/.zshrc</code> to persist across sessions.</p>
<p><strong><code>poetry</code> not recognised (Windows)</strong><br>
Add <code>%APPDATA%\Python\Scripts</code> to your PATH via System Properties → Environment Variables → User variables → Path → Edit.</p>
<p><strong><code>/pipeline/run</code> returns 404 for task file</strong><br>
The <code>task_path</code> is relative to where the backend process runs. Use <code>tasks/book_appointment.json</code> and confirm the file exists under <code>backend/tasks/</code>.</p>
<hr>
<p><em>See also: <a href="https://claude.ai/chat/API-Reference">API Reference</a> · <a href="https://claude.ai/chat/Agent-Task-Example">Agent Task Example</a> · <a href="https://claude.ai/chat/LiveKit-Cloud-Setup">LiveKit Cloud Setup</a></em></p></body></html># Getting Started

Two ways to run TaskOrbit locally — pick one:

| Path | What you need | Best for |
|---|---|---|
| **Docker** (recommended) | Docker only | Running the full stack quickly |
| **Local dev** | Python + Poetry + Node.js | Active development, running tests |

---

## 1. Install Docker

The only hard requirement for the Docker path.

**Mac**
```bash
# Install Docker Desktop from https://docs.docker.com/desktop/install/mac-install/
# Then verify:
docker --version
docker compose version
```

**Windows**
```powershell
# Install Docker Desktop from https://docs.docker.com/desktop/install/windows-install/
# Enable WSL2 backend when prompted (recommended).
# Then verify in PowerShell or WSL2 terminal:
docker --version
docker compose version
```

**Linux (Ubuntu/Debian)**
```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
sudo usermod -aG docker $USER   # allows running docker without sudo
newgrp docker                   # apply group change without logout
docker --version
docker compose version
```

---

## 2. Clone the repo

**Mac / Linux / Windows WSL2**
```bash
git clone https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent.git
cd amos2026ss04-taskorbit-conversational-agent
```

**Windows (PowerShell)**
```powershell
git clone https://github.com/amosproj/amos2026ss04-taskorbit-conversational-agent.git
cd amos2026ss04-taskorbit-conversational-agent
```

---

## 3. Start the full stack (Docker — no other installs needed)

Python, Poetry, Node.js, and PostgreSQL are all handled inside the containers automatically.

**Mac / Linux / Windows WSL2**
```bash
docker compose up --build
```

**Windows (PowerShell)**
```powershell
docker compose up --build
```

This starts three containers:
- **PostgreSQL** on port `5432`
- **Backend** (FastAPI) on port `8000`
- **Frontend** (Vite) on port `5173`

> First run takes a few minutes while Docker pulls base images and installs dependencies. Subsequent runs are much faster.

---

## 4. Run the backend locally (outside Docker)

Only needed for active backend development.

### Install Python 3.11

**Mac**
```bash
brew install python@3.11
python3.11 --version
```

**Windows**
```powershell
# Download from https://www.python.org/downloads/
# During install — check "Add Python to PATH"
python --version
```

**Linux (Ubuntu/Debian)**
```bash
sudo apt update
sudo apt install -y python3.11 python3.11-venv
python3.11 --version
```

### Install Poetry

**Mac / Linux**
```bash
curl -sSL https://install.python-poetry.org | python3 -
export PATH="$HOME/.local/bin:$PATH"   # add to ~/.bashrc or ~/.zshrc to persist
poetry --version
```

**Windows (PowerShell)**
```powershell
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | python -
# Then add Poetry to PATH via System Properties → Environment Variables
# Default location: %APPDATA%\Python\Scripts
poetry --version
```

### Start the backend

**Mac / Linux / Windows WSL2**
```bash
cd backend
poetry install
poetry run uvicorn taskorbit.api.main:app --reload --port 8000
```

**Windows (PowerShell)**
```powershell
cd backend
poetry install
poetry run uvicorn taskorbit.api.main:app --reload --port 8000
```

Check it's alive:

**Mac / Linux / Windows WSL2**
```bash
curl http://localhost:8000/health
```

**Windows (PowerShell)**
```powershell
Invoke-WebRequest http://localhost:8000/health
```

---

## 5. Run the test suite

**Mac / Linux / Windows WSL2**
```bash
cd backend
poetry run pytest tests/ -v
```

**Windows (PowerShell)**
```powershell
cd backend
poetry run pytest tests/ -v
```

Expected output — all tests passing:
```
tests/test_task_loader.py::test_load_valid_task              PASSED
tests/test_task_loader.py::test_load_missing_file            PASSED
tests/test_task_loader.py::test_load_invalid_json            PASSED
tests/test_engine.py::test_first_turn_returns_first_message  PASSED
tests/test_engine.py::test_session_marked_complete           PASSED
... (16 total)
```

---

## 6. Try the pipeline endpoint

The sprint 1 pipeline runs without API keys — it uses a stubbed LLM response.

**First call — starts a new session, returns the agent greeting:**

**Mac / Linux / Windows WSL2**
```bash
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json"
  }'
```

**Windows (PowerShell)**
```powershell
Invoke-RestMethod -Method POST http://localhost:8000/pipeline/run `
  -ContentType "application/json" `
  -Body '{"task_path": "tasks/book_appointment.json"}'
```

Response:
```json
{
  "session_id": "a3f2c1d0-...",
  "reply": "Hi, thanks for calling Mueller Plumbing. How can I help you today?",
  "current_step": 1,
  "is_complete": false
}
```

**Subsequent calls — continue the conversation:**

**Mac / Linux / Windows WSL2**
```bash
curl -X POST http://localhost:8000/pipeline/run \
  -H "Content-Type: application/json" \
  -d '{
    "task_path": "tasks/book_appointment.json",
    "session_id": "a3f2c1d0-...",
    "message": "My name is Ana and I need to book a plumbing appointment"
  }'
```

**Windows (PowerShell)**
```powershell
Invoke-RestMethod -Method POST http://localhost:8000/pipeline/run `
  -ContentType "application/json" `
  -Body '{"task_path": "tasks/book_appointment.json", "session_id": "a3f2c1d0-...", "message": "My name is Ana and I need to book a plumbing appointment"}'
```

---

## 7. Run the frontend locally (outside Docker)

Only needed for active frontend development.

### Install Node.js 20+

**Mac**
```bash
brew install node@20
node --version
```

**Windows**
```powershell
# Download from https://nodejs.org/en/download
# LTS version recommended. Installer adds Node to PATH automatically.
node --version
```

**Linux (Ubuntu/Debian)**
```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node --version
```

### Start the frontend

**Mac / Linux / Windows WSL2**
```bash
cd frontend
npm install
npm run dev
```

**Windows (PowerShell)**
```powershell
cd frontend
npm install
npm run dev
```

Frontend available at `http://localhost:5173`.

---

## Environment variables

Create a `backend/.env` file. Docker Compose picks this up automatically.

**Mac / Linux / Windows WSL2**
```bash
cp backend/.env.example backend/.env
# then edit backend/.env with your values
```

**Windows (PowerShell)**
```powershell
Copy-Item backend\.env.example backend\.env
# then edit backend\.env with your values
```

```env
# Database
DATABASE_URL=postgresql://taskorbit:taskorbit@localhost:5432/taskorbit

# Sprint 2 — add these when API keys are available
# OPENAI_API_KEY=sk-...
# DEEPGRAM_API_KEY=...
# ELEVENLABS_API_KEY=...
# LIVEKIT_URL=...
# LIVEKIT_API_KEY=...
# LIVEKIT_API_SECRET=...
```

> ⚠️ **Never commit API keys to the repo.** The `.env` file is in `.gitignore`.

---

## Common issues

**Port 5432 already in use (`docker compose up` fails)**

Mac:
```bash
brew services stop postgresql
```
Linux:
```bash
sudo service postgresql stop
```
Windows (PowerShell as Administrator):
```powershell
net stop postgresql
```

**`poetry: command not found` (Mac/Linux)**
```bash
export PATH="$HOME/.local/bin:$PATH"
```
Add this line to `~/.bashrc` or `~/.zshrc` to persist across sessions.

**`poetry` not recognised (Windows)**  
Add `%APPDATA%\Python\Scripts` to your PATH via System Properties → Environment Variables → User variables → Path → Edit.

**`/pipeline/run` returns 404 for task file**  
The `task_path` is relative to where the backend process runs. Use `tasks/book_appointment.json` and confirm the file exists under `backend/tasks/`.

---

*See also: [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference) · [[Agent Task Example](https://claude.ai/chat/Agent-Task-Example)](Agent-Task-Example) · [[LiveKit Cloud Setup](https://claude.ai/chat/LiveKit-Cloud-Setup)](LiveKit-Cloud-Setup)*