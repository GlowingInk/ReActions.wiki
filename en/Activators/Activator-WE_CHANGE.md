This activator is triggered when a player edits the world using the WorldEdit plug-in.

To create this activator, use the command:

`/react add WE_CHANGE <id> [region:<region>] [block-type:`[`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)`]`

| Item | Possible Values ​​| Description |
|------|-----------------|-------------|
| `[region]` | `...` | Region name |
| `[block-type]` | [`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) `/ ANY`| Type of block.  |

#### Temporary placeholders operating in this activator:

| Placeholder | Description |
|-------------|-------------|
| %blocktype% | Shows the block type which will be changed. |
| %blocklocation% | Shows the location of block which will be changed. |

#### Examples

1. We cancel any editing of the world by a player that is executed using the WorldEdit plugin
`/react add WE_CHANGE wec` <br />
`/react add wec a CANCEL_EVENT true`<br />
or
```
WE_CHANGE:
  wec:
    block-type: ''
    region: ''
    actions:
    - CANCEL_EVENT=true
```

2. Anti Griefing for Spawn region. no one will destroy your Spawn region
`/react add WE_CHANGE wec2 region:spawn` <br />
`/react add wec2 a CANCEL_EVENT true`<br />
or
```
WE_CHANGE:
  wec2:
    block-type: ''
    region: spawn
    actions:
    - CANCEL_EVENT=true
```

3. Replace one block with another
`/react add WE_CHANGE wec3 region:spawn block-type:STONE` <br />
`/react add wec3 a BLOCK_SET block:WOOL loc:%blocklocation%`<br />
`/react add wec3 a CANCEL_EVENT true`<br />
or
```
WE_CHANGE:
  wec3:
    block-type: STONE
    region: spawn
    actions:
    - BLOCK_SET block:WOOL loc:%blocklocation%
    - CANCEL_EVENT=true
```
