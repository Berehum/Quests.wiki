Categories are stored in `categories.yml`. On older versions of Quests they were stored in the main `config.yml`; quests will read categories from `config.yml` if a `categories.yml` file is not present. 

### Layout
```yaml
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
      type: "GRASS_BLOCK"
    permission-required: false
```
## Category ID
ID of category, this is the text you should enter when putting quests inside a category.
## Display (`display`)
### Name (`display.name`)
The name of the item.
### Lore (`display.lore`)
The lore (description) of the item.
### Type (`display.type`)
The type (material name/id) of item.
## Permission required (`permission-required`)
If permission is needed to open this category, or start quests within it. This permission will follow this format: `quests.category.<category>`.