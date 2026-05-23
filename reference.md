# Easy Window - Project Manager

## Overview

A local HTML-based project manager for organizing AI agent workspaces with folder paths and GitHub repo links.

## File Structure

```
easy window/
├── index.html
├── reference.md
├── start-server.bat        — Double-click to launch PHP dev server on port 5000
├── start-server.ps1        — PowerShell version of the server launcher
├── src/
│   ├── api/
│   │   └── push.php            — PHP endpoint: executes real git commands server-side
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── app.js          — init, global state, coordinator
│   │   ├── storage.js      — localStorage CRUD (load/save)
│   │   ├── agents.js       — agent definitions (default + custom + repos)
│   │   ├── projects.js     — project CRUD (create/read/update/delete)
│   │   ├── filewatch.js    — file selection state management
│   │   ├── repoPush.js     — real git push via PHP API (executePush)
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
2. Your browser opens to `http://localhost:5000/`
3. The app loads with full push functionality
4. Press Ctrl+C in the terminal to stop the server

## Architecture

### Separation of Concerns

| File | Responsibility |
|------|----------------|
| `index.html` | Minimal shell — structure only, loads CSS + JS |
| `styles.css` | All visual styling |
| `storage.js` | Read/write `localStorage`, persistence layer |
| `agents.js` | Agent definitions (ChatGPT, Claude, custom), repo link CRUD |
| `projects.js` | Project data operations (create, read, update, delete) |
| `filewatch.js` | File selection state management (in-memory) |
| `repoPush.js` | Real git push — calls PHP API via fetch, renders terminal output |
| `push.php` | PHP endpoint — executes git init/add/commit/push on server |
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

When the button is clicked, `executePush()` in `repoPush.js` calls the PHP API endpoint `src/api/push.php` via `fetch()` to execute real git commands on the server. The agent box expands inline with:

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

The app must be accessed via a local web server so that `fetch()` can call the PHP backend. Run `start-server.bat` (or `start-server.ps1`) to start PHP's built-in server on `http://localhost:5000/`, then open that URL in your browser. The PHP endpoint:

1. Receives `agentFolder`, `fileName`, `repoLink` via POST
2. Checks if `.git` exists in the agent folder — if missing, runs `git init` + `git branch -M main`
3. Checks if remote `origin` is configured — if missing, runs `git remote add origin`
4. Runs `git add <fileName>`, then `git commit`, then `git push -u origin main`
5. Returns JSON with per-step exit codes, output, and overall success/failure

All git commands execute inside the agent folder on the server. No fake previews — success is real.

**Protocol check:** `executePush()` detects `file://` protocol and shows an error message directing the user to run `start-server.bat` and access via `http://localhost:5000/` instead.

**Git user auto-config:** If `git config user.name` or `git config user.email` are not set (globally or locally), the PHP endpoint sets them to defaults (`Easy Window User` / `user@easy-window.local`) so commits never fail due to missing identity.

#### Auto Git Setup (PHP Backend, `src/api/push.php`)

- **`git init`** — Only runs if `.git` folder is missing from the agent folder
- **`git branch -M main`** — Renames default branch to `main` (runs after init)
- **`git remote add origin`** — Only runs if `git remote get-url origin` fails (no remote configured)
- **Idempotent**: Repeated pushes do not re-init or re-add the remote

#### Values Passed to PHP API

| Value | Source | Example |
|-------|--------|---------|
| `agentFolder` | `agent.folderPath` | `D:/Projects/MyApp/chatgpt` |
| `fileName` | `fileWatchState[].fileName` | `claude-to-gpt.md` |
| `repoLink` | `agent.repoLink` | `https://github.com/user/repo.git` |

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
src/
├── api/
│   └── push.php         — PHP endpoint that executes real git commands
├── css/
│   └── styles.css
├── js/
│   ├── repoPush.js      — executePush() calls PHP API, renders terminal output
│   └── ...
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

## Fixes Applied

### Async Folder Picker Bug

`openFolderPicker()` sets the input value inside a Promise `.then()` or a DOM `change` event listener — both are async. The old code checked the value _immediately_ after calling the picker, before the value was set. **Fix:** pass a callback that runs after the picker returns, saving the path to form state and locking the input.

### Recursive deleteProject Bug

UI `deleteProject()` was calling itself recursively instead of calling `projects.js deleteProject()`. **Fix:** renamed UI handler to `handleDeleteProject()` which calls `window.deleteProject()` from `projects.js`.

## Archive

### Previous Create Project Flow (checkbox-based, replaced)

- Agent selection used checkboxes for each available agent
- Per-agent config appeared when checkbox was toggled
- No main project folder concept
- Agent paths were not auto-filled from a parent folder
- No auto-fill logic existed
