Этот активатор срабатывает при телепортации игрока (баккит-событие `PlayerTeleportEvent`).

Чтобы создать активатор надо воспользоваться командой:

`/reactions activator <ИмяАктиватора> create TELEPORT [cause:<TeleportCause>] [world:<Мир>]`

Также доступен алиас `TP`.

### Параметры
#### `[cause:<TeleportCause>]`
Значение `PlayerTeleportEvent.TeleportCause` (например `COMMAND`, `PLUGIN`, `ENDER_PEARL`, `CHORUS_FRUIT`, `NETHER_PORTAL`, `END_PORTAL`, `SPECTATE` и т.д.) - причина телепортации, на которую должен реагировать активатор. Если не указана - реагирует на любую причину
#### `[world:<Мир>]`
Мир назначения телепортации. Если не указан - реагирует на телепортацию в любой мир

### Локальные плейсхолдеры
#### `%[loc_to]`
Локация, в которую телепортируется игрок (ссылается на тот же объект, что и `%[location_to]`)
#### `%[location_to]`
Локация, в которую телепортируется игрок, как объект - поддерживает обращение к отдельным полям через двоеточие: `%[location_to:x]`, `%[location_to:y]`, `%[location_to:z]`, `%[location_to:world]`, `%[location_to:yaw]`, `%[location_to:pitch]`
