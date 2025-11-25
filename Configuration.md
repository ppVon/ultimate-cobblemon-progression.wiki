# Configuration Guide

UCP's configs allow you to fine-tune which features of the mod are active, and how the weight and level scaling work for Pokemon that spawn in the world.

All configuration files are generated automatically on first launch and can be found in:
```
/config/ultimate_cobblemon_progression/
```

---

## Common Config (`common.json`)

Controls global progression features shared across both client and server.

| Option | Type | Default | Description |
|--------|------|----------|-------------|
| `doLevelCap` | `boolean` | `true` | Enables trainer level caps. When `true`, player-owned Pokémon cannot exceed the current tier’s level cap. |
| `doDexProgression` | `boolean` | `true` | Enables Pokédex-based progression. Players must catch or see enough Pokémon to unlock higher tiers. |

### Notes
- Disabling **level caps** removes the level restriction but keeps progression tracking active.  
- Disabling **dex progression** means that players will not be able to progress naturally, only through the /trainerlevel set command

---

## Spawn Config (`spawn.json`)

Controls how Pokémon spawn behavior scales with the player’s trainer tier.

You can use the [UCP Config Helper](https://ucp-config-helper.pages.dev/) to help with level distribution scaling settings.

| Option | Type | Default | Description |
|--------|------|----------|-------------|
| `doSpeciesBlocking` | `boolean` | `true` | Prevents species above the player’s tier from spawning near them. |
| `blockUnknownSpecies` | `boolean` | `true` | Blocks spawns for Pokémon species not recognized by the mod’s tier system (e.g. new species added by datapacks or mods without tier data). |

### Level Scaling
A Pokemon's spawn level is defined by the level cap of the tier that mon is in.  For example with the default tiers, tier 2 pokemon will spawn around level 27, as defined by the min, avg, and max level scales below.  Pokemon below the player's tier are "dragged" up by the `tierCapScaling`

| Option | Type | Default | Description |
|--------|------|----------|-------------|
| `doLevelScaling` | `boolean` | `true` | Enables dynamic spawn level scaling based on player tier. |
| `tierCapScaling` | `double` | `0.25` | % of difference between player cap and mon's tier cap that will be added to the mon's average spawn level |
| `minLevelScaling` | `double` | `0.45` | Minimum possible level factor relative to tier cap. |
| `avgLevelScaling` | `double` | `0.75` | Average spawn level factor relative to tier cap. |
| `maxLevelScaling` | `double` | `1.1` | Maximum possible level factor relative to tier cap (can slightly exceed it). |

**Examples:**
If the pokemon’s tier cap is 60 and the player is in that tier:
- Minimum spawn level ≈ `60 * 0.45` → 27  
- Average spawn level ≈ `60 * 0.75` → 45  
- Maximum spawn level ≈ `60 * 1.1` → 66

---

### Weight Scaling
| Option | Type | Default | Description |
|--------|------|----------|-------------|
| `doWeightScaling` | `boolean` | `true` | Enables tier-based spawn weighting. |
| `weightDecayPerTier` | `double` | `0.20` | Reduces spawn weight for species below the player’s tier by this factor per tier difference. |
| `weightMinFactor` | `double` | `0.15` | Sets a minimum spawn weight for out-of-tier Pokémon (prevents complete extinction). |
| `weightCurrentTierBuff` | `double` | `2.0` | Boosts spawn weights for species in the player’s current tier, increasing their encounter frequency. |

**Example Behavior**
- A species **1 tier below** the player spawns at `80%` of normal rate.  
- A species **2 tiers below** spawns at `64%` of normal rate.  
- Pokémon in the **current tier** spawn twice as often.

---

## Tips for Modpack Creators

- Both configs are **server-synced**: changing them on the server affects all connected players.
- These files are safe to edit live, but a server restart is recommended to apply scaling or tier changes cleanly.
- Keep backups before major updates — future versions may add or rename fields.

---