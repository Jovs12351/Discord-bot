# Discord GitHub Release Watcher Bot

A minimal Discord bot that periodically checks the latest release of a specified GitHub repository and logs release details.

- **Platform**: Python + `discord.py`
- **Checks**: GitHub Releases API for `tag_name`, `name`, `html_url`, and `body`
- **Schedule**: Background task loop (currently configured to run every minute)

### Features
- **Discord bot lifecycle**: Logs in and starts a scheduled background task on ready
- **GitHub release polling**: Calls the GitHub Releases API and prints release info
- **Optional authentication**: Supports use of a GitHub token to avoid rate limiting

### Project Structure
- `app.py`: Main bot entrypoint and logic
- `docs/API.md`: Public API, events, and task reference
- `docs/CONFIG.md`: Configuration and environment variables

### Quick Start
1) Install dependencies

```bash
python -m venv .venv && source .venv/bin/activate
pip install discord.py requests
```

2) Configure credentials
- Open `app.py` and set the following near the top of the file:
  - `DISCORD_BOT_TOKEN` — your bot token from the Discord Developer Portal
  - `GITHUB_OWNER` — GitHub org/user that owns the repo
  - `GITHUB_REPO` — repository name
  - `GITHUB_TOKEN` — define this name to a string token or `None` to avoid a runtime error and optionally increase GitHub API rate limits

  For example (edit your values):

  ```python
  DISCORD_BOT_TOKEN = "YOUR_DISCORD_BOT_TOKEN"
  GITHUB_OWNER = "your-org-or-user"
  GITHUB_REPO = "your-repo"
  GITHUB_TOKEN = None  # or "ghp_..." if you have a token
  ```

  Note: The current code references `GITHUB_TOKEN` inside a task. Make sure it exists (set it to `None` if you don’t have a token) to prevent a `NameError`.

3) Run the bot

```bash
python app.py
```

You should see a log line similar to:

```
Logged in as <your-bot-name>
New Release: <release-name>
Version: vX.Y.Z
URL: https://github.com/<owner>/<repo>/releases/tag/vX.Y.Z
Description: <release-body>
```

### Usage Notes
- The loop decorator is configured to run every minute. Adjust as needed (e.g., to run hourly).
- By default, the bot prints release information to stdout. You can modify it to post in a Discord channel (see examples in `docs/API.md`).

### Documentation
- API reference: `docs/API.md`
- Configuration: `docs/CONFIG.md`

### Troubleshooting
- **NameError: `GITHUB_TOKEN` is not defined**: Ensure you define `GITHUB_TOKEN` near the top of `app.py` (e.g., `GITHUB_TOKEN = None`).
- **401/403 from GitHub API**: Your token may be missing or lack permissions; try with `GITHUB_TOKEN` set or check rate limits.
- **Bot does not appear online**: Verify the token and bot intents in Discord Developer Portal; ensure your bot is invited to the server.

### Security
- Never commit real tokens to version control. Prefer environment variables or secret managers. If you switch to env vars, update `app.py` to read from `os.getenv()`.

### License
- Add your license details here.