Remove specified item from player's offhand. 

Optionally may be removed the specified amount of items. 

`ITEM_REMOVE_OFFHAND <item>`

|Parameter|Parameter value| Description |
|---------|---------------|-------------| 
|`<item>`|[`<Item>`](Item-Fortmat) | Item, that should be removed from player's hand.<br />You can fully define item using item format. |

#### Temporary placeholders provided by this action
|Placeholder| Description|
|-----------|------------|
|`%item_str%`| Description of item, that will composed from item's name, data and amount.<br />Examples:<br />1. `ITEM_REMOVE type:DIAMOND amount:3 data:5 name:{Power crystal}`<br />For this action placeholder will return: "`Power crystal*3`"<br />2. `ITEM_REMOVE type:DIAMOND amount:3 data:5`<br />For this action placeholder will return: "`DIAMOND:5*3`"<br />3. `ITEM_REMOVE type:DIAMOND_SWORD name:{Sword of fromgate}`<br />For this action placeholder will return: "`Sword of fromgate`" |
|`%item%`| Text representation of item that was in player hands before removal, that could be use to "create" another items using actions [ITEM_GIVE](Action-ITEM_GIVE), [ITEM_DROP](Action-ITEM_DROP), etc.<br />Examples:<br />1. `ITEM_REMOVE type:DIAMOND amount:3 data:5 name:{Power crystal}`<br />For this action placeholder will return: "`type:DIAMOND amount:3 data:5 name:{Power crystal}`"<br />2. `ITEM_REMOVE type:DIAMOND amount:3 name:{Power .*}`<br />For this action placeholder will return: "`type:DIAMOND amount:3 data:5 name:{Power crystal}`" |