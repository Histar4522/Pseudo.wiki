# FTB Ranks and Mod API

## FTB Ranks Soft Integration

When the `ftbranks` mod is installed and `useFtbRanksIntegration` is `true` in `config/pseudo.json`, Pseudo integrates with FTB Ranks without requiring it as a hard dependency.

### Supported Permission Nodes

| Node | Type | Effect |
|---|---|---|
| `pseudo.sudo` | Boolean | Explicitly allows or denies `/sudo` access for the player (overrides `userAccess` whitelist/blacklist, but **never** overrides `/pseudo ban`). |
| `pseudo.admin` | Boolean | Grants Sudo Admin privileges when `true`. |
| `pseudo.rate_limit.bypass` | Boolean | When `true`, bypasses rate limiting. |
| `pseudo.rate_limit.cooldown` | Integer (`>= 0`) | Overrides `rateLimit.cooldownSeconds` for the player. |

### Rank Entries in `sudoAdmins` and `userAccess.players`

Prefix a rank ID with `rank:` in `sudoAdmins` or `userAccess.players`:

```json
"userAccess": {
  "mode": "WHITELIST",
  "players": ["rank:helper", "ExplicitPlayer"]
}
```

### FTB Ranks in Automated Rules

Use either `"type": "ftbranks"` or the `ftbRanks` / `minFtbRankPower` / `maxFtbRankPower` / `ftbPermissions` fields inside `"type": "player"`. See [[Automated Rules and Filters|Automated-Rules-and-Filters]].

---

## Developer Extensibility

External mods can register custom rule filter types and custom player criteria predicates during mod setup:

### Custom Rule Filter (`RuleFilterRegistry`)

```java
RuleFilterRegistry.register("my_filter", jsonObject -> new RuleFilter() {
    @Override
    public boolean matches(RuleEvaluationContext context) {
        // Inspect context.getNormalizedCommand(), context.getLivePlayer(), etc.
        return true;
    }

    @Override
    public String describe() {
        return "my_filter(...)";
    }
});
```

### Custom Player Criteria (`PlayerCriteriaRegistry`)

Evaluated under `"type": "player"` -> `"custom": { "<key>": <jsonElement> }`:

```java
PlayerCriteriaRegistry.register("rpgClass", (context, expectedValue) ->
        expectedValue.isJsonPrimitive() && "paladin".equalsIgnoreCase(expectedValue.getAsString()));
```
