# Discord Alerts

FireOptimizer can post confirmed lag machines to Discord through webhooks, bots or both. All settings are in `discord.yml`. Run `/fopt reload` after editing.

## Webhook (no bot needed)

1. In Discord, create a webhook for a channel and copy the URL.
2. In `discord.yml` set the top-level `enabled: true`.
3. Under `webhooks.main` set `enabled: true` and paste the URL.

Add more webhooks with any unique name. Each can set `username`, `avatar-url`, `thread-id`, `only-frozen` and `worlds`.

## Bot

1. Create a bot in the Discord developer portal and invite it to your server.
2. Under `bots.main` set `enabled: true`, add the `token` and list `channel-ids`.
3. Optionally set `status` (ONLINE, IDLE, DO_NOT_DISTURB, INVISIBLE) and an `activity` (PLAYING, WATCHING, LISTENING, COMPETING).

Keep the bot token private and never commit it to a public repository.

## Message format

The top-level `message:` section is the default for every target. Any webhook or bot can override single keys with its own `message:` section.

- `content`: text above the embed
- `mentions`: `everyone`, `roles` and `users` (Discord IDs)
- `embed`: title, description, colors (`color` and `frozen-color`), timestamp, author, thumbnail, image, footer and `fields`

## Placeholders

`{player} {world} {x} {y} {z} {location} {reason} {id} {status} {frozen} {server} {time} {date}`

## Other settings

- `detection-cooldown-seconds` (300): how long before the same machine is announced again
- `only-frozen`: only send for machines that were frozen
- `worlds`: only send for these worlds (empty means all)