<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Commands</h1>
<p>Main command: <code>/fireoptimizer</code>. Alias: <code>/fopt</code>.</p>

Command | Permission | Description
-- | -- | --
/fopt help | none | List commands
/fopt gui | fireoptimizer.gui | Open the menu
/fopt status | admin | Server and plugin status
/fopt performance | admin | TPS, MSPT and memory
/fopt optimize | fireoptimizer.optimize | Run an optimization pass now
/fopt auto <on\|off> | fireoptimizer.optimize | Toggle automatic optimization
/fopt profile [name] | fireoptimizer.optimize | Show or change the profile (balanced, performance, extreme, custom)
/fopt lag | admin | List confirmed lag machines
/fopt scan | admin | Recent detections
/fopt inspect <id> | admin | Inspect a machine
/fopt freeze <id> | admin | Freeze a machine
/fopt unfreeze <id> | admin | Restore a machine
/fopt freezeall | admin | Freeze every detected machine
/fopt unfreezeall | admin | Restore every frozen machine
/fopt tp <id> | admin | Teleport to a machine
/fopt override <id> | admin | Override a confirmed machine (false positive)
/fopt redstone <on\|off\|status> [world] | fireoptimizer.redstone | Switch redstone globally or per world
/fopt protection <on\|off\|status> | fireoptimizer.protection | TPS protection
/fopt chunks | admin | Loaded chunk statistics
/fopt entities | admin | Entity statistics
/fopt memory | admin | Memory usage
/fopt topchunks [count] | admin | Busiest chunks by entities
/fopt bar | admin | Toggle the TPS / MSPT / RAM boss bar
/fopt diagnose | admin | Run a diagnosis
/fopt profiler | admin | Performance profiler
/fopt history | admin | Recent removal history
/fopt warnings | fireoptimizer.warnings | Manage warning records
/fopt reload | admin | Reload config.yml, messages.yml and discord.yml


<p>"admin" means <code>fireoptimizer.admin</code>. <code>fireoptimizer.teleport</code> only applies to the teleport button in the menu.</p></body></html><!--EndFragment-->
</body>
</html>