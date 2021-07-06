#### The default configuration can be found [here](https://github.com/LMBishop/CommandToItem/blob/master/src/main/resources/config.yml).
# Fields
### Valid fields for each item
Field|Required|Notes|Minecraft Version|Example
:--|:--|:--|:--|:--
`name`|✅|Supports colour.|-|[Jump](#name-return)
`item`|✅|Full list of supported items [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).|-|[Jump](#item-return)
`lore`|❌|Supports colour.|1.8+|[Jump](#lore-return)
`enchantments`|❌|For 1.13+, you must use the namespaced enchantment name (see example) in the format *"{namespace}:{name}:{level}"*. For pre-1.13, you must use the spigot name (list [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)) in the format *"{name}:{level}"*.|1.8+|[Jump](#enchantments-return)
`itemflags`|❌|Full list of supported itemflags [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html).|1.8+|[Jump](#itemflags-return)
`unbreakable`|❌|-|1.13+|[Jump](#unbreakable-return)
`attributemodifiers`|❌|The UUID should always be specified otherwise the server will randomly generate one on each restart causing items already existing in the world to not be recognised by the plugin. Full list of attributes [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/Attribute.html) and operations [here](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html).|1.13+|[Jump](#attributemodifiers-return)
`custommodeldata`|❌|-|1.14+|[Jump](#custommodeldata-return)
### Config layout
```yaml
items:
  super-cool-item: # item ID - must be unique
    name: "&6&lSuper Cool Stick"
    item: STICK
    lore: 
     - "&7Really cool lore."
    # field4: value4
    # etc.
    on-use:
      commands: 
        - "kill %player%"
      cooldown: 25
      # on-use.field3: value3
      # etc.
  # super-cool-item-2: ...
```
# Examples
#### `name` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    name: "&2&lSuper Cool Name"
    ...
```
#### `item` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    item: "WHEAT"
    ...
```
#### `lore` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    lore:
     - "Line 1"
     - "Line 2"
    ...
```
#### `enchantments` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
                  # (pre-1.13) USE SPIGOT NAMES -> format "{enchantment}:{level}" -> https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html
    enchantments: # (1.13+) USE VANILLA NAMES -> namespace for vanilla enchantments is "minecraft" -> format "{namespace}:{enchantment}:{level}"
      - "minecraft:infinity:1"
    ...
```
#### `itemflags` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    itemflags:
     - "HIDE_ATTRIBUTES"
    ...
```
#### `unbreakable` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    unbreakable: true
    ...
```
#### `attributemodifiers` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    attributemodifiers:
      - attribute: GENERIC_MOVEMENT_SPEED
        modifier:
          uuid: "49dc07dc-bfdb-4dc7-85d3-66ef52b51858"
          name: "generic.movementSpeed"
          operation: ADD_NUMBER
          amount: 0.03
          equipmentslot: HAND
      - attribute: GENERIC_MOVEMENT_SPEED
        modifier:
          uuid: "e22513cf-b15f-4443-9e2f-103c0ff9731b"
          name: "generic.movementSpeed"
          operation: ADD_NUMBER
          amount: 0.01
          equipmentslot: OFF_HAND
    ...
```
#### `custommodeldata` [(return)](#valid-fields-for-each-item)
```yaml
items:
  item-id:
    custommodeldata: 12345
    ...
```