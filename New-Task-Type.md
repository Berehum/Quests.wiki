***

### 🔨 ***This page is under construction***

***

The following information is for developers who are interested in integrating Quests into their own plugin.

## How quests work
Quests are a set of tasks which the player must complete in return for a reward. The **task** the player must complete depends on the **task type**, and how it is configured. When quests are loaded from the config, they are registered to each task type the quest contains.

## What is a task type anyway?
**The role of a task type is to handle the progress of tasks within quests which registered with your type.**

How a task type handles the progress differs with each one. For example, a `blockbreak` task type may increase the progress whenever a block is broken, or a `position` task type may flag the quest as completed when a player is near a defined location.

How a task type works generally follows this format:
1. Listen for related event
2. Iterate over every quest registered to the task type
3. Check if the player has started the quest
4. Iterate over each task of the quest
5. If the task is incomplete, increment the progress according to criteria
6. Mark the task as complete if over threshold

Quests handles the completion of all tasks within a quest and dispatches rewards. A task type simply handles the events which increment a single task.

## Important information when registering
⚠ Task Types **MUST** be registered before the actual quests from the config are registered. They can be registered in between Quests inital activation and before the server is fully started. For example: you can register new Task Types inside of the `onEnable()` and add Quests to the `depend` or `softdepend` section of your `plugin.yml` to make sure that Quests is ready to accept your registration.

Attempting to register a task type after the registration period has closed will throw a `IllegalStateException`. The registration period closes and quests are loaded after every plugin has finished loading (on the first server [tick](https://github.com/LMBishop/Quests/blob/master/src/main/java/com/leonardobishop/quests/Quests.java#L129)). 

## The class
Your new Task Type must extend the `TaskType` class. **`TaskType` implements `Listener` and automatically registers as an event listener.** Your subclass must pass the name of the Task Type into the constructor, and optionally the authors name and a brief description of the task. 

Example:
```java
...

public final class MiningTaskType extends TaskType {

    public MiningTaskType() {
        super("blockbreak", "LMBishop", "Break a set amount of blocks.");
    }

}
```
The name of the Task Type (`blockbreak` in this case) is what server owners put into their config. This tells Quests to register it under your Task Type, so you know which quests to access later.
## Bukkit listeners
You can use Bukkit event listeners like you normally would in your own plugin. The class is already registered as a listener by Quests.

It is recommended that  you set your event priority to `MONITOR` (only if you do not cancel the event) and setting `ignoreCancelled` to true in the `EventHandler` annotation.

```java
@EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
```
## Getting values out of the config
// TODO