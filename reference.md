# Easy Window - Project Manager

## Overview

A local HTML-based project manager for organizing AI agent workspaces with folder paths and GitHub repo links.

## File Structure

```
easy window/
├── index.html
├── reference.md
├── package.json                 — Node.js project config (Express dependency)
├── server/
│   ├── server.js                — Express server: static files + API routes
│   ├── gitExecutor.js           — Git command execution via child_process
│   └── routes/
│       └── push.js              — POST /api/push route handler
├── start-server.bat             — Double-click to launch Node.js server on port 5000
├── start-server.ps1             — PowerShell version of the server launcher
├── src/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── app.js          — init, global state, coordinator
│   │   ├── storage.js      — localStorage CRUD (load/save)
│   │   ├── agents.js       — agent definitions (default + custom + repos)
│   │   ├── projects.js     — project CRUD (create/read/update/delete)
│   │   ├── filewatch.js    — file selection state management
│   │   ├── repoPush.js     — real git push via Node.js API (executePush)
│   │   └── ui.js           — all DOM rendering and user interaction
│   └── data/
│       └── schema-notes.md — data schema documentation
├── chatgpt/
│   └── claude to gpt.md
├── claude/
│   └── gpt to.claude.md
└── projects/               — (future use)
```

## Quick Start

1. Double-click `start-server.bat` (or run `start-server.ps1` in PowerShell)
2. The script runs `npm install` (first time only), then starts the Node.js server
3. Your browser opens to `http://localhost:5000/`
4. The app loads with full push functionality
5. Press Ctrl+C in the terminal to stop the server

## Architecture

### Separation of Concerns

| File | Responsibility |
|------|----------------|
| `index.html` | Minimal shell — structure only, loads CSS + JS |
| `styles.css` | All visual styling |
| `storage.js` | Read/write `localStorage`, persistence layer |
| `agents.js` | Agent definitions (ChatGPT, Claude, custom), repo link CRUD |
| `projects.js` | Project data operations (create, read, update, delete) |
| `filewatch.js` | File selection state management (persisted to localStorage) |
| `repoPush.js` | Real git push — calls Node.js API via fetch, renders terminal output |
| `server.js` | Express server — serves static files + API endpoints |
| `gitExecutor.js` | Executes git commands via Node.js child_process |
| `routes/push.js` | POST /api/push — validates input, calls gitExecutor |
| `ui.js` | DOM rendering, event handlers, folder picker, form state |
| `app.js` | Initializes global `state`, kicks off rendering |

### Data Flow

1. `app.js` loads state from localStorage via `STORAGE.load()`
2. `init()` calls render functions to build the DOM
3. User interactions in `ui.js` call data functions in `agents.js` / `projects.js`
4. Data functions modify `state` and call `STORAGE.save(state)`
5. UI functions re-render affected sections

### Module Loading Order

```
storage.js → agents.js → projects.js → filewatch.js → repoPush.js → ui.js → app.js
```

Each file depends on globals defined in earlier files.

## Pages

### 1. Create Project (Current Flow)

The form follows this exact order:

**Card 1: Project Details**
- Project Name (text input)
- Main Project Folder (text input + Browse button)

**Card 2: Agent Selection**
- Number of Agents dropdown (1–10)
- For each agent slot:
  - Agent name (dropdown: ChatGPT, Claude, custom agents from Agents page)
  - Agent folder path (auto-filled from main folder + agent name slug, e.g. `D:/Projects/MyApp/chatgpt`)
  - Browse button + Lock/Unlock button per agent path
  - Optional GitHub repo link (single input, can be left empty)

**Auto-fill Logic:**
- When main project folder changes, all unlocked agent paths auto-update
- When agent name changes, its path auto-updates to `{mainFolder}/{agentNameSlug}`
- User can manually change any agent path and lock it
- Locked paths are not touched by auto-fill

**Validation:**
- Project name required
- Main folder path required
- Each agent must have a name selected and folder path set
- Repo link is optional — empty allowed

