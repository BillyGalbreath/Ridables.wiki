<img alt="Minecraft Creeper" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/0a/Creeper.png" height=100 align=right>

Creepers are a normal mob type.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

Pressing `spacebar` key **while in motion** will jump if on the ground while moving.

Pressing `spacebar` key **while _not_ in motion** will ignite the creeper's fuse. Moving will defuse the creeper.

Holding `spacebar` key **while _not_ in motion** will charge the power state toggle, toggling between a charged creeper or not.

### Permissions:
- *`allow.powered.creeper`* - Allows players to toggle creeper power state (charged creeper toggle)
- *`allow.ride.creeper`* - Allows players to ride creepers
- *`allow.special.creeper`* - Allows players to ignite creepers

### Settings:

```
base-speed: 0.25
max-health: 20.0
ai:
  step-height: 0.6
  follow-range: 16
  explosion:
    damage: 5.0
    radius: 3
    grief: true
    fire: false
    lingering-cloud: true
riding:
  speed: 1.0
  jump-power: 0.5
  step-height: 0.6
  ride-in-water: true
  explosion:
    damage: 5.0
    radius: 3
    grief: true
    fire: false
    lingering-cloud: false
```

* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `max-health` - Maximum amount of health for the mob.
* `ai.step-height` - Block height of steps when not being ridden (1.0 means they can walk up 1 block like horses)
* `ai.follow-range` - Distance (in blocks) AI can focus on an attack target
* `ai.explosion.damage` - Amount of damage to deal to other entities in the blast radius
* `ai.explosion.radius` - Blast radius (aka, explosion power)
* `ai.explosion.grief` - Whether explosions can damage blocks in the world
* `ai.explosion.fire` - Whether explosions can ignite fires in the world
* `ai.explosion.lingering-cloud` - Whether explosions can leave behind lingering clouds if creeper if inflicted by status effect
* `riding.speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`riding.speed`* = actual riding speed)
* `riding.jump-power` - Jumping power when ridden.
* `riding.step-height` - Block height of steps when being ridden by player (1.0 means they can walk up 1 block like horses)
* `riding.ride-in-water` - When the mob can be ridden in water. False will eject the player when the mob goes into water.
* `riding.explosion.damage` - Amount of damage to deal to other entities in the blast radius when being ridden
* `riding.explosion.radius` - Blast radius (aka, explosion power)  when being ridden
* `riding.explosion.grief` - Whether explosions can damage blocks in the world when being ridden
* `riding.explosion.fire` - Whether explosions can ignite fires in the world when being ridden
* `riding.explosion.lingering-cloud` - Whether explosions can leave behind lingering clouds if creeper if inflicted by status effect when being ridden
