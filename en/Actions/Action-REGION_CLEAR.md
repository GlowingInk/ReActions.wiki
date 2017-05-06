Remove entities from WorldGuard-region.

`REGION_CLEAR region:<region> type:<entityType>`

 

|Parameter|Parameter value| Description |
|---------|---------------|-------------|
|`<region>`|`[<World>.]<RegionName>`| Name of region that should be cleared |
|`<entityType>`| `items` | Remove all dropped items |
|`<entityType>`| `mobs` | Remove all mobs |
|`<entityType>`| `all` | Remove all entites |
|`<entityType>`| `<EntityType>[,<EntityType>..]` | List of entity types to remove. Supported [entities](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html) and [material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html) names of dropped items. |
 
