Quests allows you to configure basic options for the plugin. These can all be located in the `config.yml`.

## Sounds
Quests can play sounds for specific events. 
```yaml
options:
  ...
  sounds:
    quest-start: "ENTITY_PLAYER_LEVELUP:2:3"
    quest-cancel: "UI_TOAST_OUT:2:3"
    quest-complete: "UI_TOAST_CHALLENGE_COMPLETE:1.25:3"
    gui:
      open: "ITEM_BOOK_PAGE_TURN:1:3"
      interact: "ITEM_BOOK_PAGE_TURN1:3"
```
To define a sound, choose one from [this list](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html) (1.9+) or [this list](https://helpch.at/docs/1.8.8/index.html?org/bukkit/Sound.html) (1.8).

To not have a sound play, you can leave the string blank (i.e `""`), for example:
```yaml
options:
  ...
  sounds:
    quest-start: ""
```
You can choose a specific pitch and volume by including them in the following format `SOUND:PITCH:VOLUME`. Note that the pitch is any float between 0.5 and 2 (inclusively), and the volume must be greater than 0. The volume only changes how far out the sound can be heard by the player, not the actual volume played back on the client.

**Examples (1.9+):**

`ENTITY_PLAYER_LEVELUP:2:3` -> sound `ENTITY_PLAYER_LEVELUP` at pitch `2` with a volume of `3`.