# FAQ

**Does it delete farms?**
No. Machines are frozen, not removed, and can be restored at any time. Item and mob cleanup only touches surplus items and mobs that would despawn anyway.

**Will it flag my iron farm?**
Only if it hurts server performance. Mark false positives with `/fopt override <id>`.

**Does it punish players?**
By default it only alerts staff (`lag-detection.punishment.action: ALERT`). Owner names in alerts are hints, not evidence.

**A machine was frozen. How do I bring it back?**
`/fopt unfreeze <id>`, or use the Machines page in the menu. `/fopt unfreezeall` restores everything.

**I do not get alerts.**
Check that you have `fireoptimizer.alerts` and that `notifications.types.message-op` (or another type) is enabled.

**Discord alerts do not send.**
Check that both the top-level `enabled` and the target's `enabled` are true in `discord.yml`, then run `/fopt reload`. Also check the log in `logs/latest.log`.

**Does it work with Folia?**
Yes, with the limits listed in [[Folia Notes](https://claude.ai/chat/Folia-Notes)](Folia-Notes).

**Where do I report a bug?**
Open an issue on the GitHub repository and include your server software, version, the plugin version and the relevant part of `logs/latest.log`.