<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Redstone Control</h1>
<p>Redstone can be switched off globally or per world. When off, redstone, pistons, dispensers and droppers are held still. Nothing is broken, and everything continues when switched back on.</p>
<h2>Commands</h2>
<pre><code>/fopt redstone status
/fopt redstone off
/fopt redstone on world_nether
</code></pre>
<p>You can also use the Redstone page in the menu.</p>
<h2>Settings (<code>redstone.*</code>)</h2>

Key | Default | Meaning
-- | -- | --
enabled | true | Global switch
worlds.<world>.enabled | none | Per-world override
bypass-radius | 16 | Redstone near a player with the bypass permission keeps running
admin-bypass-permission | fireoptimizer.bypass | Permission for the bypass
disable-powered-hopper-transfers | false | Stops powered hoppers from transferring
hopper-protection.enabled | false | Limit hopper transfers
exceptions.materials | empty | Materials exempt from the switch
world-exceptions | empty | Worlds exempt from the switch


<p>Related: <code>lag-detection.hopper.max-transfers-per-window</code> (300) and <code>chunk-optimizer.safe-event-mitigation</code> for temporary event throttling in a flagged chunk.</p></body></html><!--EndFragment-->
</body>
</html>