<img alt="Minecraft Blaze" src="https://vignette.wikia.nocookie.net/minecraft/images/f/f2/Blaze_%28Icon%29.png/revision/latest?cb=20120816212913" height=110 align=right>

Blazes are a flying mob type.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

Pressing `spacebar` flies upward. Releasing `spacebar` slowly falls back to the ground.

Mouse `left click` or `right click` shoots a fireball in the direction the rider is looking.

### Permissions:
- *`allow.ride.blaze`* - Allows players to ride blazes
- *`allow.shoot.blaze`* - Allows players to use mouse clicks to make blazes shoot fireballs

### Settings:

```
base-speed: 0.23
max-health: 20.0
ai:
  melee-damage: 6.0
  follow-range: 48
  shoot:
    speed: 1.0
    impact-damage: 6.0
    explosion-damage: 17.0
    explosion-fire: true
    grief: true
riding:
  speed: 1.0
  vertical: 0.5
  gravity: 0.04
  ride-in-water: true
  saddle:
    require: false
    consume: false
  shoot:
    cooldown: 20
    speed: 1.0
    impact-damage: 5.0
    explosion-damage: 10.0
    explosion-fire: false
    grief: true
```

* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `max-health` - Maximum amount of health for the mob.
* `ai.melee-damage` - Amount of damage when AI does melee attack
* `ai.follow-range` - Distance (in blocks) AI can focus on an attack target
* `ai.shoot.speed` - Speed of fireball when shot by AI
* `ai.shoot.impact-damage` - Damage from direct impact of fireball when shot by AI
* `ai.shoot.explosion-damage` - Damage from explosion of fireball when shot by AI
* `ai.shoot.explosion-fire` - Whether explosions cause fires in the world when shot by AI
* `ai.shoot.grief` - Whether fireballs shot by AI can cause block damage in the world
* `riding.speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`riding.speed`* = actual riding speed)
* `riding.vertical` - Speed up upward motion when being ridden and `spacebar` key is pressed.
* `riding.gravity` - Speed of downward motion when being ridden and `spacebar` key is *not* pressed.
* `riding.ride-in-water` - When the mob can be ridden in water. False will eject the player when the mob goes into water.
* `riding.saddle.require` - Requires saddle in hand to ride
* `riding.saddle.consume` - Consumes saddle in hand
* `riding.shoot.cooldown` - Ticks to wait between player shooting fireballs
* `riding.shoot.speed` - Speed of fireball when shot by player
* `riding.shoot.impact-damage` - Damage from direct impact of fireball when shot by player
* `riding.shoot.explosion-damage` - Damage from explosion of fireball when shot by player
* `riding.shoot.explosion-fire` - Whether explosions cause fires in the world when shot by player
* `riding.shoot.grief` - Whether fireballs shot by player can cause block damage in the world
