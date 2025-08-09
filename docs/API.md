# API Reference

This project exposes a minimal set of public surfaces via `discord.py`:

- `bot`: The Discord client instance
- `on_ready()`: Lifecycle event handler
- `check_latest_release()`: Scheduled background task that polls GitHub

## bot: `discord.Client`
- Created with: `intents = discord.Intents.default(); bot = discord.Client(intents=intents)`
- Use it to register event handlers, access guilds/channels, and send messages.

### Example: Fetch a channel and send a message
```python
CHANNEL_ID = 123456789012345678  # replace with your channel ID

@bot.event
async def on_ready():
    print(f"Logged in as {bot.user.name}")
    channel = bot.get_channel(CHANNEL_ID)
    if channel is not None:
        await channel.send("Bot is online!")
```

## `on_ready()`
Signature: `async def on_ready() -> None`

- Triggered once the bot has successfully connected to Discord.
- Starts the scheduled task `check_latest_release`.

### Behavior
- Prints the logged-in bot name
- Calls `check_latest_release.start()` to begin the background loop

### Example: Also post a startup message
```python
CHANNEL_ID = 123456789012345678

@bot.event
async def on_ready():
    print(f"Logged in as {bot.user.name}")
    check_latest_release.start()
    channel = bot.get_channel(CHANNEL_ID)
    if channel is not None:
        await channel.send("Startup complete. Release watcher is running.")
```

## `check_latest_release()`
Decorator: `@tasks.loop(minute=1)`

Signature: `async def check_latest_release() -> None`

- Runs on an interval to query the GitHub Releases API for the latest release of `GITHUB_OWNER/GITHUB_REPO`.
- If a `GITHUB_TOKEN` is provided, it is sent as a bearer token to increase rate limits.

### Request
- URL: `https://api.github.com/repos/{GITHUB_OWNER}/{GITHUB_REPO}/releases/latest`
- Headers:
  - `Accept: application/vnd.github.v3+json`
  - `Authorization: token <GITHUB_TOKEN>` (optional, only if `GITHUB_TOKEN` is set and non-empty)

### Response Handling
- On HTTP 200: Parses JSON and prints the following fields:
  - `tag_name` (e.g., `v1.2.3`)
  - `html_url` (release page URL)
  - `name` (release title)
  - `body` (release notes)
- On non-200: Prints an error with the status code.

### Example: Send release info to a Discord channel
```python
CHANNEL_ID = 123456789012345678

@tasks.loop(minutes=60)  # run hourly
async def check_latest_release():
    url = GITHUB_API_URL.format(owner=GITHUB_OWNER, repo=GITHUB_REPO)
    headers = {"Accept": "application/vnd.github.v3+json"}
    if GITHUB_TOKEN:
        headers["Authorization"] = f"token {GITHUB_TOKEN}"

    response = requests.get(url, headers=headers)
    if response.status_code == 200:
        data = response.json()
        latest_version = data["tag_name"]
        release_url = data["html_url"]
        release_name = data["name"]

        channel = bot.get_channel(CHANNEL_ID)
        if channel is not None:
            await channel.send(
                f"New Release: {release_name} ({latest_version})\n{release_url}"
            )
    else:
        print(f"Failed to fetch the latest release: {response.status_code}")
```

### Notes
- The decorator in the repository uses `minute=1`. If you prefer longer intervals, you can change to `minutes=60` (hourly) or use `seconds=...`.
- Ensure `GITHUB_TOKEN` is defined (e.g., `None` if you do not have one) to avoid `NameError` when the loop checks it.