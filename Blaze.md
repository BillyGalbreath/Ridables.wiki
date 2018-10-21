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
ride-speed: 1.0
max-health: 20.0
vertical: 0.5
gravity: 0.04
ride-in-water: true
ai:
  melee-damage: 6.0
  fireball-speed: 1.0
  fireball-damage: 6.0
  fireball-explosion-damage: 17.0
  fireball-grief: true
  follow-range: 48
shoot:
  cooldown: 20
  fireball-speed: 1.0
  fireball-damage: 5.0
  fireball-explosion-damage: 10.0
  fireball-grief: true
```

* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `ride-speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`ride-speed`* = actual riding speed)
* `max-health` - Maximum amount of health for the mob.
* `vertical` - Speed up upward motion when being ridden and `spacebar` key is pressed.
* `gravity` - Speed of downward motion when being ridden and `spacebar` key is *not* pressed.
* `ride-in-water` - When the mob can be ridden in water. False will eject the player when the mob goes into water.
* `ai.melee-damage` - Amount of damage when AI does melee attack
* `ai.fireball-speed` - Speed of fireball when shot by AI
* `ai.fireball-damage` - Damage from direct impact of fireball when shot by AI
* `ai.fireball-explosion-damage` - Damage from explosion of fireball when shot by AI
* `ai.fireball-grief` - Whether fireballs shot by AI can cause block damage in the world
* `ai.follow-range` - Distance (in blocks) AI can focus on an attack target
* `shoot.cooldown` - Ticks to wait between player shooting fireballs
* `shoot.fireball-speed` - Speed of fireball when shot by player
* `shoot.fireball-damage` - Damage from direct impact of fireball when shot by player
* `shoot.fireball-explosion-damage` - Damage from explosion of fireball when shot by player
* `shoot.fireball-grief` - Whether fireballs shot by player can cause block damage in the world
