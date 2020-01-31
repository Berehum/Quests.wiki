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