# How to Create a Discord Webhook for a Specific Channel

Discord webhooks are a simple way to automate messages and data updates sent to a text channel in your server. They allow external services (like GitHub, DataDog, or your own custom scripts) to send messages directly into Discord.

## Steps to Create a Webhook

1. **Open Server Settings**
   - In Discord, right-click your server icon and select **Server Settings**.
   - Go to the **Integrations** tab.

2. **Create a Webhook**
   - Click the **Create Webhook** button.
   - You’ll see options to:
     - **Edit the avatar**: Click the avatar next to the webhook name.
     - **Choose the channel**: Select the desired text channel from the dropdown. This is where the webhook will post messages.
     - **Name your webhook**: Give it a descriptive name (useful if you have multiple webhooks).

3. **Copy the Webhook URL**
   - Click **Copy Webhook URL**. This URL is what you’ll use in other services or scripts to send messages to Discord.

4. **Use the Webhook URL**
   - Paste the URL into the service or script you want to connect. Many platforms (like GitHub) have built-in support for Discord webhooks.
   - For custom integrations, send an HTTP POST request to the webhook URL with your message data (Discord prefers JSON format).


## Using Discord Webhooks with Enhanced Logging Mod

After running the mod once, a file named `enhanced-logging.json` will be generated in your server's `profile\flabby` folder. You can configure Discord webhook URLs in this file to control which logs are sent to Discord channels.

### How to Use Webhook URLs in the Config File

- **Send every log to Discord:**
   Place your webhook URL in the `webhooks_all` field. Every log made by the mod will be sent to the Discord channel linked to this webhook.
   ```json
   "webhooks_all": "https://discord.com/api/webhooks/EXAMPLE_WEBHOOK_ID/EXAMPLE_WEBHOOK_TOKEN"
   ```

- **Send specific logs to Discord:**
   Place your webhook URL in any `webhooks_*` field to send only that type of log to the specified webhook. For example, to send only player killed logs:
   ```json
   "webhooks_gamemode_player_killed": "https://discord.com/api/webhooks/EXAMPLE_PLAYER_KILLED_ID/EXAMPLE_PLAYER_KILLED_TOKEN"
   ```

You can use both methods at the same time, or target only the logs you want.

---

For more advanced usage, see [Discord’s developer docs](https://discord.com/developers/docs/resources/webhook).

---

*Based on [Discord’s official guide](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).*