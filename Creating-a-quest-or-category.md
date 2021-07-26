***

### 🗑️ ***This page is subject to removal***
*This page has been superseded, is unmaintained, or is not required. The information contained here may be inaccurate or incomplete.*

***

Each file inside the 'quests' subfolder represents a single quest. The name of the file represents the quest ID and MUST be alphanumeric (excluding the .yml extension)

To see an example, follow this [link](https://github.com/LMBishop/Quests/blob/master/src/main/resources/quests/example1.yml).

Jump to section:
- [Quest ID](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#quest-id)
- [Tasks](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#tasks-tasks)
- [Display](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#display-display)
  - [Display name](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#name-displayname)
  - [Display lore (normal)](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#lore-normal-displaylore-normal)
  - [Display lore (started)](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#lore-started-displaylore-started)
  - [Display type](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#type-displaytype)
- [Rewards](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#rewards-rewards)
- [Start string](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#start-string-startstring)
- [Reward string](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#reward-string-rewardstring)
- [Placeholders](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#placeholders-placeholders)
- [Options](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#options-options)
  - [Category](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#category-optionscategory)
  - [Requires](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#requires-optionsrequires)
  - [Permission required](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#permission-required-optionspermission-required)
  - [Repeatable](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#repeatable-optionsrepeatable)
  - [Cooldown](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#cooldown-optionscooldown)
  - [Sort order](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#sort-order-optionssort-order)
  - [Autostart](https://github.com/LMBishop/Quests/wiki/Creating-A-Quest-Or-Category#autostart-optionsautostart)

## Quest ID
The quest ID is the name of the file (excluding .yml extension) and must alphanumeric and unique. This ID is used as the reference in commands, players' quest progress file and in placeholders.
## Tasks (`tasks`)
Tasks are the things the player must do to complete the quest. Simalar to quest IDs, there are task IDs. They can be identical to the quest ID but must be unique to each other.

For help on adding the tasks, refer to [this page](https://github.com/fatpigsarefat/Quests/wiki/Task-Configuration-Layout)
## Display (`display`)
This is the item which will be shown to the player in the quest GUI.
### Name (`display.name`)
The name of the item.
```yaml
display:
  name: "&cExample I (Single Task)"
```
### Lore-normal (`display.lore-normal`)
The lore (description) of the item as seen if the quest is not started.
```yaml
display:
  ...
  lore-normal:
    - "&cThis category is designed to show you the different"
    - "&cattributes a quest can have."
    - ""
    - "&7This quest requires you to:"
    - "&7 - Break &f30 blocks&7."
    - ""
    - "&7Rewards:"
    - "&7 - &f10 &7diamonds."
```
### Lore-started (`display.lore-started`)
The lore (description) of the item which is appended to `lore-normal` if the quest is started. This is a good place to put progression details. To get the progression of a player in a task, do `{TASKID:progress}` and replace `TASKID` with the ID of the task you want to get the progress for. Alternatively, you can do `{TASKID:complete}` to get if the task is complete.

```yaml
display:
  ...
  lore-started:
    - ""
    - "&7Your current progression:"
    - "&7 - &f{mining:progress}&7/30 blocks broken."
```
### Type (`display.type`)
The type (material name) of item.

```yaml
display:
  ...
  type: "WOODEN_PICKAXE"
```
## Rewards (`rewards`)
**Optional.** This is a list of commands which will be executed when the player completes the quest. You can use `{player}` and the player's name will be substituted in place.

```yaml
rewards:
  - "give {player} diamond 10"
```
## Start String (`startstring`)
**Optional.** This is a list of messages which will be sent to the player when they start the quest. This is useful for telling the player their objectives.

```yaml
startstring:
 - " &8- &7You must break 30 blocks."
```
## Reward String (`rewardstring`)
**Optional.** This is a list of messages which will be sent to the player when they complete the quest. This is useful for telling the player their rewards.

```yaml
rewardstring:
 - " &8- &7You have received 10 dimaonds."
```
## Placeholders (`placeholders`)
**Optional.** This is a set of placeholders which can be accessed using PlaceholderAPI. To get the progressof a player in a task, do `{TASKID:progress}` and replace `TASKID` with the ID of the task you want to get the progress for. Alternatively, you can do `{TASKID:complete}` to get if the task is complete.

```yaml
placeholders:
  description: "&7Break &f30 blocks &7of any type."
  progress: " &8- &f{mining:progress}&7/30 broken"
```

These placeholders will be called using PlaceholderAPI. A guide utilising this feature has been written [here](https://github.com/LMBishop/Quests/wiki/Quest-Progress-in-Scoreboard).
## Options (`options`)
This section defines quest-specific options.
### Category (`options.category`)
**Optional.** The category the quest will be in. You should put the ID of the category here.


```yaml
options:
  ...
  category: "example"
```
### Requires (`options.requires`)
**Optional.** List of Quest IDs the player must complete before being able to start this quest.

```yaml
options:
  ...
  requires:
   - "quest-id"
```
### Permission required (`options.permission-required`)
**Optional.** Whether or not the quest should require a permission to start. The permission will be `quests.quest.<id>`.

```yaml
options:
  ...
  permission-required: false
```
### Repeatable (`options.repeatable`)
**Optional.** States if the quest can be replayed or not.

```yaml
options:
  ...
  repeatable: false
```
### Cooldown (`options.cooldown`)
**Optional.** A place where a cooldown between quest completion and being able to replay it.

```yaml
options:
  ..
  cooldown:
    enabled: true
    time: 1440     # minutes
```
### Sort-order (`options.sort-order`)
**Optional.** How the plugin sorts the quests in the GUI, lower numbers come first.

```yaml
options:
  ..
  sort-order: 1
```
### Autostart (`options.autostart`)
**Optional.** Whether or not the quest should automatically be started. This is similar to enabling quest autostart for the entire plugin, but specific only to this quest, meaning it cannot be cancelled and counts towards the players quest started limit.

```yaml
options:
  ..
  autostart: true
```
# Example of a category
### Information
Categories are stored in the main file (config.yml).
### Layout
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