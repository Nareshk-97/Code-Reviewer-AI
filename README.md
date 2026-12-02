<div align="center">

# 🤖 CODE REVIEWER AI

### Instant, structured code reviews — static analysis and Gemini AI in one workflow.

<p>
  <img alt="React" src="https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img alt="Flask" src="https://img.shields.io/badge/Flask-3.1-000000?style=for-the-badge&logo=flask&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img alt="Google Gemini" src="https://img.shields.io/badge/Google%20Gemini-AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" />
</p>

<p>
  <a href="https://github.com/Nareshk-97/Code-Reviewer-AI"><img alt="GitHub repository" src="https://img.shields.io/badge/GitHub-Code--Reviewer--AI-181717?style=flat-square&logo=github" /></a>
  <img alt="Languages detected" src="https://img.shields.io/badge/languages%20detected-15-2ea44f?style=flat-square" />
  <img alt="Auth" src="https://img.shields.io/badge/auth-JWT%20%2B%20bcrypt-blue?style=flat-square" />
</p>

<p>
  <a href="#-project-overview">Overview</a> ·
  <a href="#-core-capabilities">Capabilities</a> ·
  <a href="#-system-architecture">Architecture</a> ·
  <a href="#-installation--configuration">Installation</a> ·
  <a href="#-api-reference">API</a> ·
  <a href="#-database-documentation">Database</a> ·
  <a href="#-roadmap">Roadmap</a>
</p>

</div>

---

## 📖 Project Overview

**Code Reviewer AI** is a web application that reviews source code for you. You sign in, paste or upload your code, and within seconds you get a full written review, a quality score out of 10, and a breakdown of syntax, security and complexity findings, all saved to your personal history.

What makes it different from a plain "ask an AI" tool is that it works in two stages. First, a built-in **analysis engine** inspects the code with fixed, repeatable rules. Then **Google Gemini** writes the detailed review using those findings as context. If the AI service is unavailable, the app still returns a rule-based review instead of failing.

### At a glance

| | |
| :-- | :-- |
| **Type** | Full-stack web application (React single-page app + Flask REST API) |
| **Input** | Code typed, pasted or uploaded as a file (up to 100,000 characters) |
| **Output** | Markdown review, overall score and five sub-scores, analysis details |
| **Languages detected** | Python, Java, JavaScript, TypeScript, C, C++, C#, Go, Rust, PHP, Kotlin, Swift, HTML, CSS, SQL |
| **AI** | Google Gemini with automatic failover across three models |
| **Accounts** | Email and password, bcrypt hashing, JWT sessions |
| **Storage** | MySQL, with a private review history for each user |

### How it works in three steps

1. **Submit.** Log in and add code in the Monaco editor.
2. **Analyze.** The engine detects the language and checks syntax, security and complexity; the scorer turns the results into a score.
3. **Review.** Gemini writes the narrative review and an optimized version; the result is shown and saved to your history.

---

## 📌 Executive Overview

**Code Reviewer AI** is a full-stack web platform that gives developers a structured, repeatable code review on demand. A user signs in, pastes or uploads source code into a Monaco-based editor, and receives a complete review: a Markdown report from Google Gemini, quantitative quality scores, and a breakdown of syntax, security and complexity findings.

### Why it exists

Manual review is slow, inconsistent, and often unavailable to students, solo developers and small teams. Pure LLM feedback, on the other hand, can be unfocused and hard to compare between runs. Code Reviewer AI combines both approaches:

| Problem | How the platform addresses it |
| :-- | :-- |
| Reviews are inconsistent between reviewers | A deterministic local engine always computes the same statistics, security flags, complexity estimates and scores for the same input |
| LLM output is unstructured | The AI prompt enforces a fixed section order (Summary, Errors, Bugs, Improvements, Optimized Code, and more) |
| LLM output ignores hard facts | The local engine's findings are injected into the prompt so Gemini reviews with that context |
| AI services fail or time out | Three Gemini models are tried in sequence, then a local fallback reviewer produces a review so the user is never left empty-handed |
| Past feedback is lost | Every review is saved per user and can be searched, revisited and deleted |

