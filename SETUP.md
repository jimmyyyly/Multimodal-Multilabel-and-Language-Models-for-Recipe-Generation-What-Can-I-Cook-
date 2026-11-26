# Setup

Each teammate does this once, on their own computer and account. These steps are for a Mac.

## Part 1: Get the repo on your laptop

Open the **Terminal** app and run:

```bash
cd ~/Documents
git clone https://github.com/jimmyyyly/multimodal-multilabel-and-language-models-for-recipe-generation-what-can-i-cook-.git
cd multimodal-multilabel-and-language-models-for-recipe-generation-what-can-i-cook-
```

If Git asks for a password, paste your GitHub personal access token (classic), not your GitHub password.

## Part 2: Install the tools

Run these in Terminal, one at a time.

1. **Claude Code** (needs a Claude Pro, Max, Team, or Enterprise plan):
   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```
   Open a **new** Terminal window, then check it worked:
   ```bash
   claude --version
   ```

2. **uv** (runs the Colab connector):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   Open a new Terminal window again. If that command fails, use `pip install uv` instead.

## Part 3: Connect Claude Code to Colab

1. Open any notebook in Google Colab in your browser (Chrome works best). Pick the runtime you want (e.g., L4 GPU).
2. In Terminal, go into the project folder and start Claude Code:
   ```bash
   cd ~/Documents/multimodal-multilabel-and-language-models-for-recipe-generation-what-can-i-cook-
   claude
   ```
3. The first time, Claude Code logs you in through your browser.
4. It then asks whether to approve the `colab-mcp` server from `.mcp.json`. Choose to approve it.
5. Type `/mcp` inside Claude Code. `colab-mcp` should show a checkmark.
6. Ask Claude to do something in the notebook, e.g.:
   > Connect to my open Colab notebook and add a cell that prints the GPU name with torch.

Keep the Colab tab open while Claude works in it.

## Part 4: Daily workflow

- **Write code with Claude Code on your laptop** in `src/` and `notebooks/`, then commit and push:
  ```bash
  git pull
  git add .
  git commit -m "Describe what you changed"
  git push
  ```
  You can also just tell Claude Code: "commit and push my changes with a clear message."
- **Run training in Colab** on a GPU. In a Colab cell:
  ```python
  from google.colab import drive, userdata
  drive.mount('/content/drive')
  token = userdata.get('GITHUB_TOKEN')
  !git clone https://{token}@github.com/jimmyyyly/multimodal-multilabel-and-language-models-for-recipe-generation-what-can-i-cook-.git
  %cd multimodal-multilabel-and-language-models-for-recipe-generation-what-can-i-cook-
  ```
  `GITHUB_TOKEN` is your classic token saved in Colab's Secrets panel (key icon in the left sidebar).

## Rules

- Never commit datasets, checkpoints, or tokens. Big files go in the shared Google Drive folder.
- One person per notebook. Shared code goes in `src/`.
- Always `git pull` before you start working.

## Troubleshooting

- **`claude: command not found`** — open a new Terminal window. If it still fails, see https://code.claude.com/docs/en/troubleshoot-install.md
- **`colab-mcp` not connecting** — make sure the Colab tab is open, then type `/mcp` and choose reconnect. Restarting Claude Code also helps.
- **Accidentally rejected the server** — run `claude mcp reset-project-choices`, then start `claude` again.
