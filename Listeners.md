# Creating a listener
Nothing special about it, almost identical to registering listeners on default bukkit. But you don't need to register/instance it anywhere.
Just include the suffix `Listener` to your class. 
Every closure in the class will be considered a Listener, and first parameter will be the Event being listened.

```java
@Inject
class TestListener {

    // the variable's name doesn't matters
    def onJoin = { PlayerJoinEvent event ->
        event.player.sendMessage("works as normal listener")
    }
}
```
You can set the events settings just like the bukkit `@EventHandler`, but instead you need to use `@EventSetting`. Same options `priority()` and `ignoreCancelled()`
```java
@Inject
class TestListener {

    @EventSetting(priority = EventPriority.HIGHEST)
    def onBreak = { BlockBreakEvent event ->
        // at highest priority
    }

    @EventSetting(ignoreCancelled = true)
    def onBreak = { BlockBreakEvent event ->
        // ignoring cancelled events
    }

    @EventSetting(priority = EventPriority.HIGHEST, ignoreCancelled = true)
    def onBreak = { BlockBreakEvent event ->
        // at highest priority & ignoring cancelled events
    }

}
```