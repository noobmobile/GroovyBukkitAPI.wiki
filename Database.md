# Databases
GroovyBukkitAPI uses [norm](https://github.com/dieselpoint/norm). Just call `useDatabase()` on your `enable()` and you'll be ready to use it.
```java
@Entity
@Inject
@Table(name = "groovyusers")
class User {

    @Id
    String name
    int blocks

}
```
```java
  def onBreak = { BlockBreakEvent e ->
        def user = main.database().where("name=?", e.player.name).first(User)
        user.setBlocks(user.getBlocks() + 1)
        e.player.sendMessage("$user.blocks")
        main.database().upsert(user)
    }

```
# Method Injections
GroovyBukkitAPI already injects to you the following methods into your domain objects:
- `MyObject.findByProperty()` e.g.: `User.findByName(name)`
- `MyObject.findAllByProperty()` eg: `User.findAllByBlocks(blocks)`
- `MyObject.findAll()` eg: `User.findAll()`
- `MyObject.save()` eg: `User.save()`
```java
def onBreak = { BlockBreakEvent e ->
        def user = User.findByName(e.player.name) ?: new User(name: e.player.name)
        user.setBlocks(user.getBlocks() + 1)
        e.player.sendMessage("$user.blocks")
        user.save()
    }
```
# Converters
GroovyBukkitAPI automatically provides to you the following converters:
* `ItemStack`
* `Location`
* `Map`

So you don't need to use [`@Convert` from javax](https://www.baeldung.com/jpa-attribute-converters). But if you want to use, no problems, nOrm will handle to you.
```java
@Entity
@Inject
@Table(name = "groovyusers")
class User {

    @Id
    String name
    int blocks
    Map<String, Integer> kills
    Location lastSeen
    @Convert(converter = MyAttributeConverter.class)
    CustomThing customThing

}

```
# Database config
It'll be generated a database.yml with the following configurations:
```yaml
database:
  type: MYSQL // Avaliable: SQLITE, MYSQL
  host: localhost
  port: '3306'
  user: admin
  password: ''
  database: test
```
