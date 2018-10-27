<img alt="Minecraft Chicken" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/a/a3/Chicken.png" height=70 align=right>

Chickens are a floating mob type.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

Pressing `spacebar` key will jump if on the ground.

Chickens will not take fall damage, as they will always float down towards the ground slowly regardless of height.

### Permissions:
- *`allow.ride.chicken`* - Allows players to ride chickens

### Settings:

```
base-speed: 0.25
max-health: 4.0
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
  drop-eggs:
    enable: false
    delay:
      min: 6000
      max: 12000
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
* `riding.drop-eggs.enable` - Should chicken lay eggs while being ridden by player
* `riding.drop-eggs.delay.min` - Minimum time (in ticks) between laying eggs
* `riding.drop-eggs.delay.max` - Maximum time (in ticks) between laying eggs
