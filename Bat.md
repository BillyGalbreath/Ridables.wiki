<img alt="Minecraft Bat" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/09/Bat.gif" height=100 align=right>

Bats are a flying mob type.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

Pressing `spacebar` flies upward. Releasing `spacebar` slowly falls back to the ground.

### Permissions:
- *`allow.ride.bat`* - Allows players to ride bats

### Settings:

```
base-speed: 0.7
max-health: 6.0
riding:
  speed: 1.0
  vertical: 1.0
  gravity: 0.04
  ride-in-water: true
  saddle:
    require: false
    consume: false
```


* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `max-health` - Maximum amount of health for the mob.
* `riding.speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`riding.speed`* = actual riding speed)
* `riding.vertical` - Speed up upward motion when being ridden and `spacebar` key is pressed.
* `riding.gravity` - Speed of downward motion when being ridden and `spacebar` key is *not* pressed.
* `riding.ride-in-water` - When the mob can be ridden in water. False will eject the player when the mob goes into water.
* `riding.saddle.require` - Requires saddle in hand to ride
* `riding.saddle.consume` - Consumes saddle in hand
