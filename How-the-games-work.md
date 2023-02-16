# As of 16/02/23:

## Game structure

1. The game is split up into phases. These happen in the following order
    * Lobby
    * PreGame
    * GameStart
    * InvincibilityPeriod
    * FightPeriodStart
    * CompassHandout
    * Deathmatch
    * EndGame
2. The **PreGame** phase can be started using `/endvote` or `/start` to quickstart a random map game. Players will have 30 seconds to fly around and inspect the arena
3. **GameStart** will hold the players still for 10 seconds
4. **InvincibilityPeriod** lasts 2 minutes, where players can interact with the world (if enabled) and move around
5. **FightPeriodStart** gives players 2 minutes of combat before the compass handout
6. **CompassHandout** gives players a tracking compass used to track other players (and eventually the feast too)
7. **Deathmatch** occurs after some time, and happens faster when there's less players remaining. The border shrinks and players get a few seconds to prepare before a fight
8. **EndGame** is the end of the game

## Random world generation

I have modified some of the [WorldGeneratorApi](https://www.spigotmc.org/resources/worldgeneratorapi.77976/) code to work with 1.19.3. With the `use-custom-world-generator` option enabled in `config.yml`, the `random` world will be generated using this modified biome generator. It should reduce the amount of water in the world by removing all beaches, rivers and oceans. For some reason lakes still generate in the world due to height mapping stuff which is too complicated for my little brain 😄 .