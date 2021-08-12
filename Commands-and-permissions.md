## Commands

* **/quests [or /q]** - opens quest GUI
* **/quests help** - view help screen for quests commands
* **/quests started** - view a menu of started quests
* **/quests random [category]** - start a random quest [in a random category]
* **/quests q/quest <questid> <start|track|cancel>** - start quest directly by ID.
* **/quests c/category <categoryid>** - open category directly by ID.
* **/quests a/admin** - view help for admins
    * **/quests a/admin opengui** - view help for opengui
        * **/quests a/admin opengui q/quest <player>** - forcefully open quests GUI for player (bypassing quests.command permission)
        * **/quests a/admin opengui c/category <player> <categoryid>** - forcefully open category by ID for player (bypassing quests.command permission)
    * **/quests a/admin moddata** - view help for opengui
        * **/quests a/admin moddata fullreset <player>** - fully clear a players data file
        * **/quests a/admin moddata reset <player> <questid>** - clear a players data for a specifc quest
        * **/quests a/admin moddata start <player> <questid>** - start a quest for a player
        * **/quests a/admin moddata complete <player> <questid>** - complete a quest for a player
        * **/quests a/admin moddata random <player> [category]** - start a random a quest for a player [in a category]
        * *These commands modify quest progress for players. Use them cautiously. Changes are irreversible.*
    * **/quests a/admin types [type]** - view activated task types, and information on a specific one.
    * **/quests a/admin info [quest]** - view loaded quests, and information on a specific one.
    * **/quests a/admin items [import <id>]** - view registered quest items.
    * **/quests a/admin reload** - reload Quests.
    * **/quests a/admin config** - see config problems.
    * **/quests a/admin update** - check for updates.
    * **/quests a/admin wiki** - get a link to the wiki.
    * **/quests a/admin about** - view plugin information.

## Permissions
* `quests.command` - for basic commands
* `quests.command.random` - for starting a random quest
* `quests.admin` - for admin commands

The following are dependent on specific quests & categories:

* `quests.category.<category>` - permission to start quests within `<category>`, if `permission-required` for the category is set to `true`
* `quests.quest.<quest-id>` - permission to start quest `<quest-id>`, if `permission-required` for the quest is set to `true`

The following are dependent on your configuration:

* `quests.limit.<limit-group>` - permission to start a configured amount of quests for members of this limit group
