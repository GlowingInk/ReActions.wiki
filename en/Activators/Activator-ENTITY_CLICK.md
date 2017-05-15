This activator is initiated when the player right-click on the entity (Entity). With this activator, you can prevent objects from being framed or objects in the frame. To forbid to board a boat, minecart and horse. And much more.

To create this activator, use the command:

`/react add ENTITY_CLICK <ActivatorId> [type: `[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`]`

<br />


 #### Temporary placeholders operating in this activator:

|Placeholder| Description |
|-----------|----------|
|%entitytype%|Entity Type |

 #### Examples

 1. Output the type of Entity, by which we click:<br />
 `/react add ENTITY_CLICK ec`<br />
 `/react add ec a MESSAGE %entitytype%`<br />
 or<br />
```
ENTITY_CLICK:
    ec:
      entity-type: ''
      actions:
      - 'MESSAGE=Entity: %entitytype%'
```
 2. We will forbid to get into the boat:<br />
 `/react add ENTITY_CLICK ec2 type:BOAT`<br />
 `/react add ec2 a CANCEL_EVENT true`<br />
  or<br />
```
ENTITY_CLICK:
  ec2:
    entity-type: BOAT
    actions:
    - CANCEL_EVENT=true
```
 3. We will forbid to insert in a frame items, or to rotate items in a frame:<br />
 `/react add ENTITY_CLICK ec3 type:ITEM_FRAME`<br />
 `/react add ec3 a CANCEL_EVENT true`<br />
  or<br />
```
ENTITY_CLICK:
  ec3:
    entity-type: ITEM_FRAME
    actions:
    - CANCEL_EVENT=true
```
 4. We will forbid to insert in a frame a certain item:<br />
 `/react add ENTITY_CLICK ec4 type:ITEM_FRAME`<br />
 `/react add ec4 f ITEM type:TRIPWIRE_HOOK`<br />
 `/react add ec4 a CANCEL_EVENT true`<br />
  или<br />
```
ENTITY_CLICK:
  ec4:
    entity-type: ITEM_FRAME
    flags:
    - ITEM=type:TRIPWIRE_HOOK
    actions:
    - CANCEL_EVENT=true
```
