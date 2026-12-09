# Folia Notes

The same jar runs on Paper and Folia (`folia-supported: true`). Schedulers go through an internal scheduler wrapper.

## Works differently on Folia

Chunk-based cleaners run per region: Smart Clear, Armor Stand Guard, Entity Minimizer, Arrow Cleanup, item cleanup and the villager lobotomizer.

## Not available on Folia

- Mob AI culling
- Dynamic simulation distance
- Safe chunk unloading
- Per-type entity breakdown in world samples (only a total is shown)
- Global TPS and MSPT. Folia has no single global tick, so the plugin reports a healthy 20 TPS

Supported Folia versions: 1.21.11 - 26.3.