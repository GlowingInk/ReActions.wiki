Give one or more items to the player.

`ITEM_GIVE <item>`

|Parameter|Parameter value| Description |
|---------|---------------|-------------|
|`<item>`|`item:`[`<Item>`](Item-Format)<br />`item:`[`<ItemSet>`](Item-Set-Format)|Item(s) to give |

#### Temporary placeholders provided by this action
|Placeholder| Description|
|-----------|------------|
|`%item_str%`| Description of item, that will composed from item's name, data and amount.<br />Examples:<br />1. `ITEM_GIVE type:DIAMOND amount:3 data:5 name:{Power crystal}`<br />For this action placeholder will return: "`Power crystal*3`"<br />2. `ITEM_GIVE type:DIAMOND amount:3 data:5`<br />For this action placeholder will return: "`DIAMOND:5*3`"<br />3. `ITEM_GIVE type:DIAMOND_SWORD name:{Sword of fromgate}`<br />For this action placeholder will return: "`Sword of fromgate`" |

