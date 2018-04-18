# Example of a quest
More details below!
```yaml
# Everything inside of this section is a quest
quests:
  # This is the quest ID ("example"). This MUST be unique against all other quest IDs.
  example1:
    # Everything inside of this section defines tasks the player must complete to progress.
    tasks:
      # This is the task ID ("mining"). This can share the same name as the quest ID but MUST be unique with all other task IDs in the same quest.
      mining:
        # This defines what type of task this is. In this instance, it is "blockbreak" (breaking blocks)
        # NOTE: guides to set up each type of task is on the plugin page!
        type: "blockbreak"
        # This defines the amount of blocks which need to be broken
        amount: 30
      # You can have multiple tasks for each quest (example further down).
      building:
        type: "blockplace"
        amount: 30
    # Everything inside of this section defines the display item.
    display:
      # This is the name of the item. This allows color codes.
      name: "&cExample I (Single Task)"
      # This is the lore of the item if the player has not started the quest. This allows color codes and task/player placeholders.
      lore-normal:
      - "&cThis category is designed to show you the different"
      - "&cattributes a quest can have."
      - ""
      - "&7This quest requires you to:"
      - "&7 - Break 30 blocks."
      - ""
      - "&7Rewards:"
      - "&7 - 10 diamonds."
      # This lore will be appended to the bottom of the above lore when the player starts their quest.
      # To get the players progress through a task, use {TASKID:progress}  and replace TASKID with the ID of the task.
      lore-started:
      - ""
      - "&7Your current progression:"
      - "&7 - {mining:progress}/30 blocks broken."
      - "&7 - {building:progress}/30 blocks placed."
      # This is the material of the item. It is recommended to stick to bukkit names.
      type: "WOOD_PICKAXE"
    # List all commands to be executed by the server when the player completes the quest. Use {player} to get the players name.
    rewards:
     - "give {player} diamond 10"
    rewardstring:
     - ' &8* &c10 diamonds &7added to your inventory.'
    # Everything inside this section define quest-specific options
    options:
      # This is the category for the quest, it will appear under the "examples" category. Categories can be disabled.
      category: "examples"
      # Set the quest IDs of required quests here, leave empty if none.
      requires:
       - ""
      # Set if the quest can be repeated after being completed for the first time.
      repeatable: false
      # Define the cooldown on quests. The above (repeatable) must be true for this to take effect.
      cooldown:
        # If true, players will have to wait between repeating quests.
        enabled: true
        # Time (in minutes)
        time: 1440
```
This is a quest which requires 30 blocks to be placed and broken and in return the player will get 10 diamonds.
## Quest ID
The quest ID must be unique. In this case, the quest ID is `example1`.
## Tasks
Tasks are the things the player must do to complete the quest. Simalar to quest IDs, there are task IDs. They can be identical to the quest ID but must be unique to each other.

For help on adding the tasks, refer to [this page](https://github.com/fatpigsarefat/Quests/wiki/Task-Configuration-Layout)
## Display
This is the item which will be shown to the player in the quest GUI.
### Name
The name of the item.
### Lore-normal
The lore (description) of the item as seen if the quest is not started.
### Lore-started
The lore (description) of the item which is appended to `lore-normal` if the quest is started. This is a good place to put progression details. To get the progression of a player in a task, do `{TASKID:progress}` and replace `TASKID` with the ID of the task you want to get the progress for. Alternatively, you can do `{TASKID:complete}` to get if the task is complete.
### Type
The type (material name) of item.
## Rewards (optional)
This is a list of commands which will be executed when the player completes the quest. You can use `{player}` and the player's name will be substituted in place.

_This section is optional, meaning it can be removed safely._
## Reward String (optional)
This is a list of messages which will be sent to the player when they complete the quest. This is useful for telling the player their rewards.

_This section is optional, meaning it can be removed safely._
## Options
This section defines quest-specific options.
### Category
The category the quest will be in. You should put the ID of the category here.
### Requires (optional)
List of Quest IDs the player must complete before being able to start this quest.

_This section is optional, meaning it can be removed safely._
### Repeatable
States if the quest can be replayed or not.
### Cooldown
A place where a cooldown between quest completion and being able to replay it.
# Example of a category
```yaml
# Everything below is a category
categories:
  # ID of category, must be unique.
  examples:
    # Display item to be shown to player.
    display:
      name: "&cExample Quests"
      lore:
      - "&7This category contains example quests"
      - "&7which are commented in the config."
      - "&7The comments should guide you with"
      - "&7how the config works."
      - ""
      - "&cIt is highly recommended you read this"
      - "&csection and all the comments so you can"
      - "&cmake the most of this plugin."
      type: "327"
```
## Category ID
ID of category, this is the text you should enter when putting quests inside a category.
## Display
### Name
The name of the item.
### Lore
The lore (description) of the item.
### Type
The type (material name/id) of item.