<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Optional Tuners</h1>
<p>These change normal game behaviour, so they are off by default. Turn them on one at a time. All are reversible.</p>

Feature | Config key | What it does
-- | -- | --
Mob AI culling | fireoptimizer.mob-ai-culling | Mobs with no player within active-radius stop thinking until one comes near
Dynamic simulation distance | fireoptimizer.dynamic-distance | Lowers simulation distance while load is at or above trigger-level, then restores it
View distance scaler | fireoptimizer.extras.view-distance-scaler | Lowers every player's send distance under load
Villager lobotomizer | fireoptimizer.extras.villager-lobotomizer | Fully enclosed villagers stop thinking and wake when traded with
Spawner throttle | fireoptimizer.extras.spawner-throttle | Spawners stop while too many mobs are nearby
Vehicle limiter | fireoptimizer.extras.vehicle-limiter | Caps minecarts and boats per chunk
Decoration limiter | fireoptimizer.extras.decoration-limiter | Caps armor stands, item frames and paintings per chunk
Ender pearl guard | fireoptimizer.extras.pearl-guard | Pearls cannot teleport into unloaded chunks
Fire throttle | fireoptimizer.extras.fire-throttle | Fire spreads less under load


<p>Mob AI culling never affects named, leashed, tamed or ridden mobs, and exempts villagers, iron golems, the Ender Dragon, Wither and Warden by default. Mobs wake up when the feature is turned off, on reload, and before their chunk unloads.</p>
<p>Mob AI culling and dynamic simulation distance are not available on Folia.</p></body></html><!--EndFragment-->
</body>
</html>