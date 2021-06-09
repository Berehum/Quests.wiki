This shows you how to lay out the [task types](https://github.com/LMBishop/Quests/wiki/Task-Types) in the config. This should be under the `tasks` section in the quest. _Make sure indentation is correct with the YAML file!_

**Note:** This list will not contain task types which were written by someone else. [Click here](https://github.com/LMBishop/Quests/wiki/Task-Types) to see the task types which come with the plugin.
## `blockplace`
Place a set amount of blocks.
```yaml
building:
  type: "blockplace"
  amount: 10                            # amount of blocks to be placed
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## `blockplacecertain`
Place a set amount of a specific block.
```yaml
buildingstone:
  type: "blockplacecertain"
  amount: 10                            # amount of blocks to be placed
  block: STONE                          # name of block (can be id or minecraft name)
  data: 1                               # (OPTIONAL) data code
  reverse-if-broken: false              # (OPTIONAL) if true, blocks of same type broken will reverse progression (prevents silk-touch exploit)
  use-similar-blocks: false             # (OPTIONAL) if true, this will ignore orientation of doors, logs etc.
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
**Alternative layout**
```yaml
buildingmultiple:
  type: "blockplacecertain"
  amount: 10                            # amount of blocks to be placed
  blocks:                               # name of blocks which will count towards progress
   - STONE
   - GOLD_ORE                           
  reverse-if-broken: false              # (OPTIONAL) if true, blocks of same type broken will reverse progression (prevents silk-touch exploit)
  use-similar-blocks: false             # (OPTIONAL) if true, this will ignore orientation of doors, logs etc.
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## blockbreak
```yaml
mining:
  type: "blockbreak"
  amount: 10                            # amount of blocks to be broken
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## blockbreakcertain
```yaml
miningstone:
  type: "blockbreakcertain"
  amount: 10                            # amount of blocks to be brkoen
  block: STONE                          # name of block (can be id or minecraft name)
  data: 1                               # (OPTIONAL) data code 
  reverse-if-placed: false              # (OPTIONAL) if true, blocks of same type placed will reverse progression (prevents silk-touch exploit)
  check-coreprotect: false              # (OPTIONAL) if true and CoreProtect is present, the plugin will check its logs for player placed blocks
  check-coreprotect-time: 3600          # (OPTIONAL) time in seconds for the maximum logging period to check
  use-similar-blocks: false             # (OPTIONAL) if true, this will ignore orientation of doors, logs etc.
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
**Alternative layout**
```yaml
miningmultiple:
  type: "blockbreakcertain"
  amount: 10                            # amount of blocks to be placed
  blocks:                               # name of blocks which will count towards progress
   - STONE
   - GOLD_ORE                           
  reverse-if-broken: false              # (OPTIONAL) if true, blocks of same type broken will reverse progression (prevents silk-touch exploit)
  check-coreprotect: false              # (OPTIONAL) if true and CoreProtect is present, the plugin will check its logs for player placed blocks
  check-coreprotect-time: 3600          # (OPTIONAL) time in seconds for the maximum logging period to check
  use-similar-blocks: false             # (OPTIONAL) if true, this will ignore orientation of doors, logs etc.
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## mobkilling
```yaml
mobkilling:
  type: "mobkilling"
  amount: 10                            # amount of mobs to be killed
  hostile: true                         # (OPTIONAL) whether or not the mob is hostile - default: both
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## mobkillingcertain
```yaml
mobkillingblaze:
  type: "mobkillingcertain"
  amount: 10                            # amount of mobs to be killed
  mob: BLAZE                            # name of mob
  name: &cInferno                       # (OPTIONAL) this only allows blazes called "&cInferno" - default: any name
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
**Alternative layout**
```yaml
mobkillingblazemultiple:
  type: "mobkillingcertain"
  amount: 10                            # amount of mobs to be killed
  mob: BLAZE                            # name of mob
  names:                                # (OPTIONAL) this only allows blazes called "&cInferno" OR "&6Furnace" - default: any name
   - "&cInferno"
   - "&6Furnace"
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## dealdamage
```yaml
dealdamage:
  type: "dealdamage"
  amount: 100                           # amount of damage inflicted (HP)
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## fishing
```yaml
fishing:
  type: "fishing"
  amount: 10                            # amount of fish caught
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## playerkilling
```yaml
playerkilling:
  type: "playerkilling"
  amount: 10                            # amount of players killed
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## walking
```yaml
walking:
  type: "walking"
  distance: 1000                        # distance in block travelled
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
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
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
**Alternative layout**
```yaml
beef:
  type: "inventory"
  item:                                 # SPECIFIC item with name and lore
    name: "&cSpecial Beef"
    type: "RAW_BEEF"
    lore:
     - "&7This is a special type of beef"
  amount: 8                             # amount of item needed
  data: 0                               # (OPTIONAL) data code
  remove-items-when-complete: false     # (OPTIONAL) take the items away from the player on completion - default: false
  update-progress: false                # (OPTIONAL) update the progress in the GUI - (may cause unnessecary saves to disk)
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## enchanting
```yaml
enchanting:
  type: "enchanting"
  amount: 5                             # amount of items enchanted
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## expearn
```yaml
expearn:
  type: "expearn"
  amount: 20                            # amount of experience earned
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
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
## distancefrom
```yaml
distancefrom:
  type: "distancefrom"
  x: 0                                  # x position
  y: 0                                  # y position
  z: 0                                  # z position
  world: world                          # name of world
  distance: 10                          # required distance from coordinates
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
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## brewing
```yaml
brewing:
  type: "brewing"
  amount: 10                            # amount of potions brewed
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## milking
```yaml
milking:
  type: "milking"
  amount: 10                            # amount of cows milked
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## shearing
```yaml
shearing:
  type: "shearing"
  amount: 10                            # amount of sheep sheared
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## taming
```yaml
taming:
  type: "taming"
  amount: 10                            # amount of mobs tamed
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## permission
```yaml
permission:
  type: "permission"
  permission: "some.permission.name"    # permission required to be marked as complete
```
## command
```yaml
command:
  type: "command"
  command: "help"                       # command to execute
  ignore-case: true                     # (OPTIONAL) ignore capitalisation  - default: false
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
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
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
**Alternative layout**
```yaml
beef:
  type: "citizens_deliver"
  npc-name: "Gerald"                    # name of NPC
  item:                                 # SPECIFIC item with name and lore
    name: "&cSpecial Beef"
    type: "RAW_BEEF"
    lore:
     = "&7This is a special type of beef"
  amount: 8                             # amount of item needed
  data: 0                               # (OPTIONAL) data code
  remove-items-when-complete: false     # (OPTIONAL) take the items away from the player on completion - default: false
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## citizens_interact
```yaml
citizensinteract:
  type: "citizens_interact"
  npc-name: "Gerald"                    # name of NPC
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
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
  level: 1                              # (OPTIONAL) the exact level the mob must be for it to count
  min-level: 1                          # (OPTIONAL) the minimum level the mob must be for it to count
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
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
  placeholder: "%player_name%"          # placeholder string
  evaluates: "fatpigsarefat"            # what it should evaluate as to be marked as complete
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
**Alternative layout**
```yaml
papieval:
  type: "placeholderapi_evaluate"
  placeholder: "%player_empty_slots%"   # placeholder string
  evaluates: "20"                       # number to compare to
  operator: "GREATER_THAN"              # (OPTIONAL) numerical operator, "evaluates" MUST be an integer
                                        #            valid operators: GREATER_THAN, LESS_THAN, 
                                        #            GREATER_THAN_OR_EQUAL_TO, LESS_THAN_OR_EQUAL_TO
  worlds:                               # (OPTIONAL) restrict to certain worlds
   - "world"
```
## essentials_balance
```yaml
essentialsbalance:
  type: "essentials_balance"
  amount: 1000                          # amount of money to reach
```
## essentials_moneyearn
```yaml
essentialsbalance:
  type: "essentials_moneyearn"
  amount: 1000                          # amount of money to earn
```
## shopguiplus_buycertain
```yaml
shopguiplusbuy:
  type: "shopguiplus_buycertain"
  id: "item_id"                         # shopgui+ id of item to buy
  amount: 1000                          # amount of thing to buy
```
## shopguiplus_sellcertain
```yaml
shopguiplussell:
  type: "shopguiplus_sellcertain"
  id: "item_id"                         # shopgui+ id of item to sell
  amount: 1000                          # amount of thing to sell
```