# Configuration

Cinder creates `config/cinder.json` the first time it starts. The file is client-side and can be edited while Minecraft is closed. If a value is outside its supported range, Cinder clamps it when loading the file.

On Fabric, the in-game settings screen is available with Mod Menu and YACL installed. On NeoForge, it is available with YACL installed. Quilt uses the Fabric integration when compatible dependencies are present. Some advanced settings are available only in the JSON file.

## In-game settings

| Setting | Default | What it does |
| --- | ---: | --- |
| Frustum (view cone) culling | On | Skips particles outside the camera's view cone. It is disabled automatically outside first-person view. |
| Frustum margin | 20 degrees | Adds an extra angle around the view cone. A larger margin keeps more particles. |
| Occlusion culling | On | Skips particles hidden behind occluding blocks, subject to the raycast budget. |
| Occlusion minimum distance | 6 blocks | Particles closer than this are not checked for occlusion. |
| Maximum particle distance | 32 blocks | Skips particles beyond this distance when relative distance is off. |
| Scale distance with render distance | Off | Uses a percentage of the current render distance instead of a fixed block distance. |
| Relative distance | 100% | Percentage used when scaling distance with render distance is on. The distance is render-distance chunks × 16 × percentage / 100. |
| Maximum particles per tick | 1,500 | Caps accepted particle spawns per game tick. |
| Density throttling | On | Randomly removes more particles as they approach the maximum distance. |
| Maximum density drop | 75% | Maximum random drop chance at the maximum distance. |
| Optimize physics | On | Temporarily disables block-collision physics for particles beyond the physics distance. |
| Physics disable distance | 16 blocks | Distance from the camera beyond which eligible particles skip block collision. |
| Smooth fading | On | Fades supported single-quad particles over their final 10 ticks. |

## Advanced JSON settings

You can add these fields to `config/cinder.json` or change the values created by the game:

```json
{
  "particleTypeOverrides": {
    "minecraft:portal": 0.3,
    "minecraft:crit": 0.0
  },
  "particleTypeNeverCull": [
    "minecraft:flame"
  ],
  "maxOcclusionRaycastsPerTick": 200
}
```

- `particleTypeOverrides` maps particle registry IDs to spawn chances from `0.0` to `1.0`. For example, `0.3` allows about 30% of that particle type's spawn attempts through this per-type filter; `0.0` disables it. Unlisted particle types use `1.0`.
- `particleTypeNeverCull` lists particle registry IDs that bypass Cinder's normal culling checks. A per-type override is evaluated first, so an override of `0.0` can still reject a particle before this list is checked.
- `maxOcclusionRaycastsPerTick` limits occlusion raycasts per tick. Its default is `200`, and supported values are `10` to `5000`. If the budget is exhausted, Cinder lets unchecked particles through rather than treating them as hidden.

Particle IDs use the `namespace:path` format. Vanilla examples include `minecraft:portal` and `minecraft:flame`. Modded particles use their owning mod's namespace.

## Supported value ranges

| JSON setting | Supported range |
| --- | ---: |
| `maxParticleDistance` | 8–256 |
| `maxParticlesPerTick` | 50–20,000 |
| `maxDensityDropPercent` | 0–100 |
| `frustumMarginDegrees` | 0–90 |
| `physicsDisableDistance` | 4–128 |
| `occlusionMinDistance` | 2–64 |
| `relativeDistancePercent` | 10–400 |
| `maxOcclusionRaycastsPerTick` | 10–5,000 |
| Values in `particleTypeOverrides` | 0.0–1.0 |

## Reset the configuration

1. Close Minecraft.
2. Rename or delete `config/cinder.json`.
3. Start Minecraft again. Cinder creates a fresh file with its defaults.

Keep a backup first if you want to preserve custom particle rules.
