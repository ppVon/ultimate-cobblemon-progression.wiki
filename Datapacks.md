# Datapack Integration

Ultimate Cobblemon Progression uses standard datapack JSON files to define **trainer tiers**, their **unlock requirements**, and the **species** available at each stage.
This allows modpack creators and servers to fully customize the progression system without touching code.

---

## Folder Structure

Tiers are defined in datapack JSON files under the path:

```
data/ultimate-cobblemon-progression/tiers/
```

Each file represents a single tier.
You can define **any number of tiers** by naming them sequentially as:

```
tier_1.json
tier_2.json
tier_3.json
...
```

The mod automatically loads all files matching the `tier_x.json` pattern, in ascending numerical order.

---

## Example: `tier_3.json`

```json
{
  "levelCap": 10,
  "requirements": {
    "dex": {
      "seen": 80,
      "caught": 20
    }
  },
  "species": ["cobblemon:pidgeotto", "cobblemon:mankey", "cobblemon:nidorino"]
}
```

---

## Field Reference

| Field                     | Type      | Description                                                                                                                    |
| ------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `levelCap`                | `integer` | Level cap of the tier, defines average spawn level of species in this tier and max party pokemon level for players.            |
| `requirements.dex.seen`   | `integer` | Number of Pokédex entries that must be seen to unlock this tier.                                                               |
| `requirements.dex.caught` | `integer` | Number of Pokémon that must be caught to unlock this tier.                                                                     |
| `species`                 | `array`   | List of Pokémon species available in this tier. Species not listed here will be blocked or downscaled depending on the config. |

---

## Namespacing

You may define tiers in your own namespace (e.g. `data/my_mod/tiers/`).
UCP only requires that:

- Each tier JSON defines a **level cap**, **requirements**, and a **species list**.
- Tier files follow the `tier_x.json` naming pattern.

This system allows other datapacks or mods to extend or override the default tier structure seamlessly.

---