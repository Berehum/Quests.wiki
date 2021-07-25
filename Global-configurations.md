**Global configurations** are intended to be used in place of **quest-specific configurations**. This helps reduce repetition across your configuration as you copy common elements from quest to quest, and also allows you to quickly propagate edits across quests.

## Global task configuration
A global task configuration will add configuration values to all tasks of a specified type.

For example (in `config.yml`),
```yaml
...
global-task-configuration:
  types:
    inventory:
      update-progress: true
...
```

This will add to ALL tasks configurations  with `type: inventory` across ALL quests the following: `update-progress: true`. **Please note, any errors coming from here will appear as if they are coming from individual quests.**

Quest-level configurations will override anything set here. To change this behaviour, modify the value `options.global-task-configuration-override` in config.

## Global quest display configuration
A global quest display configuration adds text to the display items of items in the GUI.

By default, this is already configured:
```yaml
global-quest-display:
  lore:
    append-not-started:
      - ""
      - "&eLeft Click &7to start this quest."
    append-started:
      - ""
      - "&aYou have started this quest."
      - "&eMiddle Click &7to track this quest."
      - "&eRight Click &7to cancel this quest."
    append-tracked:
      - ""
      - "&aYou are &etracking &athis quest."
      - "&eMiddle Click &7to stop tracking this quest."
      - "&eRight Click &7to cancel this quest."
```

![](https://i.imgur.com/l0FI5Ma.png)

If you do not want this, simply remove the section.