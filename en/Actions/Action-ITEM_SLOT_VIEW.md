This action allows you to get information about the subject in the specified slot.

`ITEM_SLOT_VIEW <Slot>`

| Parameter |Parameter value| Description |
|-----------|---------------|-------------| 
|`<Slot>`|`slot:<Number:0..35>` | Inventory slot number |
|`<Slot>`|`slot:<helmet \| chestplate \| leggins \| boots>` | Armor inventory name |
|`<Slot>`|`slot:<offhand>` | Name of the left hand slot |
 
#### Temporary placeholders created by this action
| Placeholder | Description |
|-------------|-------------|
|`%item_str%`| The result of this action. The description of the item, made up of its name, the value of data and quantity. |