### How AI assists the reviewer

1. A **local review engine** detects the language, checks syntax, gathers code statistics, scans for security anti-patterns and estimates complexity.
2. A **scoring module** converts those findings into a weighted score out of 10.
3. All of this context plus the source code is sent to **Gemini**, which writes the narrative review, suggests an optimized version and predicts program output.
4. The UI renders the review as formatted Markdown with syntax-highlighted code blocks next to the score breakdown.

---

## ✨ Core Capabilities

### Implemented

| Feature | What it does | Practical benefit |
| :-- | :-- | :-- |
| **User registration & login** | Email/password accounts with server-side validation; bcrypt-hashed passwords; JWT sessions (1-hour expiry) | Private, per-user review history |
| **Protected routes** | Backend `token_required` middleware; frontend dashboard redirects to `/login` when no valid session exists | Review and history data is never exposed to anonymous users |
| **Monaco code editor** | VS Code's editor engine with a dark theme and a 15-language selector | Familiar, comfortable code entry |
| **File upload** | Load a local file (`.py`, `.java`, `.js`, `.cpp`, `.c`, `.txt`) directly into the editor | No copy-paste for existing files |
| **Automatic language detection** | Regex-based detector recognizes Python, Java, JavaScript, TypeScript, C, C++, C#, Go, Rust, PHP, Kotlin, Swift, HTML, CSS and SQL; the editor language updates after each review | No need to declare the language up front |
| **Syntax validation** | Python is parsed with the standard `ast` module (reports line and message); other languages receive a bracket-balance check | Catches obvious breakage before AI analysis |
| **Code statistics** | Counts lines, characters, functions, classes, imports, loops, conditions, comments and over-long Python functions | Objective structure metrics |
| **Security heuristics** | Pattern checks for `eval`/`exec`, hardcoded passwords and API keys, SQL built by string concatenation, OS command execution, `shell=True`, `pickle` loads, user-controlled file paths, embedded private keys and enabled debug mode | Early warning of common vulnerabilities |
| **Complexity estimation** | Heuristic time complexity (O(1), O(n), O(n²), O(n³)) from loop nesting, and space complexity (O(1) or O(n)) from collection creation | Quick performance signal |
| **Weighted quality score** | Overall score plus five sub-scores: syntax, security, complexity, structure, maintainability | A single comparable number with transparent components |
| **Gemini review with model failover** | Fixed 12-section Markdown review; ordered fallback across three configured models with a 10-second timeout each | Consistent, resilient AI feedback |
| **Local fallback reviewer** | Generates a rule-based review from the engine's findings when Gemini is unavailable; response flags `ai_available: false` | The product keeps working during AI outages |
| **Review history** | Each completed review is stored in MySQL; list, search by language, delete one, or clear all | Track progress and revisit earlier feedback |
| **Copy & download** | Copy the review to the clipboard or download it as `AI_Review.txt` | Easy sharing and reporting |
| **Rate limiting** | 5 requests per minute per IP on `/register`, `/login` and `/review` | Protects credentials and AI quota |
| **Request guards** | 2 MB request cap and a 100,000-character code limit | Prevents oversized payload abuse |

### Planned

