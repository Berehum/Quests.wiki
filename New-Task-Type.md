# Creating your own Task Type
Quests allows plugins to register their own Task Types. Alternatively, if you want to help the community you can submit a pull request with your new Task Type 😉.
## Important information when registering
Task Types MUST be registered before the actual quests from the config are registered. They can be registered in between Quests inital activation and before the server is fully started. For example: you can register new Task Types inside of the `onEnable()` and add Quests to the `depend` or `softdepend` section of your `plugin.yml` to make sure that the `TaskTypeManager` has been created.
## The class
Your new Task Type must extend the `TaskType` class. Your Task Type automatically registers with the Bukkit event handler, so you can add Bukkit listeners to your task type. Your subclass must pass the name of the Task Type into the superclass constructor, and optionally the authors name and description.

Example:
```java
public final class MiningTaskType extends TaskType {

    public MiningTaskType() {
        super("blockbreak", "fatpigsarefat", "Break a set amount of blocks.");
    }

}
```
The `type` is what server owners put into their config to tell Quests to register it under your Task Type.
## Bukkit listeners
You can add Bukkit event listeners like you normally would in your plugin. The class is already registered as a listener by Quests, so no need to worry about that.

I recommend setting your event priority to `MONITOR` (only if you do not cancel the event) and setting `ignoreCancelled` to true in the `EventHandler` annotation.

```java
@EventHandler(priority = EventPriority.MONITOR, ignoreCancelled = true)
```
## Getting values out of the config
// TODO