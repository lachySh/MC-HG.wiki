## Installation

I haven't yet made a Spigot plugin page for this so you'll have to build the JAR yourself :)

1. **Get the NMS stuff.** To do this, follow this guide [here](https://www.spigotmc.org/threads/spigot-bungeecord-1-17-1-17-1.510208/#post-4184317) to get the correct NMS files from your `BuildTools.jar` into the root folder of this repo
2. **Build the jar.** To do this, you'll need to execute `mvn package` (but initially do a `mvn install` first). I find it's easiest to open the project in IntelliJ IDEA, or your preferred IDE, and execute the Maven plan from within there.
3. **Drag and drop the output to your plugins folder**. `target/MC-HG-x.x.x.jar` -> `/plugins` of your PaperMC or Spigot server

## Configuration

MC-HG has several configurable features as of writing this (16/02/23):
* Configurable custom arenas and configurable random world options
* Many of the messages that are displayed to players can be altered in the `config.yml`

### config.yml

```yaml
#Controls general gamemode settings. Individual settings have their own descriptions.
settings:
  #Allows you to enable or disable update checking.
  check-for-updates: true <- doesn't do anything yet
  #Controls the name of the world you wish to use as a lobby.
  lobby: "lobby"
  #Controls the coordinates of a universal spawn point of the lobby world.
  #Coordinates are strings written like this: X:Y:Z:pitch:yaw, where : is the separator which should be included between values.
  lobby-spawn: "100.0:64.0:100.0:0.0f:0.0f" #Example coordinates
  #Controls the range (in blocks from the player) that the tracking compass should track.
  compass-track-range: 200
  #This sets the random world to be generated using the custom defined world generator
  use-custom-world-generator: true
#Controls messages output by the plugin.
#Placeholders provided in existing messages only work with these messages.
messages:
  ...
```

### Configuring worlds

The plugin will auto generate an `arenas` folder inside the `plugins/MC-HG` directory. Open this up and view the samples. I have also put them here for your convenience (up to date as of (16/02/23)):

**Randomly generated world (this must be named random.yml)**
```yaml
details:
  name: "Randomly Generated Map" # Display name for voting and notifications
  description: "The classic hunger games experience.\nCollect soup, iron and diamonds then fight it out to be the last alive." # Display description for voting
  display-item: "GRASS_BLOCK" # Display item for the voting GUI
settings:
  world-centre: "0.0:64.0:0.0:0.0f:0.0f" # Centre point for the world, which the radius will surround. Also spawn point during spectator-at-start mode
  world-border-radius: 250 # Radius from the world centre that the border should be placed at
  deathmatch-border-radius: 25 # Radius from the world centre that the border should be placed at during deathmatch time
  allow-world-breaking: true # If true, players can break the world. When false, players can only interact with chests, buttons etc.
  spawn:
    # If true: Players will be randomly spread around the world centre location
    # If false: Players will be assigned the starting positions which are specified in
    randomize-spawn-locations: true
    randomize-spread: 30 # If randomize-spawn-locations is true, this value is required: Players will be randomly spread around the world centre location this many blocks in diameter
```

**Custom arena**
```yaml
details:
  name: "Classic Survival Games" # Display name for voting and notifications
  description: "The Classic Survival Games Experience!" # Display description for voting
  display-item: "DIAMOND_SWORD" # Display item for the voting GUI
settings:
  world-centre: "0.0:64.0:0.0:0.0f:0.0f" # Centre point for the world, which the radius will surround. Also spawn point during spectator-at-start mode
  world-border-radius: 250 # Radius from the world centre that the border should be placed at
  deathmatch-border-radius: 25 # Radius from the world centre that the border should be placed at during deathmatch time
  allow-world-breaking: false # If true, players can break the world. When false, players can only interact with chests, buttons etc.
  spawn:
    # If true: Players will be randomly spread around the world centre location
    # If false: Players will be assigned the starting positions which are specified in
    randomize-spawn-locations: false
    spawn-locations: # If randomize-spawn-locations is false, this value is required: Players will be placed at these locations
      - "1.0:64.0:1.0:0.0f:0.0f"
      - "2.0:64.0:2.0:0.0f:0.0f"
      - "3.0:64.0:3.0:0.0f:0.0f"
```

For custom arenas, you will be required to have a directory under `/plugins/MC-HG/arenas/{your_custom_arena_config_name}` which contains the world folder. E.g.: if we have `survivalgames.yml`, we also need `/arenas/survivalgames` to be the world folder for this arena. This is so the world is properly loaded.

Worlds are loaded as follows:
* When a custom arena is loaded, the world will be copied to `/customarena` in your server root directory and loaded.
* When a random world is loaded, the world will be generated as `/random` in your server root directory. This is so you can specify world generator / biome provider options in `bukkit.yml` as follows:

```yaml
worlds:
  random:
    biome-provider: {your-biome-provider-plugin-name}
```

## Other configuration

* I have always left my default world as `world`. This works since it doesn't interact with the arenas or lobby

### Known bugs

* **Server crashing on autosave.** Set this in `bukkit.yaml`
```yaml
ticks-per:
  autosave: -1
```

