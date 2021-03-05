Quests supports adding custom UI items to the category menu & the quest menu.

This can be done in the `config.yml`:

```yaml
custom-elements:
  "categories": # apply to the categories menu (the main menu by default)
    0:   # <--- slot 1, note the slots start from 0! so 0 = slot 1 in this case
      display:
        name: "&cExample Custom Item (slot 1)"
        lore:
          - "&7This is a custom item which can be added"
          - "&7to your menus. This is purely cosmetic."
        type: "DIAMOND_BLOCK"
    1:
      display:
        name: "&cExample Custom Item (slots 2 - 5)"
        lore:
          - "&7This is a custom item which can be added"
          - "&7to your menus, but in slot 2 and repeated"
          - "&73 times."
          - "&7This is purely cosmetic."
        type: "NETHERRACK"
      repeat: 3 # repeats for 3 more slots
```

These custom elements take precedence over quest items, as quests and categories will fill empty slots once all the custom items have been set.

![](https://i.imgur.com/XG0upMB.png)

To add a custom item within the quest menu itself, you must specify the category, or if categories are disabled you can specify "quests" instead:
```yaml
custom-elements:
  "c:<category-name>": # apply to <category-name> menu
    ...
  "quests": # apply to whole quests menu if categories are disabled
    ...
```