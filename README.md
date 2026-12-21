# Team Messaging Application

**Domain:** Mobile Development | **Difficulty:** Intermediate

Build **Team Messaging Application** to build a multi-screen team messaging mobile app retrieving conversation and message data from a free public API with loading, empty, and error states.

---

## Project Overview

Teams need a simple way to exchange updates and coordinate their daily work. Build a multi-screen **Team Messaging Application** with conversation-list and conversation-detail navigation and message data retrieved from a free public API.

For the full specification, requirements, and allowed technology stacks, see **[REQUIREMENTS.md](./REQUIREMENTS.md)**.

---

## Repository Structure

```text
├── app/                       # Workspace for app deliverables
├── .github/workflows/         # Automated pre-flight deliverable & secret checks
├── REQUIREMENTS.md            # Mandatory functional & technical requirements
├── SUBMISSION.md              # Deliverables checklist, documentation & reflection template
├── setup.md                   # Tag @setup.md in your AI coding tool to load project context
├── AGENTS.md / CLAUDE.md      # Guided assistant rules & readiness check instructions
├── .env.example               # Environment variable template (do not commit .env)
└── .gitignore                 # Excludes dependencies, local secrets, and build artifacts
```

---

## Step-by-Step Implementation Guide

### 1. Fork and Clone the Repository
Create your own **public** copy of this repository on GitHub, then clone it to your machine:

```bash
git clone <your-forked-repo-url>
cd <your-repo-folder>
```

### 2. Open in Your Development Environment
Open the cloned project folder in your preferred editor or terminal:
- **VS Code / Antigravity / Cursor:** `code .` (or open the folder via **File > Open Folder**)
- **Claude Code:** Navigate to the project root in your terminal and run `claude`

### 3. Configure Environment Variables
Copy the example environment file before running or building:

```bash
cp .env.example .env
```
> Keep `.env` local—it is listed in `.gitignore` and must never be committed to GitHub.

### 4. Initialize the Guided Engineering Assistant
No manual agent setup is required. Open your AI coding chat (Antigravity, VS Code Copilot, Claude Code, or Cursor), tag **`@setup.md`** (or `#file:setup.md`), and send:

> *"Let's start building this project."*

The assistant will load the project context, ask whether you want React Native + Expo or Flutter from [REQUIREMENTS.md](./REQUIREMENTS.md), and guide you step-by-step without dumping complete solutions.

### 5. Build by Milestones
1. **Project Initialization & Navigation:** Initialize React Native + Expo or Flutter in `app/` and configure list-to-detail navigation.
2. **Public API Integration:** Configure `.env` from `.env.example` and write request/response mapping for conversations and messages.
3. **Conversation List Screen:** Display 5+ conversations (title, participant, latest message preview) with loading, empty, and error states.
4. **Conversation Detail Screen:** Render messages (sender name, text, timestamp) for the selected conversation.
5. **Documentation & Reflection:** Complete **Part 1 (Student Documentation)** and **Part 2 (Project Reflection)** in [SUBMISSION.md](./SUBMISSION.md). *(Part 2 must be written in your own words.)*

### 6. Run Pre-Submission Checks & Submit
1. Ask your coding assistant to **"check readiness"** or **"run pre-flight check"** to generate `SUBMISSION_CHECKLIST.md` with file-level verification.
2. Verify that `.env`, `node_modules/`, virtual environments, and build outputs are not staged for commit.
3. Commit and push your work to your **public** GitHub repository:
   ```bash
   git add .
   git commit -m "Complete Team Messaging Application"
   git push origin main
   ```
4. Submit your public GitHub repository URL on the YAXORA platform.
