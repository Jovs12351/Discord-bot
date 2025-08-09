# Configuration

This bot requires a Discord bot token and the target GitHub repository. It optionally supports a GitHub token to increase API rate limits.

## Variables

- `DISCORD_BOT_TOKEN` (required)
  - Your Discord bot token from the Discord Developer Portal
  - Used to authenticate the client via `bot.run(DISCORD_BOT_TOKEN)`

- `GITHUB_OWNER` (required)
  - GitHub username or organization that owns the repository

- `GITHUB_REPO` (required)
  - Repository name to watch releases for

- `GITHUB_TOKEN` (optional but recommended)
  - Personal access token (classic or fine-grained) with public repo read access
  - Increases rate limits and helps avoid 403 errors
  - IMPORTANT: In the current code, `GITHUB_TOKEN` must exist (set it to `None` if you do not have a token) to avoid a `NameError`.

## Providing Configuration

### Option A: Inline constants (current code)
Edit `app.py` and set the values near the top of the file:

```python
DISCORD_BOT_TOKEN = "YOUR_DISCORD_BOT_TOKEN"
GITHUB_OWNER = "your-org-or-user"
GITHUB_REPO = "your-repo"
GITHUB_TOKEN = None  # or "ghp_..." if available
```

### Option B: Environment variables (recommended)
You can adapt `app.py` to read from the environment for safer secret handling:

```python
import os

DISCORD_BOT_TOKEN = os.getenv("DISCORD_BOT_TOKEN")
GITHUB_OWNER = os.getenv("GITHUB_OWNER")
GITHUB_REPO = os.getenv("GITHUB_REPO")
GITHUB_TOKEN = os.getenv("GITHUB_TOKEN")  # may be None
```

Then export variables before running:

```bash
export DISCORD_BOT_TOKEN=... \
       GITHUB_OWNER=... \
       GITHUB_REPO=... \
       GITHUB_TOKEN=...
python app.py
```

## Permissions and Intents
- The bot uses `discord.Intents.default()`. If you expand functionality (e.g., reading message content), configure intents accordingly in both code and the Discord Developer Portal.

## Rate Limiting
- Without a token, the GitHub API is heavily rate-limited. Provide `GITHUB_TOKEN` for reliability in production.