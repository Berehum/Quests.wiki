Quests allows you to configure basic options for the plugin. These can all be located in the `config.yml`.
## Categories enabled `options.categories-enabled`
Choose whether or not quests will be sorted into categories. If this is disabled, quests will be put into one big GUI instead, with categories only helping determine the order they are sorted.
```yaml
options:
  ...
  categories-enabled: true
```
## Trim gui size `options.trim-gui-size`
Choose whether or not the quests GUI will scale down (reduce the number of rows) so that there are not any empty rows.
```yaml
options:
  ...
  trim-gui-size: true
```
## Titles enabled `options.titles-enabled`
Choose whether or not titles will appear when starting / finishing quests.
```yaml
options:
  ...
  titles-enabled: true
```
## Quest started limit `options.quest-started-limit`
Choose the number of quests players can start at one time. This will include quests which have [**quest-specific autostart**](Creating-A-Quest-Or-Category#autostart-optionsautostart) enabled, however this value will be ignored if [global `quest-autostart`](#quest-autostart-questautostart) is enabled.
```yaml
options:
  ...
  quest-started-limit: 2
```
## Allow quest cancel `options.allow-quest-cancel`
Choose whether or not players can cancel quests themselves via command or by right-clicking in the GUI. If this is set to false, consider removing the right-click cancel instruction from the [global quest display configuration](Global-Configurations#global-quest-display-configuration).
```yaml
options:
  ...
  allow-quest-cancel: true
```
## Allow quest track `options.allow-quest-track`
Choose whether or not players can track quests themselves via command or by middle-clicking in the GUI. If this is set to false, consider removing the middle-click track instruction from the [global quest display configuration](Global-Configurations#global-quest-display-configuration).
```yaml
options:
  ...
  allow-quest-track: true
```
## Task type exclusions `options.task-type-exclusions`
Prevent Quests from allowing specific task type registrations from those bearing a specific name. This can be used if you have an incompatible plugin which causes a dependent task type to activate, thus potentially leading to errors.
```yaml
options:
  ...
  task-type-exclusions: []
```
**Example**
```yaml
options:
  ...
  task-type-exclusions:
   - "blockbreak"
   - "blockbreakcertain"
```
## Sounds `options.sounds`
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

**Example (1.9+)**

`ENTITY_PLAYER_LEVELUP:2:3` -> sound `ENTITY_PLAYER_LEVELUP` at pitch `2` with a volume of `3`.