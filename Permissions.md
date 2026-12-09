<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Permissions</h1>
<p>All permissions default to op, except <code>fireoptimizer.bypass</code>, which defaults to nobody.</p>

Permission | Description
-- | --
fireoptimizer.admin | Grants every permission below except bypass. Also needed for Settings pages and reload
fireoptimizer.gui | Open the menu
fireoptimizer.optimize | Optimize, auto mode and profiles
fireoptimizer.redstone | Redstone switches
fireoptimizer.protection | TPS protection
fireoptimizer.warnings | Warning records
fireoptimizer.alerts | Receive lag machine alerts
fireoptimizer.teleport | Teleport to machines from the menu
fireoptimizer.bypass | Redstone and removal protection bypass near this player


<h2>Menu button permissions</h2>
<p>Each menu button can require an extra permission under <code>gui.buttons.&lt;name&gt;.permission</code> in <code>config.yml</code>. An empty value means only <code>gui.permission</code> is needed.</p></body></html><!--EndFragment-->
</body>
</html>