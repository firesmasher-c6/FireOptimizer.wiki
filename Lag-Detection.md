<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lag Detection</h1>
<p>FireOptimizer counts activity per chunk and block type over a rolling window (<code>lag-detection.window-seconds</code>, default 10). When activity passes a threshold, the chunk becomes a candidate. The plugin then analyses the connected machine and only confirms it if it is actually hurting the server.</p>
<h2>What is detected</h2>
<ul>
<li>Redstone clocks and hopper clocks</li>
<li>Dispenser, dropper, piston and observer activity</li>
<li>Block and entity activity spikes</li>
<li>Armor stand lag machines (see <a href="https://claude.ai/chat/Entity-and-Item-Control">Entity and Item Control</a>)</li>
</ul>
<p>Extra detectors under <code>lag-detection.extra-detectors</code>:</p>

Detector | Default | Watches
-- | -- | --
tnt | on | TNT cannons and TNT spam
falling-blocks | on | Sand, gravel and anvil duplicators and cannons
fluids | off | Water and lava flow machines (very frequent event)
fluids-only-under-load | on | With fluids on, only counts flow while TPS is below 19
deaths | on | Mob grinders and kill chambers
crafters | on | Auto-crafter spam


<h2>Thresholds</h2>
<p>Thresholds are events per window, set under <code>lag-detection.thresholds</code>. Examples: <code>redstone-clock: 100</code>, <code>tnt-activity: 60</code>, <code>fluid-activity: 400</code>.</p>
<p>They are scaled by the current optimization level: NORMAL 1.0, ELEVATED 0.75, CRITICAL 0.5. Lower scale means a lower threshold, so detection is stricter when the server is struggling.</p>
<h2>Confirmation</h2>
<p>A candidate is confirmed only when it matches the machine analysis and the server is under pressure.</p>
<ul>
<li><code>confirmation.server-impact-tps</code> (18.5) and <code>server-impact-mspt</code> (50) define "server impact".</li>
<li><code>farm-protection.require-server-impact</code> keeps healthy farms from being flagged.</li>
<li><code>freeze.minimum-confirmation-scans</code> (2) and <code>freeze.confirmation-cooldown-seconds</code> (120) prevent one-off spikes from freezing a machine.</li>
<li><code>freeze.minimum-component-blocks</code> (10) ignores tiny builds.</li>
</ul>
<h2>Owner hints</h2>
<p>Alerts name the player who most likely owns the machine, based on who placed its blocks. When ownership is unclear, a hint can come from the last player to use its lever or button, the nearest online player, or who was last seen in its chunks (<code>lag-detection.ownership.suspect</code>). Hints are for staff only. Warnings, kicks and bans never use them.</p>
<h2>Punishment</h2>
<p><code>lag-detection.punishment.action</code> can be <code>ALERT</code> (default), <code>KICK</code> or <code>BAN</code>, and applies only above <code>minimum-confidence</code> (0.9). Warnings are tracked under <code>warnings.*</code>.</p>
<h2>Machine IDs</h2>
<p>IDs look like <code>&lt;world&gt;-&lt;x&gt;.&lt;y&gt;.&lt;z&gt;-&lt;chunkX&gt;-&lt;chunkZ&gt;</code>, lower-case, anchored on the machine's lowest block. Tab completion suggests IDs for <code>inspect</code>, <code>freeze</code>, <code>unfreeze</code>, <code>tp</code> and <code>override</code>.</p></body></html><!--EndFragment-->
</body>
</html># Lag Detection

FireOptimizer counts activity per chunk and block type over a rolling window (`lag-detection.window-seconds`, default 10). When activity passes a threshold, the chunk becomes a candidate. The plugin then analyses the connected machine and only confirms it if it is actually hurting the server.

## What is detected

- Redstone clocks and hopper clocks
- Dispenser, dropper, piston and observer activity
- Block and entity activity spikes
- Armor stand lag machines (see [[Entity and Item Control](https://claude.ai/chat/Entity-and-Item-Control)](Entity-and-Item-Control))

Extra detectors under `lag-detection.extra-detectors`:

| Detector | Default | Watches |
|---|---|---|
| `tnt` | on | TNT cannons and TNT spam |
| `falling-blocks` | on | Sand, gravel and anvil duplicators and cannons |
| `fluids` | off | Water and lava flow machines (very frequent event) |
| `fluids-only-under-load` | on | With fluids on, only counts flow while TPS is below 19 |
| `deaths` | on | Mob grinders and kill chambers |
| `crafters` | on | Auto-crafter spam |

## Thresholds

Thresholds are events per window, set under `lag-detection.thresholds`. Examples: `redstone-clock: 100`, `tnt-activity: 60`, `fluid-activity: 400`.

They are scaled by the current optimization level: NORMAL 1.0, ELEVATED 0.75, CRITICAL 0.5. Lower scale means a lower threshold, so detection is stricter when the server is struggling.

## Confirmation

A candidate is confirmed only when it matches the machine analysis and the server is under pressure.

- `confirmation.server-impact-tps` (18.5) and `server-impact-mspt` (50) define "server impact".
- `farm-protection.require-server-impact` keeps healthy farms from being flagged.
- `freeze.minimum-confirmation-scans` (2) and `freeze.confirmation-cooldown-seconds` (120) prevent one-off spikes from freezing a machine.
- `freeze.minimum-component-blocks` (10) ignores tiny builds.

## Owner hints

Alerts name the player who most likely owns the machine, based on who placed its blocks. When ownership is unclear, a hint can come from the last player to use its lever or button, the nearest online player, or who was last seen in its chunks (`lag-detection.ownership.suspect`). Hints are for staff only. Warnings, kicks and bans never use them.

## Punishment

`lag-detection.punishment.action` can be `ALERT` (default), `KICK` or `BAN`, and applies only above `minimum-confidence` (0.9). Warnings are tracked under `warnings.*`.

## Machine IDs

IDs look like `<world>-<x>.<y>.<z>-<chunkX>-<chunkZ>`, lower-case, anchored on the machine's lowest block. Tab completion suggests IDs for `inspect`, `freeze`, `unfreeze`, `tp` and `override`.