Nothing in this category is implemented yet. Proposed ideas are listed under [Future Enhancements](#-future-enhancements).

---

## 🧰 Technology Stack

| Layer | Technology | Purpose |
| :-- | :-- | :-- |
| **Frontend** | React 19, Vite 8, React Router 7, Axios | Single-page UI, routing, API calls |
| | Monaco Editor (`@monaco-editor/react`) | In-browser code editor |
| | `react-markdown`, `remark-gfm`, `react-syntax-highlighter` | Rendering the AI review with highlighted code |
| | `react-icons`, `@fontsource/poppins`, custom CSS | Icons, typography, styling |
| **Backend** | Python, Flask 3.1, Flask-CORS, Flask-Limiter | REST API, CORS policy, rate limiting |
| | PyJWT, bcrypt | Token auth and password hashing |
| | python-dotenv, Gunicorn | Configuration and production WSGI server |
| **Database** | MySQL (`mysql-connector-python`) | Users and review history |
| **AI Integration** | Google Gemini via the `google-genai` SDK | Narrative review, optimized code, output prediction |
| **Tools** | ESLint 10, npm, pip, Git/GitHub | Linting and dependency management |
| | `vercel.json` | SPA routing configuration for Vercel hosting |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    U([👤 User]) --> FE["React + Vite SPA<br/>Monaco Editor"]
    FE -- "HTTPS / JSON + Bearer JWT" --> API["Flask REST API"]

    subgraph BE["Backend"]
        API --> MW["Rate limiter · JWT middleware"]
        MW --> ENG["Local Review Engine<br/>language · syntax · stats<br/>security · complexity"]
        ENG --> SC["Review Scorer"]
        SC --> AI["Gemini client<br/>3-model failover"]
        AI -. "all models fail" .-> FB["Local fallback reviewer"]
    end

    AI -- "prompt" --> G[("Google Gemini API")]
    G -- "Markdown review" --> AI

    API <--> DB[("MySQL<br/>users · review_history")]

    AI --> RES["Response: review + score + analysis"]
    FB --> RES
    RES --> FE
    FE --> U
```

**How it fits together.** The React SPA talks to a stateless Flask API over JSON, authenticating each protected call with a JWT bearer token. The `/review` endpoint runs the local engine first, so every response carries deterministic analysis regardless of AI availability. The engine's output and the computed score are embedded in a structured prompt for Gemini. If every configured Gemini model fails or times out, the backend synthesizes a review locally. The frontend then persists the result through `/history`, which stores it in MySQL scoped to the authenticated user.

---

## 📁 Repository Structure

```text
Code-Reviewer-AI/
├── backend/
│   ├── app.py                      # Flask app: CORS, 2 MB limit, error handlers, blueprints
│   ├── config.py                   # Loads environment variables via python-dotenv
│   ├── database.py                 # MySQL connection factory
│   ├── ai/
│   │   └── gemini.py               # Gemini client, model failover, 10 s timeout
│   ├── routes/
│   │   ├── auth.py                 # POST /register, POST /login, GET /profile
│   │   ├── review.py               # POST /review (engine → score → Gemini/fallback)
│   │   └── history.py              # GET/POST/DELETE /history
│   ├── review_engine/
│   │   ├── engine.py               # Orchestrates all analyzers
│   │   ├── language_detector.py    # Regex language detection (15 languages)
│   │   ├── syntax_checker.py       # Python ast check; bracket balance for others
│   │   ├── code_analyzer.py        # Line, function, class, import, loop, comment stats
│   │   ├── security_checker.py     # Security anti-pattern detection
│   │   ├── complexity_analyzer.py  # Time and space complexity heuristics
│   │   └── fallback_reviewer.py    # Local review used when Gemini is unavailable
│   ├── scoring/
│   │   └── review_scorer.py        # Weighted 0–10 score and sub-scores
│   └── utils/
│       ├── auth_middleware.py      # @token_required JWT decorator
│       └── rate_limiter.py         # Flask-Limiter instance (in-memory storage)
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── vercel.json                 # SPA rewrite to index.html
│   ├── eslint.config.js
│   ├── public/                     # favicon.svg, icons.svg
│   └── src/
│       ├── main.jsx                # App bootstrap
│       ├── App.jsx                 # Routes: /, /login, /register, /dashboard
│       ├── pages/                  # Login, Register, Dashboard
│       ├── components/             # EditorPanel (Monaco), Navbar, ReviewPanel
│       ├── services/               # api.js, reviewService.js, historyService.js
│       ├── styles/                 # Per-page and per-component CSS
│       └── assets/                 # hero.png, react.svg, vite.svg
├── code_reviewer_ai.sql            # MySQL dump (users table)
├── requirements.txt                # Python dependencies (pinned)
└── .gitignore
```

---

## 🔄 Application Workflow

```mermaid
sequenceDiagram
    actor User
    participant FE as React Frontend
    participant API as Flask API
    participant ENG as Review Engine
    participant AI as Gemini
    participant DB as MySQL

    User->>FE: Sign in (POST /login)
    FE-->>User: JWT stored in browser localStorage
    FE->>API: GET /profile (Bearer token)
    User->>FE: Paste code or upload a file, click Review
    FE->>API: POST /review { code }
    API->>ENG: Detect language, syntax, stats, security, complexity
    ENG-->>API: Analysis + weighted score
    API->>AI: Structured prompt (analysis + score + source)
    alt Gemini responds
        AI-->>API: Markdown review
    else All models fail
        API->>API: Generate local fallback review
    end
    API-->>FE: review, score, analysis, ai_available
    FE->>API: POST /history (language, code, review, score)
    API->>DB: INSERT INTO review_history
    FE-->>User: Rendered review, score breakdown, updated history
```

1. **Authenticate.** The user registers or logs in; the returned JWT is kept in `localStorage` and sent as `Authorization: Bearer <token>`.
2. **Submit code.** The dashboard accepts typed, pasted or uploaded code.
3. **Validate.** The API checks content type, JSON shape, string type, non-empty content and the 100,000-character cap.
4. **Analyze locally.** The engine detects the language and produces syntax, statistics, security and complexity results; the scorer derives the score.
5. **Review with AI.** Gemini receives the analysis and source in a fixed-format prompt, with failover across three models.
6. **Degrade gracefully.** On total AI failure, the local fallback reviewer builds the review and `ai_available` is `false`.
7. **Display and persist.** The frontend updates the editor language, renders the Markdown review and scores, then saves the review to history.

---

## 🚀 Installation & Configuration

### Prerequisites

| Requirement | Notes |
| :-- | :-- |
| Python 3.10+ | Recommended for the backend (the repository does not pin a Python version) |
| Node.js 20.19+ (or 22.12+) and npm | Required by Vite 8 and the frontend toolchain |
| MySQL 8 | Local or remote instance |
| Gemini API key | Create one in [Google AI Studio](https://aistudio.google.com/) |
| Git | To clone the repository |

### 1. Clone the repository

```powershell
git clone https://github.com/Nareshk-97/Code-Reviewer-AI.git
cd Code-Reviewer-AI
```

### 2. Database setup

The bundled dump creates the `users` table but does not create the database itself. The `review_history` table used by the history feature is **not** included in the dump; create it with the DDL in [Database Documentation](#-database-documentation).

```powershell
mysql -u root -p -e "CREATE DATABASE code_reviewer_ai CHARACTER SET utf8mb4;"
Get-Content .\code_reviewer_ai.sql | mysql -u root -p code_reviewer_ai
```

Then run the `review_history` DDL from the [Database Documentation](#-database-documentation) section against the same database.

### 3. Backend setup

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

> If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once and retry.

Create `backend\.env` from the template in the next section, then start the API:

```powershell
cd backend
python app.py
```

The API listens on `http://localhost:5000` (override with `PORT`). Open it in a browser to see the health message.

### 4. Frontend setup

In a second terminal:

```powershell
cd frontend
npm install
```

Create `frontend\.env`:

```env
VITE_API_URL=http://localhost:5000
```

```powershell
npm run dev
```

Open the URL printed by Vite (typically `http://localhost:5173`).

### 5. Run the complete application

| Terminal | Directory | Command |
| :-- | :-- | :-- |
| 1 | `backend` | `python app.py` |
| 2 | `frontend` | `npm run dev` |

Register an account at `/register`, log in, and submit code from the dashboard.

---

## 🔐 Environment Configuration

### Backend: `backend/.env.example`

```env
# --- MySQL ---
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=code_reviewer_ai

# --- Authentication ---
# Use a long random value. Generate one with:
#   python -c "import secrets; print(secrets.token_hex(32))"
JWT_SECRET_KEY=replace_with_a_long_random_secret

# --- Google Gemini ---
GEMINI_API_KEY=your_gemini_api_key

# --- CORS ---
# Exact origin of the frontend (no trailing slash)
FRONTEND_URL=http://localhost:5173

# --- Optional ---
# PORT=5000
```

### Frontend: `frontend/.env.example`

```env
VITE_API_URL=http://localhost:5000
```

### Configuring your own credentials

1. Copy each `.env.example` to `.env` in the same folder.
2. Fill in your MySQL credentials, a freshly generated `JWT_SECRET_KEY` and your own Gemini key.
3. Never commit `.env`; it is already listed in `.gitignore`.
4. `FRONTEND_URL` must match the browser origin exactly, otherwise CORS will block requests.
5. Without `JWT_SECRET_KEY`, login and protected routes return a configuration error; without `GEMINI_API_KEY`, reviews automatically use the local fallback reviewer.

> `VITE_*` variables are embedded in the browser bundle. Put only public values (such as the API URL) in the frontend `.env`.

---

## 📡 API Reference

All responses are JSON. Endpoints marked 🔒 require `Authorization: Bearer <token>`.

### Endpoints

| Method | Endpoint | Auth | Rate limit | Purpose |
| :-- | :-- | :--: | :--: | :-- |
| `GET` | `/` | – | – | Health check |
| `POST` | `/register` | – | 5/min | Create an account |
| `POST` | `/login` | – | 5/min | Authenticate and receive a JWT |
| `GET` | `/profile` | 🔒 | – | Return the authenticated user |
| `POST` | `/review` | 🔒 | 5/min | Analyze and review submitted code |
| `GET` | `/history` | 🔒 | – | List the user's saved reviews |
| `POST` | `/history` | 🔒 | – | Save a review |
| `DELETE` | `/history/<id>` | 🔒 | – | Delete one saved review |
| `DELETE` | `/history` | 🔒 | – | Delete all of the user's reviews |

### Request and response details

<details>
<summary><b>POST /register</b></summary>

**Body**

```json
{ "username": "jane", "email": "jane@example.com", "password": "min8chars" }
```

Validation: all fields are strings and required; username ≤ 100 characters; email ≤ 150 characters and well-formed (stored lowercase); password 8 characters minimum and 72 bytes maximum.

**Success `201`**

```json
{ "success": true, "message": "User registered successfully." }
```

**Errors:** `400` validation failure · `409` email already exists · `429` rate limit · `500` database or server error.
</details>

<details>
<summary><b>POST /login</b></summary>

**Body**

```json
{ "email": "jane@example.com", "password": "min8chars" }
```

**Success `200`**

```json
{ "success": true, "message": "Login successful.", "token": "<jwt>" }
```

The token is HS256-signed, expires after 1 hour, and carries `user_id`, `username` and `email`.

**Errors:** `400` validation failure · `401` invalid email or password · `429` rate limit · `500` database or authentication configuration error.
</details>

<details>
<summary><b>GET /profile</b> 🔒</summary>

**Success `200`**

```json
{
  "success": true,
  "message": "Welcome jane",
  "user": { "user_id": 1, "username": "jane", "email": "jane@example.com" }
}
```

**Errors:** `401` missing, malformed, invalid or expired token.
</details>

<details>
<summary><b>POST /review</b> 🔒</summary>

**Body**

```json
{ "code": "def add(a, b):\n    return a + b" }
```

Validation: `code` must be a non-empty string of at most 100,000 characters.

**Success `200`**

```json
{
  "success": true,
  "review": "# Programming Language\n...",
  "ai_available": true,
  "score": {
    "overall_score": 10.0,
    "syntax_score": 10,
    "security_score": 10,
    "complexity_score": 10,
    "structure_score": 10,
    "maintainability_score": 10
  },
  "analysis": {
    "language": "Python",
    "syntax": { "valid": true, "error": null },
    "code_statistics": {
      "lines": 2, "characters": 31, "functions": 1, "classes": 0, "imports": 0,
      "loops": 0, "conditions": 0, "comments": 0, "long_functions": 0
    },
    "security": { "risk_count": 0, "risks": [] },
    "complexity": {
      "time_complexity": "O(1)", "space_complexity": "O(1)",
      "loops": 0, "nested_loops": 0
    }
  }
}
```

`ai_available` is `false` when the local fallback reviewer produced the review. The sample reflects the real scorer output for that two-line snippet.

**Errors:** `400` bad content type, invalid JSON or empty/non-string code · `401` token problems · `413` code too large or request over 2 MB · `429` rate limit · `500` analysis or review generation failure.
</details>

<details>
<summary><b>GET /history</b> 🔒</summary>

**Success `200`**

```json
{
  "success": true,
  "history": [
    {
      "id": 12, "language": "python", "code": "...", "review": "...",
      "overall_score": 10.0, "syntax_score": 10, "security_score": 10,
      "complexity_score": 10, "structure_score": 10, "maintainability_score": 10,
      "created_at": "..."
    }
  ]
}
```

Results are filtered to the authenticated user and sorted newest first.

**Errors:** `401` token problems · `500` database error.
</details>

<details>
<summary><b>POST /history</b> 🔒</summary>

**Body**

```json
{
  "language": "python",
  "code": "...",
  "review": "...",
  "score": { "overall_score": 10.0, "syntax_score": 10, "security_score": 10,
             "complexity_score": 10, "structure_score": 10, "maintainability_score": 10 }
}
```

`language`, `code` and `review` are required; a missing or non-object `score` is stored as empty values.

**Success `201`**

```json
{ "success": true, "message": "Review saved successfully.", "history_id": 12 }
```

**Errors:** `400` missing field · `401` token problems · `500` database error.
</details>

<details>
<summary><b>DELETE /history/&lt;id&gt;</b> and <b>DELETE /history</b> 🔒</summary>

**Success `200`**

```json
{ "success": true, "message": "Review deleted successfully." }
```

```json
{ "success": true, "message": "Review history cleared successfully.", "deleted_count": 3 }
```

Deletes are scoped to the authenticated user. **Errors:** `404` review not found (single delete) · `401` token problems · `500` database error.
</details>

### Error format

Every error uses the same envelope. Unhandled `400`, `404`, `405`, `413`, `429` and `500` conditions are intercepted by global handlers so internal details are not leaked.

```json
{ "success": false, "message": "Human-readable description." }
```

---

## 🗄️ Database Documentation

The database is MySQL 8 (`utf8mb4`). The application uses two tables.

> **Important:** `code_reviewer_ai.sql` currently defines only `users`. The `review_history` table is queried by `backend/routes/history.py`, but its definition is not in the dump. The column list below comes from the backend's `INSERT` and `SELECT` statements; the **data types, nullability and foreign key are inferred** and should be replaced with an export from your actual database.

### Schema

**`users`** (from `code_reviewer_ai.sql`)

| Column | Type | Constraints |
| :-- | :-- | :-- |
| `id` | `int` | **Primary key**, auto-increment |
| `username` | `varchar(100)` | NOT NULL |
| `email` | `varchar(150)` | NOT NULL, **unique** |
| `password` | `varchar(255)` | NOT NULL (bcrypt hash) |
| `created_at` | `timestamp` | NULL, default `CURRENT_TIMESTAMP` |

**`review_history`** (columns used by the backend; types inferred)

| Column | Suggested type | Notes |
| :-- | :-- | :-- |
| `id` | `INT AUTO_INCREMENT` | Primary key; returned as `history_id` |
| `user_id` | `INT NOT NULL` | Foreign key → `users.id` |
| `language` | `VARCHAR(50)` | Detected language, lowercase |
| `code` | `LONGTEXT` | Submitted source |
| `review` | `LONGTEXT` | Markdown review |
| `overall_score` | `DECIMAL(3,1)` | Weighted score |
| `syntax_score`, `security_score`, `complexity_score`, `structure_score`, `maintainability_score` | `INT` | Sub-scores |
| `created_at` | `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | Used for ordering |

<details>
<summary><b>DDL to create <code>review_history</code></b> (derived from the backend queries)</summary>

```sql
CREATE TABLE review_history (
  id INT NOT NULL AUTO_INCREMENT,
  user_id INT NOT NULL,
  language VARCHAR(50) NOT NULL,
  code LONGTEXT NOT NULL,
  review LONGTEXT NOT NULL,
  overall_score DECIMAL(3,1) NULL,
  syntax_score INT NULL,
  security_score INT NULL,
  complexity_score INT NULL,
  structure_score INT NULL,
  maintainability_score INT NULL,
  created_at TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY idx_review_history_user (user_id),
  CONSTRAINT fk_review_history_user
    FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
</details>

### Entity-relationship diagram

```mermaid
erDiagram
    users ||--o{ review_history : "has many"

    users {
        int id PK
        varchar username
        varchar email UK
        varchar password "bcrypt hash"
        timestamp created_at
    }

    review_history {
        int id PK
        int user_id FK
        varchar language
        longtext code
        longtext review
        decimal overall_score
        int syntax_score
        int security_score
        int complexity_score
        int structure_score
        int maintainability_score
        timestamp created_at
    }
```

**Relationship:** one user owns many reviews. Every history query filters on `user_id`, so users can only read or delete their own records.

---

## 🧭 Product Tour

A walk through the application, screen by screen.

```mermaid
journey
    title A typical session in Code Reviewer AI
    section Get started
      Create an account: 4: User
      Log in: 5: User
    section Review code
      Paste code or upload a file: 5: User
      Click Review: 5: User
      Read the AI review and scores: 5: User
    section Follow up
      Copy or download the review: 4: User
      Search past reviews by language: 4: User
```

| Screen | Route | What you can do |
| :-- | :-- | :-- |
| **Login** | `/` and `/login` | Sign in with email and password; the session token is kept in the browser |
| **Register** | `/register` | Create an account with username, email and a password of at least 8 characters, with a show/hide password toggle |
| **Dashboard: editor** | `/dashboard` | Write or paste code in the Monaco editor, choose from 15 languages, upload a file, or clear the editor |
| **Dashboard: review** | `/dashboard` | Read the Markdown review with highlighted code, view the overall score and five sub-scores, copy the review or download it as `AI_Review.txt` |
| **Dashboard: history** | `/dashboard` | Browse earlier reviews, search them by language, delete one, or clear everything |

> Visitors who are not logged in are redirected from the dashboard to the login page.

---

## 🛡️ Security & Best Practices

### Implemented

| Area | Practice |
| :-- | :-- |
| Password storage | bcrypt hashing with per-password salt; passwords are never stored or returned in plain text |
| Authentication | HS256 JWTs with a 1-hour expiry, verified by a reusable `@token_required` decorator that validates the Bearer format |
| Authorization | History reads and deletes are always filtered by the authenticated `user_id` |
| SQL safety | All database queries use parameterized statements |
| Input validation | Type, length and format checks on registration, login and review payloads; 72-byte bcrypt limit enforced |
| Abuse protection | Per-IP rate limits (5/min) on `/register`, `/login` and `/review` |
| Payload limits | 2 MB request cap and 100,000-character code cap |
| CORS | Origins restricted to the configured `FRONTEND_URL`; methods and headers allow-listed |
| Error hygiene | Uniform JSON errors; global handlers avoid exposing stack traces; login returns one generic message for unknown email or wrong password |
| Secrets management | Credentials and keys come from environment variables; `.env` is git-ignored |
| Fail-safe AI | Timeouts and model failover keep a failing upstream from taking the endpoint down |

---

## 🗺️ Roadmap

### ✅ Completed

- [x] Registration, login and JWT-protected API
- [x] Monaco-based editor with file upload
- [x] 15-language detection
- [x] Local engine: syntax, statistics, security and complexity analysis
- [x] Weighted scoring with five sub-scores
- [x] Gemini review with three-model failover
- [x] Local fallback reviewer
- [x] Persistent, searchable per-user review history
- [x] Copy and download of reviews
- [x] Rate limiting and payload limits

---

## 🌐 Deployment Blueprint

> **Status:** no live deployment is published for this project yet. This blueprint describes how the repository's existing configuration (`vercel.json`, `gunicorn`, the `PORT` variable) maps onto a three-tier hosting setup.

### Topology

```mermaid
flowchart LR
    B([🌍 Browser]) -->|"static assets"| F["Frontend host<br/>Vite build output<br/>(vercel.json SPA rewrite)"]
    B -->|"HTTPS API calls"| A["Backend host<br/>gunicorn app:app"]
    A --> D[("MySQL 8")]
    A --> G["Google Gemini API"]
```

### Component matrix

| Tier | What the repository provides | Build / start command | Variables to set |
| :-- | :-- | :-- | :-- |
| **Frontend** | Vite app; `vercel.json` rewrites every route to `index.html` so deep links like `/dashboard` work | Build: `npm run build` (run in `frontend/`) | `VITE_API_URL` = public URL of the backend |
| **Backend** | Flask app; `gunicorn` pinned in `requirements.txt`; `app.py` reads `PORT` | Start (run in `backend/`): `gunicorn app:app --bind 0.0.0.0:$PORT` | `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET_KEY`, `GEMINI_API_KEY`, `FRONTEND_URL` |
| **Database** | `code_reviewer_ai.sql` (users) plus the `review_history` DDL in this README | Import both before first start | Credentials supplied to the backend variables above |

The repository does not include a Dockerfile, Procfile or CI workflow, so provider-specific setup is up to you.

### Pre-launch checklist

- [ ] Database created; `users` and `review_history` tables exist
- [ ] `JWT_SECRET_KEY` is a newly generated, long random value (never reuse the development one)
- [ ] `FRONTEND_URL` exactly matches the deployed frontend origin, with no trailing slash
- [ ] `VITE_API_URL` is set **before** the frontend build, because Vite embeds it at build time
- [ ] The backend is served over HTTPS
- [ ] Backend logs show `Connected to MySQL Database` after a request, and the `/` route returns the health message

> **Note:** rate-limit counters are stored in memory per process, so running several Gunicorn workers gives each worker its own counters.

---

## 💡 Future Enhancements

*Proposed ideas only. None of these are implemented.*

| Enhancement | Description |
| :-- | :-- |
| Multi-language static analysis | Real parsers (for example tree-sitter) per language instead of regex and bracket heuristics |
| Advanced quality analysis | Cyclomatic complexity, duplication detection, dead-code and dependency checks |
| Improved AI feedback | Line-anchored comments and inline suggestions in the editor |
| Optimization recommendations | Side-by-side diff of original and optimized code |
| GitHub integration | Review pull requests and post comments through GitHub Actions or a GitHub App |
| Test suggestions | AI-generated unit-test scaffolds for reviewed code |
| Export options | PDF or Markdown export of full review reports |
| Analytics | Score trends over time from review history |

---

## 👤 Author & Contact

**Kille Naresh**

[![GitHub](https://img.shields.io/badge/GitHub-Nareshk--97-181717?style=flat-square&logo=github)](https://github.com/Nareshk-97)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nareshkille-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/nareshkille/)

---

## 📄 License

Copyright © 2026 Kille Naresh. All rights reserved.

All rights to this software, including its source code and associated materials, are reserved by the author. No permission is granted to use, copy, modify, distribute, or reproduce this software without prior written permission.

---

<div align="center">

**Code Reviewer AI** · Built by [Kille Naresh](https://github.com/Nareshk-97)

</div>
