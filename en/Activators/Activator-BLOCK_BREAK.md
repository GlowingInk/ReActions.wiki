This activator works when the player destroys the block.

To create this activator, use the command:

`/react add BLOCK_BREAK <ActivatorId> [type: `[`<blockType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)`] [location: `[`<loc>`](Location-Fromat)`]`



 #### Temporary placeholders operating in this activator:

|Placeholder| Description |
|-----------|----------|
|%blocktype%| Block Type |
|%blocklocation%| Coordinates of the block |

 #### Examples

 1. The ban on the destruction of all the blocks in the world:<br />
 `/react add BLOCK_BREAK bb` We look at the sky when we enter this command<br />
 `/react add bb a CANCEL_EVENT true`<br />
 or<br />
```
BLOCK_BREAK:
    bb:
      block-type: ''
      actions:
      - CANCEL_EVENT=true
```
 2. The ban on the destruction of all chests in the world:<br />
 `/react add BLOCK_BREAK bb2 type:CHEST`<br />
 `/react add bb2 a CANCEL_EVENT true`<br />
  or<br />
```
BLOCK_BREAK:
  bb2:
    block-type: CHEST
    actions:
    - CANCEL_EVENT=true
```
 3. Prohibition of the destruction of one chest. We put the chest at the right point, look at it and enter the command:<br />
   `/react add BLOCK_BREAK bc3`<br />
 Or we enter the command explicitly:
   `/react add BLOCK_BREAK bb3 type:CHEST loc:world,100,60,100`<br />
   `/react add bb3 a CANCEL_EVENT true`<br />
   or<br />
```
BLOCK_BREAK:
  bb3:
    block-type: CHEST
    location: world,100,60,100
    actions:
    - CANCEL_EVENT=true
```
`location: world,100,60,100` -  location of the CHEST<br /><br />

 4. Prohibit the destruction of only certain blocks of the world:<br />
`/react add BLOCK_BREAK bb4`<br />
`/react add bb4 f COMPARE param:%blocktype% value1:DIRT value2:GRASS value3:STONE`<br />
`/react add bb4 a CANCEL_EVENT true`<br />
or<br />
```
BLOCK_BREAK:
  bb4:
    block-type: ''
    flags:
    - COMPARE=param:%blocktype% value1:DIRT value2:GRASS value3:STONE
    actions:
    - CANCEL_EVENT=true
```

