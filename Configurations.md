# Creating Configurations
Every field with the type of `FileConfiguration` or `YamlConfiguration` (from bukkit) will be instantiated and its file will be generated on our plugin's folder. But there's a differential, a huge one, added by GroovyBukkitAPI. The fields of the yaml configuration will be automatically inserted on the field. See the example:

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
Configurations can have path if you want: `FileConfiguration language_i18n` will generate language/i18n.yml 
# Default Configurations
## i18n.yml
It's where is (supposed to be) all the messages of your plugin. There are some default messages that come with GroovyBukkitAPI.
```yaml
commands:
  onlyPlayer: "&cThis command is only for players."
  noPermission: "&cYou don't have permission to do this."
  invalidNumber: "&cNumber &f\"%s\"&c is invalid."
  invalidType: "&cType &f\"%s\"&c is invalid."
  invalidPlayer: "&cPlayer &f\"%s\"&c is invalid or is not online."
```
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
In `ItemStack` you can have the following fields
```yaml
item:
 Material: STONE 
 Texture: "custom skull texture" // if this field is set, material it's not necessary because it'll be automatically a SKULL_ITEM
 // all the following fields are optional
 Data: 1
 Amount: 16
 Name: "&6Custom Name"
 Lore:
  - "&3Nice lore"
 Enchantments:
  - "DAMAGE_ALL: 10"
 Glow: true
 // custom fields
 Commands:
  - "give $player diamond 64"
 Slot: 10
 Chance: 5
```
GroovyBukkitField will inject the `Commands` `Slot` and `Chance` fields automatically in your itemstack.
```java
def item = config.items.it1 as ItemStack
// inserted fields:
item.commands // or item.getCommands()
item.chance // or item.getChance()
item.slot // or item.getSlot()
// inserted methods:
item.hasSlot()
item.hasCommands()
item.hasChance()
item.test() // returns true if the percent chance happens
item.execute(player)
```
`ItemStack.execute(Player player)`has the following behavior:
```java
if (itemstack.hasCommands()) {
	itemstack.getCommands().each {
		Bukkit.dispatchCommand(Bukkit.getConsoleSender(), it.replace("\$player", player.name))
	}
} else {
	player.getInventory().addItem(itemstack)
}
```
Chances can  have decimal numbers. You can use it in two ways:
```java
def itemstackList = inventories.items.asList(ItemStack)
// picks a random item based on its chance, always returns one item
def randomItem = itemstackList.randomItem()
// returns all items that passed on the chance probability, sometimes can return nothing
def randomItems = itemstackList.findAll { it.test() } 
```
# Dynamic Type Casting
This is a overpowered tool to make your life infinitely easier. As you saw above, I created a type conversor from ConfigurationSection to ItemStack, I had to make it manually. But you can use it automatically and dynamically. See the example:
```yaml
arenas:
  arena1:
    Name: "&6A beatiful arena"
    Icon:
      Material: DIAMOND_SWORD
      Name: "&6This arena is beatiful"
    CommandsBlocked:
      - "/tpa"
    Location: "0;100;0;arenaworld"
    NestedObject:
      Name: "This is a nested object"
      Description: "A dynamic object inside a dynamic object"
      Items:
        it1:
          Material: STONE
          Amount: 16
        it2:
          Material: DIAMOND_SWORD
          Name: "&6I'm not really creative with examples"
```
```java
@Inject(iniatialize = false) // must have so GroovyBukkitAPI knows which object is dynamically casted
class Arena {

    String key
    String name
    ItemStack icon
    List<String> commandsBlocked
    Location location
    NestedObject nestedObject

}
@Inject(iniatialize = false)
class NestedObject {

    String name
    String description
    List<ItemStack> items

}
```
```java
FileConfiguration custom // custom.yml
def arena1 = custom.arenas.arena1 as Arena
def arenas = custom.arenas.asList(Arena)
def arenasByKey = custom.arenas.asMap(Arena, {it.key})
```
The fields doesn't need to be in order of the .yml, but they need to be the same name (case insensitive).
You don't need to make the constructor, you can just create a `void init()` and it'll be called after the object is instantiated.
### Custom Converters
Wants to create a custom converter? No problem.
```java
    @CustomConverter({ List<String> strings ->
        return strings.collect { Serializers.deserializeItem(it) }
    })
    List<ItemStack> items
```
