# Dependeny Injection
As said many times, the GroovyBukkitAPI handles automatically to you the injection of some depencies, fields and methods

## Main
Every field with the name of `main` will be setted the instance of our Main class (equivalent to calling Main.getPlugin(Main.class)
## Services
Every field with the suffix `Service` will be instantiated and injected. Every `Service ` it's just instantiated one time and its reference  is kept in our Main class.
## Command and Listener
Commands and listeners are automatically instantiated and registered in Bukkit.

# Default injections
These are some methods and fields that are injected in every class annotated with `@Inject`
## log() and debug()
## sync() and async()
# Custom injections
You can inject your own methods and fields. Just call the method `customInject(methodName, method)` in your Main class in the `preEnable()`
```java
@Inject(iniatialize = false)
class Terminal extends AbstractTerminal {

    @Override
    void preEnable() {
        customInject("getPlayer", { String it -> Bukkit.getPlayer(it) })
        // now in any class annotated with @Inject we can call getPlayer(name of the player)
    }
}
```