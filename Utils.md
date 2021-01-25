# Utils
## Utils.measureTime(Runnable runnable)
Returns the time lapsed in millisseconds to execute the runnable
```java
        def time = Utils.measureTime({ startInject(); enable() })
        simpleLogger.log("ligado em ${time}ms")
```
# Serializers
## Serializers.serializeLocation()
Location to String (readable)
## Serializers.deserializeLocation()
String to Location
## Serializers.serializeItem()
ItemStack to String (not readable, only for storing in databases) (uses NBTCompressedStreamTools) (reflections)
## Serializers.deserializeItem()
String to ItemStack
# ReflectionUtils
## ReflectionUtils.setField()
Sets value of a field in an object, it's set accessible true and back to the old value. Ignores NoSuchFieldException.
## ReflectionUtils.invokeMethod()
Same as above.
## ReflectionUtils.getNMSClass(String className)
Returns a net.minecraft.server.VERSION BEING USED.className. Uses cache for better perfomance. Version being used it's automatically discovered.
## ReflectionUtils.getCBClass(String prefix, String className)
Same as above, org.bukkit.craftbukkit.VERSION BEING USED.prefix.className