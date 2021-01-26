# Creating Configurations
Every field with the type of `FileConfiguration` of `YamlConfiguration` (from bukkit) will be instantiated and its file will be generated on our plugin's folder. But there's a differential, a huge one, added by GroovyBukkitAPI. The fields of the yaml configuration will be automatically inserted on the field. See the example:

```yaml
messages:
  message1: "&6Hey You"
  messageList:
    - "&4 that's a list"
  number: 42
```
```java
    FileConfiguration settings // a settings.yml will be generated

    def test = { Context context ->
        def sender = context.sender()
        sender.sendMessage(settings.messages.message1)
        sender.sendMessage(settings.messages.messageList)
        sender.sendMessage("My favorite number is ${settings.messages.number}")
    }
```
# Default Configurations
## i18n.yml
It's where is (supposed to be) all the messages of your plugin. There are some default messages that come with GroovyBukkitAPI.
TO DO 
# Type Casting
This it's really powerful, using this you can cast `ConfigurationSection`s into you Groovy/Java objects.
```yaml
items:
  it1:
    Material: DIAMOND_SWORD
    Name: "&6Powerful Sword"
    Lore:
      - "&6Really Cool Sword"
  it2:
    Texture: LurionK
    Name: "&6LurionK's head"
    Enchantments:
      - "DURABILITY: 1"
  it3:
    Material: STONE
    Data: 1
    Amount: 16
```
```java
    FileConfiguration teste // teste.yml

    def test = { Context context ->
        def player = context.player()
        player.getInventory().addItem(teste.items.it1 as ItemStack) // automatically cast the teste.items.it1 as a ItemStack
        log(teste.items.asList(ItemStack)) // returns a List of ItemStack with it1, it2 and it3
    }
```