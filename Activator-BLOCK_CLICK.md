This activator works when the player clicks on the block with the left or right mouse button. It allows you to control the actions on the blocks. You can prohibit both the destruction of the blocks and their installation. You can apply these rules to both a single block and a group of blocks. The activator can be configured to prohibit the opening of any inventory that opens when you click on the relevant blocks (CHEST, HOPPER, BEACON, ..., etc.).

To create this activator use command:

`/react add BLOCK_CLICK [type: `[`<Item>`](../Item-Format)`] [click: left/Right/Any] [location: <loc>]`



 #### Temporary placeholders provided by this activator

|Placeholder| Description|
|-----------|------------|
|%blocktype%|block type |
|%blocklocation%|coordinates of the block |
|%click%|`left` or `right`, depending on which mouse button you clicked on the block. |

 #### Examples

 1. Prohibition to edit the world. You can not put blocks or break them:
 `/react add BLOCK_CLICK bc`<br />
 `/react add bc a CANCEL_EVENT true`<br />
 or<br />
 `BLOCK_CLICK:<br />
    bc:<br />
      block-type: ''<br />
      click-type: ANY<br />
      actions:<br />
      - CANCEL_EVENT=true`<br />