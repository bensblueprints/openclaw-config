# OpenClaw Config - Kimi 2.5 + Telegram Bot

OpenClaw gateway configuration using **Kimi for Coding (k2p5)** as the model provider with a **Telegram bot** channel.

## Setup

1. Install OpenClaw:
   ```bash
   npm install -g openclaw
   ```

2. Run initial setup:
   ```bash
   openclaw setup
   ```

3. Copy `openclaw.json` to `~/.openclaw/openclaw.json` and fill in:
   - `channels.telegram.botToken` - your Telegram bot token from @BotFather
   - `channels.telegram.allowFrom` - your Telegram user ID (get it from @userinfobot)

4. Add your Kimi API key:
   ```bash
   openclaw models auth paste-token --provider kimi-coding
   ```

5. Install and start the gateway service:
   ```bash
   openclaw gateway install
   ```

6. **Important (IPv6 fix):** If your server has broken IPv6, add this line to
   `~/.config/systemd/user/openclaw-gateway.service` under `[Service]`:
   ```
   Environment=NODE_OPTIONS=--dns-result-order=ipv4first
   ```
   Then reload and restart:
   ```bash
   systemctl --user daemon-reload
   openclaw gateway restart
   ```

7. Send a message to your bot on Telegram. On first contact, approve the pairing:
   ```bash
   openclaw pairing approve telegram <PAIRING_CODE>
   ```

## Files

- `openclaw.json` - Main config (goes in `~/.openclaw/`)
- `openclaw-gateway.service` - Systemd service template (goes in `~/.config/systemd/user/`)
