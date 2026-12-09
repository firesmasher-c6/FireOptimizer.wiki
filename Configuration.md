<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Configuration</h1>
<p>Files in <code>plugins/FireOptimizer/</code>:</p>

File | Contents
-- | --
config.yml | All settings
messages.yml | All text: menu, alerts, boss bar, top chunks, help, errors, Discord embed text
discord.yml | Discord webhooks, bots, embeds, mentions, filters
logs/latest.log | Plugin log
data/ | Runtime data such as frozen.yml and removal-history.dat


<p>Also <code>console-alerts</code>, <code>detection-alerts</code> and <code>sound-alerts.*</code> (sound, volume, pitch, cooldown).</p>
<h2>Logging (<code>logging.*</code>)</h2>
<p><code>directory</code>, <code>level</code> (FINE, INFO, WARNING, SEVERE), <code>compress</code>, <code>rotate-daily</code>, <code>max-size-mb</code> (10) and <code>max-files</code> (30). Old logs are archived as <code>yyyy-MM-dd-N.log.gz</code>.</p>
<h2>Performance bar and top chunks</h2>
<p><code>fireoptimizer.performance-bar</code> controls update speed, overlay style, TPS cut-offs and colors. <code>fireoptimizer.top-chunks</code> controls default and maximum list size.</p>
<h2>Memory</h2>
<p><code>memory.warning-percent</code> (85) and <code>memory.critical-percent</code> (95).</p>
<h2>Upgrading notes</h2>
<ul>
<li>New keys are added automatically and your values are kept.</li>
<li>Settings that used to sit in sections the plugin never read (<code>chunks.*</code>, <code>items.*</code>, <code>hopper-protection.*</code>, <code>redstone.max-updates-per-window</code>) were moved to <code>lag-detection.*</code> and <code>redstone.*</code>, with values carried over.</li>
<li>Some long diagnostic output (profiler, diagnose, history) is still built into the plugin and not in <code>messages.yml</code>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>