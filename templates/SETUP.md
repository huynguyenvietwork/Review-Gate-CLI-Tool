# Setting up Review-Gate on a New Machine (Setup Guide)

This document provides step-by-step instructions to configure and run the automated **Review-Gate** on a new machine.

---

## Step 1: Initialize Directory Structure and Git Exclude
Review-Gate runs locally (opt-in) and is kept out of Git by default to prevent cluttering shared repositories.

1. Run the initialization command from the root of your project directory:
   ```bash
   review-gate init
   ```
2. A `.review-gate/` configuration directory will be created, and it will be added to your project's Git exclusion list at `.git/info/exclude` automatically.

---

## Step 2: Install Runtime Dependencies
Ensure the following tools are available on your system:
1. **Node.js & npm (version >= 18, recommended >= 20)**: Required to package code using `npx repomix`.
2. **shasum** (or `sha256sum`): Used to hash source files (pre-installed on macOS/Linux).

---

## Step 3: Install and Authenticate CLI Agents

Depending on the cross-review mode you choose, install and configure credentials for the corresponding CLI agents:

### 1. Claude CLI (`claude`)
* **Installation**:
  * Using npm: `npm install -g @anthropic-ai/claude-code`
  * Or via Homebrew on macOS: `brew install claude-code`
* **Authentication**:
  * Run the `claude` command in your terminal for the first time, and follow the prompt to authenticate via your Anthropic account in the browser.

### 2. Antigravity CLI (`agy`)
* **Installation**:
  * Install the Google Antigravity CLI (`agy`) as per your organization's internal setup (typically located at `~/.local/bin/agy`).
* **Authentication**:
  * Run the `agy` command in your terminal for the first time, and follow the OAuth instructions to link your Google account.

### 3. Codex CLI (`codex`)
* **Installation**:
  * Install the `codex` CLI according to its provider's guidelines.
* **Authentication**:
  * Configure your OpenAI API key in your shell configuration profile (`.zshrc` / `.bashrc`):
    ```bash
    export OPENAI_API_KEY="sk-..."
    ```

---

## Step 4: Launching the Automated Review Loop

1. Run the kickoff command:
   ```bash
   review-gate kickoff
   ```
2. The terminal will display an interactive menu with three choices:
   * **Option 1**: Claude + Codex
   * **Option 2**: Claude + Antigravity (agy)
   * **Option 3**: Claude + Codex + Antigravity (agy)
   *(Note: Any option requiring a CLI that is not installed on your system will show a `(not installed)` label and will be blocked).*
3. Enter your choice (1-3) and press Enter.
4. The system will run the turn-based debate loop until convergence (`status:converged`) or the maximum rounds limit is reached (`status:maxed`), and output the agreed checklist to `.review-gate/FIX-PLAN.md`.
