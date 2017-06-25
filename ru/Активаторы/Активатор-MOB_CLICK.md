Активатор MOB_CLICK выполняется когда игрок кликает правой кнопкой мыши по мобу. Для указания определенного моба, можно использовать имя. Если Вы используете какой-то плагин, который создает NPC на сервере, то можно использовать тип моба - PLAYER и его имя для привязки активатора к данному NPC.

 
`/react add MOB_CLICK <ИмяАктиватора> type:`[`<ТипСущности>`](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html)` name:<ИмяМоба>`
 
#### Пример:
`/react add MOB_CLICK SuperCowClick name:{&6Бурёнка} type:COW`