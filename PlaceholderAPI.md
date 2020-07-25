# Placeholders
**Important:** the identifier for quests is `quests`, so all placeholders should be prefixed with `quests_`

|Placeholder|Description|
|---|---|
|`current_quest_amount`|Number of quests active|
|`current_quest_names`|List of names of active quests|
|`has_current_quest_<QUEST_ID>`|True/false if quest is active|
|`has_completed_quest_<QUEST_ID>`|True/false if quest is complete|
|`has_completed_before_quest_<QUEST_ID>`|True/false if quest has been completed at least once|
|`cooldown_time_remaining_<QUEST_ID>`|Formatted time on quest cooldown|
|`can_accept_quest_<QUEST_ID>`|True/false if quest can be accepted|
|`meets_requirements_<QUEST_ID>`|True/false if quest requirements are met|

# Placeholders 2.0 (todo: finish)
Placeholders in Quests may work slightly differently than what you may be used to. 

In Quests, you select a group of quests or certain quests, then access their properties. An example would be, obtaining the status of a specific quest: `%quests_quest:example1_completed%`. In that example, `quest:example1` **specifies** the quest and `completed` **accesses** its properties.

# For collections of quests/categories
**Important:** the identifier for the quests plugin is `quests`, so all placeholders should be prefixed with `quests_`.

**General placeholder structure: `%quests_<primary accessor>_<secondary accessor>%`.**

### Primary Accessors
|Accessor|Description|
|---|---|
|`all`|A collection of all quests.|
|`completed`|A collection of all currently completed quests.|
|`completedBefore`|A collection of all completed quests in the past. (This differs from the above in that restarting the quest would mean it's no longer 'completed').|
|`started`|A collection of all started quests.|
|`categories`|A collection of all categories.|

Simply specifying a group of quests will return the size of the collection in practice.

**For example,** using the placeholder `%quests_completed%` will return the amount of completed quests for the player.

### Secondary Accessors *(optional)*
|Accessor|Description|
|---|---|
|`list`|Lists the names of quests in the collection, seperated by commas.|
|`l`|*Alias to* `list`.|

**Example,** using the placeholder `%quests_started_list%` will return the names of started quests.

# For specific quests/categories
**Important:** the identifier for the quests plugin is `quests`, so all placeholders should be prefixed with `quests_`.

**General placeholder structure: `%quests_<specifier>_<accessor>%`.**
<table>
    <thead>
        <tr>
            <th>Layer 1</th>
            <th>Layer 2</th>
            <th>Layer 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4><table>
    <thead>
        <tr>
            <th>Layer 1</th>
            <th>Layer 2</th>
            <th>Layer 3</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>L1 Name</td>
            <td rowspan=2>L2 Name A</td>
            <td>L3 Name A</td>
        </tr>
        <tr>
            <td>L3 Name B</td>
        </tr>
        <tr>
            <td rowspan=2>L2 Name B</td>
            <td>L3 Name C</td>
        </tr>
        <tr>
            <td>L3 Name D</td>
        </tr>
    </tbody>
</table></td>
            <td rowspan=2>L2 Name A</td>
            <td>L3 Name A</td>
        </tr>
        <tr>
            <td>L3 Name B</td>
        </tr>
        <tr>
            <td rowspan=2>L2 Name B</td>
            <td>L3 Name C</td>
        </tr>
        <tr>
            <td>L3 Name D</td>
        </tr>
    </tbody>
</table>

### Primary Accessors
|Specifier|Description|
|---|---|
|`quest:<quest id>`|Refrences a specific quest.|
|`category:<category id>`|Refrences a specific category.|
|`q:<quest id>`|*Alias to* `quest:<quest id>`.|
|`c:<category id>`|*Alias to* `c:<category id>`.|

Simply specifying a group of quests will return the size of the collection in practice.

**For example,** using the placeholder `%quests_completed%` will return the amount of completed quests for the player.

### Secondary Accessors *(only after refrencing a Quest)*
|Accessor|Description|
|---|---|
|`started`|Whether or not the quest is started.|
|`completed`|Whether or not the quest is completed.|
|`completedBefore`|Whether or not the quest has been completed in the past.|
|`completionDate`|Date of completion in format day/month/year.|
|`cooldown`|Cooldown time measured in seconds.|
|`canAccept`|True/false on whether or not the quest can be started.|
|`meetsRequirements`|True/false on whether or not required quests are done.|
|`task:<task id>`|Refrences a specific task in the quest.|

### Tertiary Accessors *(only after refrencing a Task in a Quest)*
|Accessor|Description|
|---|---|
|`progress`|The raw value of the progress.|
|`completed`|Whether or not the task is completed.|

### Secondary Accessors *(only after refrencing a Category)*
|Accessor|Description|
|---|---|
|`all`|A collection of all quests in category.|
|`completed`|A collection of all currently completed quests in category.|
|`completedBefore`|A collection of all completed quests in category in the past.|
|`started`|A collection of all started quests in category.|

### Tertiary Accessors *(only after refrencing a collection in a Category)*
|Accessor|Description|
|---|---|
|`list`|Lists the names of quests in the collection, seperated by commas.|
|`l`|*Alias to* `list`.|

**Example,** using the placeholder `%quests_started_list%` will return the names of started quests.
