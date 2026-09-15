Этот активатор инициируется, когда игрок выполняет щелчок правой кнопкой мыши по сущности (Entity). С этим активатором вы сможете запретить вставлять в рамку предметы или вращать предметы в рамке. Запретить садиться в лодку, minecart и на лошадь. И многое другого.

Чтобы создать этот активатор, воспользуйтесь командой:

`/reactions activator <ActivatorId> create ENTITY_CLICK [entity-type: `[`<EntityType>`](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html)`]`

### Параметры
#### `[entity-type:<EntityType>]`
[Тип сущности](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/EntityType.html), клик по которой отслеживает активатор. Если не указан - реагирует на любую сущность

### Локальные плейсхолдеры
#### `%[entitytype]`
Тип сущности
#### `%[entity_name]`
Отображаемое имя сущности
#### `%[entity]`
Сущность как объект: по умолчанию раскрывается в тип сущности, но поддерживает обращение к отдельным полям через двоеточие - `%[entity:x]`, `%[entity:y]`, `%[entity:z]`, `%[entity:world]`, `%[entity:type]`, `%[entity:name]`, `%[entity:location]`, `%[entity:uuid]`

#### Примеры

 1. Выведем тип Entity, по которому кликаем:<br />
 `/reactions activator ec create ENTITY_CLICK`<br />
 `/reactions activator ec action add MESSAGE %[entitytype]`<br />
 или<br />
```
ENTITY_CLICK:
    ec:
      entity-type: ''
      actions:
      - 'MESSAGE=Entity: %[entitytype]'
```
 2. Запретим садиться в лодку:<br />
 `/reactions activator ec2 create ENTITY_CLICK entity-type:BOAT`<br />
 `/reactions activator ec2 action add CANCEL_EVENT true`<br />
  или<br />
```
ENTITY_CLICK:
  ec2:
    entity-type: BOAT
    actions:
    - CANCEL_EVENT=true
```
 3. Запретим вставлять в рамку предметы, или вращать предметы в рамке:<br />
 `/reactions activator ec3 create ENTITY_CLICK entity-type:ITEM_FRAME`<br />
 `/reactions activator ec3 action add CANCEL_EVENT true`<br />
  или<br />
```
ENTITY_CLICK:
  ec3:
    entity-type: ITEM_FRAME
    actions:
    - CANCEL_EVENT=true
```
 4. Запретим вставлять в рамку определённый предмет:<br />
 `/reactions activator ec4 create ENTITY_CLICK entity-type:ITEM_FRAME`<br />
 `/reactions activator ec4 flag add ITEM type:TRIPWIRE_HOOK`<br />
 `/reactions activator ec4 action add CANCEL_EVENT true`<br />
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
