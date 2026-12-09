# Entity and Item Control

Everything below lives in `config.yml`. Most features have `disabled-worlds` lists.

## Mob limiter (`fireoptimizer.mob-limiter`)

Cancels spawns in chunks that already hold too many mobs.

- `max-mobs-per-chunk` 60, `max-same-type-per-chunk` 30
- `skip-named-mobs` true
- `spawn-reasons`: NATURAL, SPAWNER, BREEDING, EGG
- `exempt-types`: VILLAGER, IRON_GOLEM

## Entity minimizer (`fireoptimizer.entity-minimizer`)

Periodic passes over loaded chunks. Merges dropped items and XP orbs, trims item piles and removes surplus mobs.

- Skips chunks with fewer than `min-entities-in-chunk` (20)
- Items: merge distance 4, max 80 per chunk
- XP orbs: merge distance 6
- Mobs: max 80 per chunk. Named, tamed, leashed and ridden mobs are never removed, and `remove-persistent: false` means only mobs that would despawn anyway are removed

## Smart Clear (`smart-clear`, off by default)

No timed server-wide wipe. When one chunk holds `item-threshold` (150) dropped items, players within `notify-radius-chunks` get an actionbar countdown (`countdown-seconds`, 10), then only that chunk's dropped items are removed.

- Fresh items (under `minimum-item-age-seconds`) are never removed
- The clear is skipped if players picked up enough items to drop below `cancel-if-below-percent`
- `keep` protects named items, enchanted items, shulker boxes and a material list (netherite, diamond, emerald, elytra, totems, nether stars and others)
- `disabled-worlds` and `disabled-regions` (cuboid or WorldGuard `wg:name`)

## TNT compression (`tnt-compression`)

Primed TNT in the same spot with a similar fuse becomes one entity. Blast radius grows with the stack (cube root, capped by `max-radius-multiplier`). Options: `merge-radius`, `max-fuse-difference-ticks`, `max-stack`.

## Gravity optimizer (`gravity-optimizer`)

- `falling-blocks`: caps falling blocks per chunk (48) and world (500). Blocks over the cap wait in place and fall a moment later; nothing is deleted
- `tnt-explosions`: limits how many block-breaking explosions one chunk can have per tick (8). Extra blasts still hurt entities but stop breaking blocks

## Armor stand guard (`armor-stand-guard`)

Finds stands crammed into one block or a chunk full of them, often pushed by bubble columns, soul sand, magma, slime, honey or pistons.

- `action`: `ALERT`, `TRIM` or `ALERT_TRIM`
- `max-per-block` 4, `max-per-chunk` 64
- Trim keeps the oldest stands and drops items so nothing is lost
- Named and marker stands are skipped
- `prevent-spawn-in-crammed-block` refuses to spawn into a full block

## Cleaners

- `arrow-cleanup` (off): removes stuck arrows after `max-age-seconds`. Tridents and named arrows are never touched
- `fireball-cleanup` (on): removes missed wither skulls and fireballs after 15 seconds
- `item-cleanup` (off): removes items from a configured material list after a minimum age
- `entity-governor` and `chunk-governor`: per-world limits for mobs, items and loaded chunks