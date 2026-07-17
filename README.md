# Review-Gate CLI Tool

An independent CLI tool that enables setting up an automated **cross-review gate between different AI agents** (Claude, Codex, Antigravity) on any software development project.

## Installation and Setup

### 1. Download the Tool
First, clone the repository to your local machine:
```bash
git clone git@github.com:huynguyenvietwork/Review-Gate-CLI-Tool.git
```

### 2. Global Installation (Symlink)
Navigate to the cloned repository and symlink the `review-gate` executable to your binary path:
```bash
cd Review-Gate-CLI-Tool

# Ensure the file has execution permissions
chmod +x review-gate

# Create a symlink into ~/.local/bin/ (or /usr/local/bin/ depending on your PATH setup)
ln -sf "$(pwd)/review-gate" ~/.local/bin/review-gate
```

*(Note: Make sure that `~/.local/bin` is added to your `$PATH` environment variable in your `.zshrc` or `.bashrc` file)*

### 3. Using with a New Project

#### Option A: Fully Automated Run (Recommended)
With a single command from the project root, the tool will automatically initialize configuration (if not present), scan for all modified files using Git (diff against `main` or uncommitted changes), configure the inclusions, and start the review loop immediately:
```bash
review-gate auto
```

#### Option B: Manual Setup
1. Change directory to your target project folder (e.g., `DemoProject`):
   ```bash
   cd /path/to/your/project
   ```
2. Initialize configuration:
   ```bash
   review-gate init
   ```
   This will generate:
   - A root configuration file `.review-gate.json` where you define scopes, globs, context, and lenses.
   - A local hidden directory `.review-gate/` containing instructions, logs, and protocol.
   - Automatically configure Git to exclude the local folder using `.git/info/exclude`.

3. Customize the `.review-gate.json` configuration file to match your project needs.

4. Start the cross-review loop:
   ```bash
   review-gate kickoff
   ```

## Supported Commands
- `review-gate auto`: Automatically initializes configuration, scans for changed files via Git diff, updates globs, and triggers the kickoff process.
- `review-gate init`: Initializes the tool structure on a new project.
- `review-gate bundle`: Packages the source code to review based on the glob patterns into `bundle.md`.
- `review-gate kickoff`: Performs a preflight readiness check for AI agents and initiates the debate loop.
- `review-gate status`: Checks the current status of the cross-review session (rounds, turn, status).
- `review-gate watch`: Runs in the background, polling for other agents' turns to automatically trigger Claude's turn (`claude-turn`).
- `review-gate claude-turn` / `codex-turn` / `agy-turn`: Forces a review turn for a specific AI agent.
