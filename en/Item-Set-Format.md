Item set format used in some actions, that allows to create item set of items and randomly fill this set.

`set1:{item1:<Item> item2:<Item> item3:<Item> chance:<Chance>} set1:{item2:<Item> item2:<Item> item3:<Item> chance:<Chance>}...`

* [`<Item>`](Item-Format.md) — item definition
* `<Chance>` — chance of selecting this item set (in percents)

#### Example:
`set1:{item1:IRON_SWORD item2:DIAMOND_SWORD chance:5} set2:{item1:{type:DIRT amount:200} chance:95}`

Actions that supports item sets:
* [ITEM_GIVE](Action-ITEM_GIVE)
* [ITEM_DROP](Action-ITEM_DROP)
* [ITEM_GIVE_INV](Action-ITEM_GIVE_INV)
* [MOB_SPAWN](Action-MOB_SPAWN)


<!-- menu:sidebar -->