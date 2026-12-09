<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Menu (GUI)</h1>
<p><code>/fireoptimizer gui</code> opens a native Paper dialog menu. It needs Paper 1.21.6 or newer.</p>
<h2>Pages</h2>
<ul>
<li>Main board</li>
<li>Performance</li>
<li>Machines: frozen and detected machines, inspect, freeze, unfreeze, teleport, freeze all, unfreeze all</li>
<li>Redstone: global and per-world switches</li>
<li>Worlds</li>
<li>Warnings</li>
<li>Settings: edits <code>config.yml</code> live (needs <code>fireoptimizer.admin</code>)</li>
</ul>
<h2>Settings (<code>gui.*</code>)</h2>

Key | Default | Meaning
-- | -- | --
enabled | true | Enable the menu
permission | fireoptimizer.gui | Needed to open it
settings-permission | fireoptimizer.admin | Needed for Settings pages
columns | 2 | Buttons per row
button-width | 150 | 1 to 1024
wide-button-width | 300 | List and form buttons
can-close-with-escape | true |  
pause-singleplayer | false | Pause the game while a dialog is open
click-sound.* | on | Click sound, volume and pitch


<p>Each button under <code>gui.buttons</code> can be hidden with <code>enabled: false</code> or locked behind its own <code>permission</code>.</p></body></html><!--EndFragment-->
</body>
</html>