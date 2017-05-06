Wear item on to a player

`ITEM_WEAR <item> [slot] [alreadyEquip]`

|Parameter|Parameter value| Description |
|---------|---------------|-------------| 
|`<item>`|[`item:<Item>`](Item-Format)| Item, that player should wear |
|`[slot]`|`slot:<helmet \| chestplate \| leggins \| boots \| auto> | Armour slot, to put item |
|`[alreadyEquip]`| `exist:<remove \| undress \| drop \| keep>` | What to do with already equipped item:<br />· `remove` — lost old item<br />· `undress` — move old item into player inventory<br />· `drop` — drop old item near player<br />· `keep` — wear item only if target slot is empty |
 

#### Temporary placeholders provided by this action
|Placeholder| Description|
|-----------|------------|
|`%item_str%` | Description of item, that will composed from item's name, data and amount.<br />Examples:<br />`ITEM_WEAR type:DIAMOND_BOOTS  name:{Power boots}`<br />For this action placeholder will return: "Power boots" |
