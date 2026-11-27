# 🤖 Project Jarvis: Local-First Autonomous Desktop Assistant

Jarvis is a highly secure, 100% offline, locally hosted AI assistant designed to manage your operating system, organize your files, and orchestrate external AI models via web-session harvesting. 

Built from scratch in Python, Jarvis features a modular tool registry, a 3-tier security sandbox, a background file indexer, and a dual-brain architecture (Router + Local LLM).

---

## 🚀 Key Features

### 🧠 The Brain (Local & Offline)
*   **Ollama Integration:** Runs entirely on local hardware (tested on RTX 3050) using `qwen2.5:3b` for zero-latency, cost-free, private inference.
*   **Router + LLM Architecture:** Simple commands (time, date, zipping, file finding) are intercepted by a lightning-fast Regex Router before ever hitting the LLM, saving GPU resources.
*   **Chat vs. Tool Modes:** Separates conversational context (sliding window memory) from strict JSON tool-calling to prevent small models from hallucinating malformed commands.

### 🔒 3-Tier Security & File Management
*   **Zone-Based Security:** 
    *   *Sandbox:* Full control for Jarvis.
    *   *User Zones:* (Downloads, Desktop, custom aliases like `shuri/`) Read-only by default; modifications require explicit user confirmation.
    *   *Protected Zones:* (Windows, System32, `.env`, API keys) Absolutely untouchable.
*   **The Confirmation Gate:** Destructive actions (like deletes or overwrites) are paused. Only a Python-level confirmation loop (not the LLM) can execute them.
*   **Undo & Trash:** Deleted files go to a `jarvis_trash` folder with an undo action log, preventing permanent data loss.
*   **Fuzzy File Finder:** Background SQLite indexer scans 200,000+ files in seconds. Uses `rapidfuzz` to find files even with typos, asking "Is this the one, ma'am?" before opening.

### 🕸️ Advanced Web Integration
*   **Session Harvesting (Playwright):** Uses your existing logged-in browser sessions (via `browser_profile`) to ask external AIs (DeepSeek, ChatGPT, Gemini) for heavy-lifting or real-time knowledge without needing paid API keys.
*   **Live Web Search:** Integrated `ddgs` (DuckDuckGo) for real-time internet queries.

### 💾 Persistent Memory
*   **SQLite Database:** Tracks interactions, task lists, and corrections.
*   **Obsidian Sync:** Automatically mirrors your memories and daily activity logs into Markdown files for a beautiful, visual second brain.

---

## 🏗️ Architecture Flow

text
User Input
   ↓
[ Router ] ──(Regex match)──> Instantly runs: Time, Find File, Zip, Unzip, Web Search
   ↓ (No match)
[ Local LLM (Ollama) ]
   ↓
Is it a chat question? ──(Yes)──> [ Chat Mode ] (Sliding window memory, Persona)
   ↓ (No)
[ Tool Mode (Strict JSON) ]
   ↓
[ Safety Layer ] ──(Checks Zones)──> Requires Confirmation? (Yes/No)
   ↓
Executes Python Function (File Ops, Code, Archive)
