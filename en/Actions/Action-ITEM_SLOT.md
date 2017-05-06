Place item into provided inventory slot

`ITEM_SLOT <Item> <Slot> [OldItem]`

|Parameter|Parameter value| Description |
|---------|---------------|-------------| 
|`<item>` |[`item:<Item>`](Item-Format)| Item to put into provided slot |
|`<item>`|AIR| Use item "AIR" (or "NULL") to clear provided slot. |
|`<Slot>`|`slot:<Number:0..35>` | Inventory slot number |
|`<Slot>`|`slot:<helmet \| chestplate \| leggins \| boots>` | Armor inventory name |
|`[OldItem]`| `exist:<drop \| undress \| keep>` | What to do with existed item (item located in provided slot):<br />· `drop` - drop near the player<br />· `undress` - move item into another slot of inventory<br />· `keep` - don't put new item in slot |
 
#### Temporary placeholders provided by this action
|Placeholder| Description|
|-----------|------------|
|`%item_str%`| Description of item, that will composed from item's name, data and amount.<br />Examples:<br />1. `ITEM_SLOT slot:1 item:{type:DIAMOND amount:3 data:5 name:{Power crystal}}`<br />For this action placeholder will return: "`Power crystal*3`"<br />2. `ITEM_SLOT slot:1 item:{type:DIAMOND amount:3 data:5}`<br />For this action placeholder will return: "`DIAMOND:5*3`"<br />3. `ITEM_SLOT slot:1 item:{type:DIAMOND_SWORD name:{Sword of fromgate}|`<br />For this action placeholder will return: "`Sword of fromgate`" |
