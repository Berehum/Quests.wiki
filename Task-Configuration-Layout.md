This shows you how to lay out the [task types](https://github.com/fatpigsarefat/Quests/wiki/Task-Types) in the config. This should be under the `tasks` section in the quest. _Make sure indentation is correct with the YAML file!_

Note: This list may not contain all task types. It will certantly not include third-party task types. [Click here](https://github.com/fatpigsarefat/Quests/wiki/Task-Types) to view all task types!
## blockplace
```yaml
building:
  type: "blockplace"
  amount: 10                            # amount of blocks to be placed
```
## blockplacecertain
```yaml
buildinggrass:
  type: "blockplacecertain"
  amount: 10                            # amount of blocks to be placed
  block: 17                             # name of block (can be id or minecraft name)
  data: 1                               # (OPTIONAL) data code - this makes spruce logs
  reverse-if-broken: false              # (OPTIONAL) if true, blocks of same type broken will reverse progression (prevents silk-touch exploit)
  use-similar-blocks: false             # (OPTIONAL) if true, this will ignore orientation of doors, logs etc.
```
## blockbreak
```yaml
mining:
  type: "blockbreak"
  amount: 10                            # amount of blocks to be broken
```
## blockbreakcertain
```yaml
mininggrass:
  type: "blockbreakcertain"
  amount: 10                            # amount of blocks to be brkoen
  block: 95                             # name of block (can be id or minecraft name)
  data: 14                              # (OPTIONAL) data code - this makes red stained glass
  reverse-if-placed: false              # (OPTIONAL) if true, blocks of same type placed will reverse progression (prevents silk-touch exploit)
  use-similar-blocks: false             # (OPTIONAL) if true, this will ignore orientation of doors, logs etc.
```
## mobkilling
```yaml
mobkilling:
  type: "mobkilling"
  amount: 10                            # amount of mobs to be killed
  hostile: true                         # (OPTIONAL) whether or not the mob is hostile - default: both
```
## mobkillingcertain
```yaml
mobkillingblaze:
  type: "mobkillingcertain"
  amount: 10                            # amount of mobs to be killed
  mob: BLAZE                            # name of mob
  name: &cInferno                       # (OPTIONAL) this only allows blazes called "&cInferno" - default: any name
```
## dealdamage
```yaml
dealdamage:
  type: "dealdamage"
  amount: 100                           # amount of damage inflicted (HP)
```
## fishing
```yaml
fishing:
  type: "fishing"
  amount: 10                            # amount of fish caught
```
## playerkilling
```yaml
playerkilling:
  type: "playerkilling"
  amount: 10                            # amount of players killed
```
## walking
```yaml
walking:
  type: "walking"
  distance: 1000                        # distance in block travelled
```
## inventory
```yaml
beef:
  type: "inventory"
  item: RAW_BEEF                        # name of item (can be id or minecraft name)
  amount: 8                             # amount of item needed
  data: 0                               # (OPTIONAL) data code
  remove-items-when-complete: false     # (OPTIONAL) take the items away from the player on completion - default: false
  update-progress: false                # (OPTIONAL) update the progress in the GUI - (may cause unnessecary saves to disk)
```
## enchanting
```yaml
enchanting:
  type: "enchanting"
  amount: 5                             # amount of items enchanted
```
## expearn
```yaml
expearn:
  type: "expearn"
  amount: 20                            # amount of experience earned
```
## position
```yaml
position:
  type: "position"
  x: 0                                  # x position
  y: 0                                  # y position
  z: 0                                  # z position
  world: world                          # name of world
  distance-padding: 10                  # (OPTIONAL) padding zone in meters/blocks - this will allow within 10 blocks of 0, 0, 0 - default = 0
```
## playtime
```yaml
playtime:
  type: "playtime"
  minutes: 10                           # amount of minutes played
```
## breeding
```yaml
breeding:
  type: "breeding"
  amount: 5                             # amount of animals bred
```
## brewing
```yaml
brewing:
  type: "brewing"
  amount: 10                            # amount of potions brewed
```
## milking
```yaml
milking:
  type: "milking"
  amount: 10                            # amount of cows milked
```
## shearing
```yaml
shearing:
  type: "shearing"
  amount: 10                            # amount of sheep sheared
```
## taming
```yaml
taming:
  type: "taming"
  amount: 10                            # amount of mobs tamed
```
## permission
```yaml
permission:
  type: "permission"
  permission: "some.permission.name"    # permission required to be marked as complete
```
## citizens_deliver
```yaml
citizensdeliver:
  type: "citizens_deliver"
  npc-name: "Gerald"                    # name of NPC
  item: RAW_BEEF                        # name of item (can be id or minecraft name)
  amount: 8                             # amount of item needed
  data: 0                               # (OPTIONAL) data code
  remove-items-when-complete: false     # (OPTIONAL) take the items away from the player on completion - default: false
```
## citizens_interact
```yaml
citizensinteract:
  type: "citizens_interact"
  npc-name: "Gerald"                    # name of NPC
```
## askyblock_level
```yaml
askyblock:
  type: "askyblock_level"
  level: 10                             # island level needed
```
## uskyblock_level
```yaml
uskyblock:
  type: "uskyblock_level"
  level: 10                             # island level needed
```
## mythicmobs_killing
```yaml
mythicmobs:
  type: "mythicmobs_killing"
  amount: 1                             # amount of mobs to be killed
  name: "SkeletalKnight"                # internal name of mob (name in config - NOT display name)
```
## bentobox_level
```yaml
bentobox:
  type: "bentobox_level"
  level: 20                             # minimum island level needed
```
## iridiumskyblock_value
```yaml
iridiumskyblock:
  type: "iridiumskyblock_value"
  value: 20                             # minimum island value needed
```
## placeholderapi_evaluate
```yaml
papieval:
  type: "placeholderapi_evaluate"
  placeholder: "%player_name%"           # placeholder string
  evaluates: "fatpigsarefat"             # what it should evaluate as to be marked as complete
```