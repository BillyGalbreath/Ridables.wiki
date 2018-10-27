<img alt="Minecraft Cod Fish" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/4/41/Cod.png" height=50 align=right>

Cod fish is a water type mob.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

### Permissions:
- *`allow.ride.cod`* - Allows players to ride cod fish

### Settings:

```
base-speed: 0.7
max-health: 3.0
riding:
  speed: 1.0
  saddle:
    require: false
    consume: false
```

* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `max-health` - Maximum amount of health for the mob.
* `riding.speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`riding.speed`* = actual riding speed)
* `riding.saddle.require` - Requires saddle in hand to ride
* `riding.saddle.consume` - Consumes saddle in hand