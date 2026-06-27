# telegram-bridge

Two-way bridge between **Telegram** and the **Antigravity IDE** chat — message your bot,
it injects the prompt into the IDE over CDP, waits for the model to finish, and sends the
reply back to Telegram. Control your AI coding agent from your phone.

> Extracted from [SynapzCore](https://github.com/Thangterter-Pipo/SynapzCore) — the brain
> of the Antigravity AI coding assistant.

## What it does

- Long-polls Telegram `getUpdates` for your messages.
- Injects each message into the Antigravity IDE chat via CDP (`inject_prompt`).
- Watches the IDE transcript; when the assistant finishes, sends the reply to Telegram.
- Commands: `/launch` (open the IDE), `/status` (is CDP up?), `/last` (last reply).
- Access control: only `allowed_chat_ids` may drive the IDE.
- Ships a Telegram **Mini App** UI (`miniapp.html`).

Pure Python stdlib — no pip dependencies. It's a thin, **decoupled** module: the host wires
in three callbacks via `init()`, so the bridge never imports the server directly.

## Setup

1. **Create a bot** with [@BotFather](https://t.me/BotFather) → copy the token. Get your
   numeric chat id from [@userinfobot](https://t.me/userinfobot).

2. **Config** — copy the example and fill it in (the real file is gitignored — it holds a secret):
   ```bash
   cp telegram_bridge.json.example telegram_bridge.json
   ```
   ```json
   {
     "enabled": true,
     "token": "123456789:ABC...",        // from @BotFather
     "allowed_chat_ids": [7873118569],   // only you; [] = anyone (not recommended)
     "poll_interval": 2.0,
     "reply_timeout": 240,
     "miniapp_url": "https://your-domain.example/scripts/miniapp.html"
   }
   ```

3. **Wire it into your host** (e.g. a dashboard server that already speaks CDP). The bridge
   needs three callbacks:
   ```python
   import telegram_bridge

   telegram_bridge.init(
       inject_prompt=inject_prompt_via_cdp,   # fn(ws_url, prompt) -> str ("injected" on success)
       discover_ws=discover_cdp_ws,           # fn() -> ws_url | None
       get_history=get_ide_history,           # fn(limit) -> [{role, content, images}, ...]
       read_options=read_ide_options,         # optional: fn() -> {has_options, options:[...]}
   )
   telegram_bridge.start()                    # spawns a daemon thread; no-op if disabled
   ```
   The IDE must be running with `--remote-debugging-port=9333` so the CDP helpers can find it.
   `/launch` POSTs to `http://127.0.0.1:8899/api/ide/launch` — adjust if your host differs.

## Security

- **Never commit `telegram_bridge.json`** — it contains your bot token. It's gitignored here.
- Keep `allowed_chat_ids` non-empty, or anyone who finds the bot can drive your IDE.

## License

MIT