**On Save:** Creates project, navigates to project detail view

### 2. Project Detail

- Project name, agent count, creation date
- Agents displayed **side by side** in individual boxes
- Each box shows:
  - Agent name (color-coded tag)
  - Folder path
  - Repo link (or "None" if empty)
- Delete Project button

### 3. Agent Settings

- Lists default agents (ChatGPT, Claude) and custom agents
- Each agent card has a Repo Links section (add/remove multiple URLs)
- Form to add custom agents with name and folder path

### 4. Edit Project (Inline)

The edit form appears inside the project detail page when the **Edit Project** button is clicked.

**Form Structure (same order as create):**

1. **Project Details card:**
   - Project Name (text input, pre-filled)
   - Main Project Folder (text input + Browse, derived from first agent's `folderPath` by stripping the last path segment)

2. **Agent Configuration card:**
   - For each agent (pre-filled from saved project data):
     - Agent name (dropdown, pre-filled)
     - Agent folder path (text input + Browse + Lock/Unlock, pre-filled, initially unlocked)
     - Optional GitHub repo link (text input, pre-filled)

**Save Behavior:**
- Validates all fields (same rules as create)
- Calls `updateProject(originalName, updatedData)` which finds the project by original name, preserves `createdAt`, and replaces the project object
- Re-renders the nav list (handles name changes)
- Navigates to the updated project detail page

**Cancel Behavior:**
- Clears edit form state
- Re-renders the project detail page with original data (no changes saved)

**Key Differences from Create Form:**
- Uses separate `editFormState` (not `formState`) to avoid interfering with create flow
- Agent count is fixed (matches saved project's agent count)
- Main folder is derived from the first agent's folder path, not stored as a separate field
- Uses `editFormOriginalName` global to track which project is being edited (so save/cancel don't need onclick string escaping for the project name)
- All edit functions have `Edit` in their names (`showEditForm`, `saveEditProject`, `cancelEditProject`, `onEditMainFolderChange`, etc.) to avoid name collisions with create form functions

### 5. Push File to Repo (Fully Dynamic Local Git Workflow)

Inside the Project Detail page, each agent box includes a push section below the existing agent details.

**Layout:**
```
Repo: https://github.com/owner/repo.git
Selected File: filename.md  [Unlock]  (or [Select File] [Lock])
Status: Ready to push
[ Push this file to repo ]
```

- **Repo** — Shows the agent's repo link (or "No repo linked")
- **Selected File** — Shows the selected filename, or "No file selected". The "Select File" button lets the user pick any local file. When a file is selected, Lock/Unlock buttons appear to prevent accidental re-selection.
- **Status** — "Ready to push" (green) when both file and repo exist; otherwise explains what's missing
- **Push button** — Full-width prominent button, enabled only when both conditions are met

#### Push Workflow (click "Push this file to repo")

When the button is clicked, `executePush()` in `repoPush.js` calls the Node.js backend endpoint `/api/push` via `fetch()` to execute real git commands on the server. The agent box expands inline with:

1. **Project Context Bar** — Shows project name, agent name, agent folder path, and current timestamp — all pulled dynamically from project state.

2. **Terminal Output** — A dark terminal-style area showing each git step with real output:
   - `git init` (only if `.git` does not exist)
   - `git branch -M main`
   - `git remote add origin` (only if no remote is set)
   - `git add "<filename>"`
   - `git commit -m "Update <filename> via Easy Window"`
   - `git push -u origin main`
   - Each step shows ✓ (green) on success or ✗ (red) on failure, with real stdout/stderr output beneath.

3. **Final Result** — Real success or failure banner based on the git push result:
   - **Success:** Green banner with "PUSH COMPLETE!", filename, repo URL, and timestamp
   - **Failure:** Red banner with error details

#### How It Works

The app uses a **Node.js + Express** backend that serves static files and provides a `/api/push` endpoint. Run `start-server.bat` to start the server on `http://localhost:5000/`, then open that URL in your browser.

**Backend flow:**

1. Frontend calls `fetch('/api/push', { method: 'POST', body: { agentFolder, fileName, repoLink } })`
2. `server.js` receives the request at `POST /api/push`
3. `routes/push.js` validates input and calls `gitExecutor.executePush()`
4. `gitExecutor.js` normalizes the path separators and uses the EXACT assigned folder path (no `path.resolve()` fallback — that was the bug), auto-creates if missing, then runs git commands via `child_process.execSync()` inside that exact folder
5. Returns JSON with per-step exit codes, output, and overall success/failure

**Git steps executed (inside agent folder):**

| Step | Condition | Command |
|------|-----------|---------|
| Init | `.git` missing | `git init` + `git branch -M main` |
| Remote | no origin set | `git remote add origin <repoLink>` |
| User config | user.name/email unset | `git config user.name "Easy Window User"` |
| Add | always | `git add "<fileName>"` |
| Commit | always | `git commit -m "Update <fileName> via Easy Window"` |
| Push | always | `git push -u origin main` |

**Protocol check:** `executePush()` detects `file://` protocol and shows an error — the app must be served via HTTP for `fetch()` to work.

**Git user auto-config:** If `user.name` or `user.email` are not set, `gitExecutor.js` sets defaults so commits never fail.

#### Values Passed to API

All values come **exclusively** from saved project data — nothing is hardcoded, no test defaults, no fallback URLs.

| Value | Source | Example |
|-------|--------|---------|
| `agentFolder` | `agent.folderPath` | `C:\xampp\htdocs\easy window\School Studio\claude` |
| `fileName` | `fileWatchState[].fileName` | `reference.md` |
| `repoLink` | `agent.repoLink` | `https://github.com/UTPLLC/pandurang-kripa` |

#### File State

- Stored in `fileWatchState` object, **persisted to localStorage** under `ew_fileWatch` key
- Loaded on app init (in `app.js:init()` via `loadFileWatchState()`)
- Saved on every file change or lock toggle via `saveFileWatchState()`
- Each entry has a `locked` field — when true, the file cannot be re-selected
- Lock/Unlock button toggles the locked state without re-selecting the file
- Re-keyed when project name is changed via Edit Project form
- `fileObj` and `handle` are NOT serialized (File API objects are excluded)

#### File Structure

```
easy window/
├── server/
│   ├── server.js         — Express entry point (static + API)
│   ├── gitExecutor.js    — child_process git execution
│   └── routes/
│       └── push.js       — POST /api/push handler
├── src/
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── repoPush.js   — fetch('/api/push'), renders terminal output
│   │   └── ...
```

## Backend Architecture (Node.js + Express)

```
Browser (repoPush.js)          Node.js Server (port 5000)
┌─────────────────────┐        ┌──────────────────────────────┐
│ fetch('/api/push')  │───────>│ server.js                    │
│   POST              │        │   ├── static files (./)      │
│   {                 │        │   └── /api/push              │
│     agentFolder,    │        │       └── routes/push.js     │
│     fileName,       │        │           └── gitExecutor.js │
│     repoLink        │        │               ├── execSync() │
│   }                 │        │               ├── git init   │
│                     │<───────│               ├── git add    │
│ { success, steps }  │        │               ├── git commit │
└─────────────────────┘        │               └── git push   │
                               └──────────────────────────────┘
```

- `server.js` — Express app listening on port 5000. Serves all static files from project root.
- `routes/push.js` — POST `/api/push`. Validates required fields, calls `executePush()`.
- `gitExecutor.js` — Runs git commands via `child_process.execSync()` with 60s timeout.

## Debug / Troubleshooting

### "TypeError: Failed to fetch" — Root Causes

| Cause | Why | Fix |
|-------|-----|-----|
| App opened via `file://` | `fetch()` does not work on `file://` protocol | Run `start-server.bat` and open `http://localhost:5000/` |
| Express server not running | No backend to handle the request | Run `start-server.bat` — it starts the Node.js server |
| Port conflict | Port 5000 already in use | Close other apps on port 5000, or change PORT in `server.js` |
| Wrong fetch URL | Frontend calling wrong path | `repoPush.js` calls `fetch('/api/push')` — must match Express route |
| CORS | Cross-origin request blocked | Not an issue since Express serves both static files and API on same port |

### Checking if `.git` was created

Inside the agent folder (e.g. `School Studio/chatgpt/`), check for a `.git` subdirectory:
```
dir /a .git
```
If it exists, git init ran successfully. If not, the push API was never called successfully.

### Checking if commits reached GitHub

After a successful push, visit your GitHub repo URL in a browser. You should see:
- The committed file listed
- A commit message like "Update filename.md via Easy Window"

### Verifying the backend is running

In a browser, navigate to `http://localhost:5000/`. If the Easy Window app loads, the server is running. To test the API directly:
```
curl -X POST http://localhost:5000/api/push -H "Content-Type: application/json" -d "{\"agentFolder\":\"...\",\"fileName\":\"...\",\"repoLink\":\"...\"}"
```

## Key Design Decisions

- **Auto-fill agent paths**: Agent folder paths derive from main project folder + agent name. This keeps agent files inside the project directory by default.
- **Lock mechanism**: Locked agent paths are excluded from auto-fill. User can Browse to a different location and lock it.
- **Form state**: `formState` object `{ mainFolder: '', slots: [{ agentName, folderPath, repoLink, locked }] }` — persists across agent count changes but not page reloads.
- **Optional repo link**: Single text input per agent, not a list. Empty values are stored as empty strings.
- **Side-by-side layout**: Project detail uses `display: flex; gap: 24px` for horizontal agent boxes.
- **No frameworks**: Vanilla JS with script tags (no modules) to avoid CORS issues on `file://` protocol.
- **All client-side**: No backend, data persisted in `localStorage`.

## Project Data Structure

```json
{
  "name": "My Project",
  "agents": [
    {
      "agentKey": "chatgpt",
      "name": "ChatGPT",
      "folderPath": "D:/Projects/MyApp/chatgpt",
      "repoLink": "https://github.com/user/repo"
    }
  ],
  "createdAt": "2026-05-23T09:00:00.000Z"
}
```

- `agentKey` — lowercased slug of agent name for stable identification
- `folderPath` — the project-specific folder path for this agent
- `repoLink` — optional, empty string if not provided

## Remaining Limitations

- **File selection only stores filename, not full path** — The browser File API does not expose the full file path for security reasons. The filename is matched against files in the agent folder. If the selected file is not in the agent folder, push will fail.
- **GitHub push requires authentication** — The git push command will prompt for credentials unless SSH keys or credential helpers are configured. This is outside the app's control.
- **Single-threaded server** — PHP's built-in server and Node.js `execSync()` are blocking. Only one push at a time.

## Future Improvements

- Store full file paths via the File System Access API (`showDirectoryPicker` + relative path)
- SSH key management UI
- Multi-push (select and push multiple files)
- Push progress streaming via Server-Sent Events
- GitHub token integration for authenticated pushes
- Watch mode — auto-push on file change

## Fixes Applied

### Fake/Test Path Bug — Backend Using Wrong Location Instead of Real Assigned Path

**Symptoms:** Push/init failed because git operations ran in the wrong folder. The backend created `.git` and looked for files in `C:\xampp\htdocs\easy window\claude` instead of the real assigned path like `C:\xampp\htdocs\easy window\School Studio\claude`.

**Root cause (data layer):** `openFolderPicker()` in `ui.js` returned only the folder name (e.g. `claude`) instead of the full absolute path. The browser File APIs (`showDirectoryPicker`, `webkitdirectory`) only expose the directory name, not the full path. This caused `folderPath` in project data to be stored as just `claude`.

**Root cause (backend):** `gitExecutor.js` used `path.resolve(agentFolder)` which prepends the server's current working directory to relative/short names. `path.resolve('claude')` produces `C:\xampp\htdocs\easy window\claude` (relative to server CWD) instead of the intended `C:\xampp\htdocs\easy window\School Studio\claude`. The auto-create then silently created a folder at this wrong location, masking the real problem.

**Fix — Frontend:** `browseAgentPath()` and `browseEditAgentPath()` in `ui.js` now prepend `formState.mainFolder` (or `editFormState.mainFolder`) to the folder name returned by `openFolderPicker()`, ensuring the stored path is always a full absolute path like `C:/xampp/htdocs/easy window/School Studio/claude`.

**Fix — Backend:** Removed `path.resolve()` from `gitExecutor.js`. The backend now uses the EXACT assigned agent folder path from project data as-is, only normalizing path separators with `path.normalize()`. If the folder doesn't exist, it's auto-created at that exact location. If the path is relative/short (from old buggy project data), it stays relative — no silent resolution to a wrong absolute path.

**Execution flow (backend):**
1. Receive `agentFolder` from project data (via `repoPush.js`)
2. Normalize path separators only: `path.normalize(agentFolder)`
3. If folder does not exist: auto-create at that exact path
4. If the selected file does not exist in that folder: fail with the exact path shown
5. Run all git commands (`init`, `remote`, `add`, `commit`, `push`) inside that exact path

**What was NOT happening (false paths):**
| False path | Origin | Why wrong |
|---|---|---|
| `C:\xampp\htdocs\easy window\claude` | `path.resolve('claude')` + server CWD | Not the project's subfolder |
| `claude` (relative) | `openFolderPicker()` returning only folder name | Not absolute, resolves to server CWD |

**What IS now happening:**
| Real path | Origin | Correct? |
|---|---|---|
| `C:\xampp\htdocs\easy window\School Studio\claude` | `formState.mainFolder` + folder name from Browse | Yes — full absolute path |
| `C:\xampp\htdocs\easy window\projects\School Studio\claude` | Manually typed in input | Yes — whatever the user assigned |

**Verification:**
- The `folderPath` stored in project data must be a full absolute path
- The project detail page shows the real `folderPath` for each agent
- The backend log (`[push] Received agentFolder: ...`) shows exactly what was sent
- After push, `.git` should exist at the REAL assigned path, e.g. `C:\xampp\htdocs\easy window\School Studio\claude\.git`

### Async Folder Picker Bug

`openFolderPicker()` sets the input value inside a Promise `.then()` or a DOM `change` event listener — both are async. The old code checked the value _immediately_ after calling the picker, before the value was set. **Fix:** pass a callback that runs after the picker returns, saving the path to form state and locking the input.

### Recursive deleteProject Bug

UI `deleteProject()` was calling itself recursively instead of calling `projects.js deleteProject()`. **Fix:** renamed UI handler to `handleDeleteProject()` which calls `window.deleteProject()` from `projects.js`.

### Missing Node.js Backend (Push Never Executed)

The frontend called `fetch('src/api/push.php')` which required a PHP server that often wasn't running. Even when running, the PHP built-in server was unreliable. **Fix:** replaced with a Node.js + Express backend (`server/server.js`) that:
- Serves static files AND the API on the same port (5000)
- Uses `child_process.execSync()` to execute real git commands
- Frontend calls `fetch('/api/push')` which always resolves correctly
- `start-server.bat` runs `npm install` then `node server/server.js`
- Added `file://` protocol detection with clear error message
- Added git user.name/user.email auto-config in `gitExecutor.js`
- Added file selection lock/unlock and localStorage persistence in `filewatch.js`

## Archive

### Previous Create Project Flow (checkbox-based, replaced)

- Agent selection used checkboxes for each available agent
- Per-agent config appeared when checkbox was toggled
- No main project folder concept
- Agent paths were not auto-filled from a parent folder
- No auto-fill logic existed
