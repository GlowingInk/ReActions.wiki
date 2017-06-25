Этот активатор инициируется, когда игрок выполняет щелчок правой кнопкой мыши по сущности (Entity). С этим активатором вы сможете запретить вставлять в рамку предметы или вращать предметы в рамке. Запретить садиться в лодку, minecart и на лошадь. И многое другого.

Чтобы создать этот активатор, воспользуйтесь командой:

`/react add ENTITY_CLICK <ActivatorId> [type: `[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`]`

<br />

 #### Временные плейсхолдеры, действующие в этом активаторе:

|Плейсхолдер| Описание |
|-----------|----------|
|%entitytype%|тип сущности |

 #### Примеры

 1. Выведем тип Entity, по которому кликаем:<br />
 `/react add ENTITY_CLICK ec`<br />
 `/react add ec a MESSAGE %entitytype%`<br />
 или<br />
```
ENTITY_CLICK:
    ec:
      entity-type: ''
      actions:
      - 'MESSAGE=Entity: %entitytype%'
```
 2. Запретим садиться в лодку:<br />
 `/react add ENTITY_CLICK ec2 type:BOAT`<br />
 `/react add ec2 a CANCEL_EVENT true`<br />
  или<br />
```
ENTITY_CLICK:
  ec2:
    entity-type: BOAT
    actions:
    - CANCEL_EVENT=true
```
 3. Запретим вставлять в рамку предметы, или вращать предметы в рамке:<br />
 `/react add ENTITY_CLICK ec3 type:ITEM_FRAME`<br />
 `/react add ec3 a CANCEL_EVENT true`<br />
  или<br />
```
ENTITY_CLICK:
  ec3:
    entity-type: ITEM_FRAME
    actions:
    - CANCEL_EVENT=true
```
 4. Запретим вставлять в рамку определённый предмет:<br />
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
