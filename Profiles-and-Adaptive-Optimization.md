<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Profiles and Adaptive Optimization</h1>
<h2>Profiles</h2>
<p>Set with <code>/fopt profile &lt;name&gt;</code> or <code>optimization-profiles.active</code>.</p>

Profile | Use
-- | --
BALANCED | Default
PERFORMANCE | Stricter limits
EXTREME | Strictest limits
CUSTOM | Your own values


<h2>TPS protection</h2>
<p><code>protection.*</code> and <code>lag-detection.automatic-tps-protection</code> handle emergencies. With <code>protection.redstone-on-critical</code> enabled, redstone can be switched off when the server reaches critical. Control it with <code>/fopt protection &lt;on|off|status&gt;</code>. <code>protection.bypass-radius</code> (16) keeps redstone running near players with the bypass permission.</p></body></html><!--EndFragment-->
</body>
</html>