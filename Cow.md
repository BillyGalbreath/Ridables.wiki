<img alt="Minecraft Cow" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/8/84/Cow.png" height=100 align=right>

Cows are a normal mob type.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

Pressing `spacebar` key will jump if on the ground.

### Permissions:
- *`allow.ride.cow`* - Allows players to ride cows

### Settings:

```
base-speed: 0.2
max-health: 10.0
ai:
  step-height: 0.6
riding:
  speed: 1.0
  jump-power: 0.5
  step-height: 0.6
  ride-in-water: true
  ride-babies: false
  saddle:
    require: false
    consume: false
```

* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `max-health` - Maximum amount of health for the mob.
* `ai.step-height` - Block height of steps when not being ridden (1.0 means they can walk up 1 block like horses)
* `riding.speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`riding.speed`* = actual riding speed)
* `riding.jump-power` - Jumping power when ridden.
* `riding.step-height` - Block height of steps when being ridden by player (1.0 means they can walk up 1 block like horses)
* `riding.ride-in-water` - When the mob can be ridden in water. False will eject the player when the mob goes into water.
* `riding.ride-babies` - Allows riding babies
* `riding.saddle.require` - Requires saddle in hand to ride
* `riding.saddle.consume` - Consumes saddle in hand