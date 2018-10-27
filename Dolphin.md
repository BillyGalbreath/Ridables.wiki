<img alt="Minecraft Dolphin" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/0b/Dolphin.png" height=50 align=right>

Dolphins are a water mob type.

### Controls:

`W` `A` `S` `D` keys moves in the direction you want to move.

Pressing `spacebar` key will activate it's special ability, either dash (temp boost in speed) or spit (shoots projectile).

Dolphins can be collected with a water bucket (similar to collecting fish) and placed back down from the bucket.

### Permissions:
- *`allow.collect.dolphin`* - Allows players to collect dolphins into a water bucket
- *`allow.ride.dolphin`* - Allows players to ride dolphins
- *`allow.shoot.dolphin`* - Allows players to make dolphins spit (when in shoot mode)
- *`allow.special.dolphin`* - Allows players to make dolphins dash (when in dash mode)

### Settings:

```
base-speed: 1.2
max-health: 10.0
ai:
  attack-damage: 3.0
  follow-range: 16.0
riding:
  speed: 1.0
  bounce: true
  bubbles: true
  spacebar-mode: "shoot"
  saddle:
    require: false
    consume: false
  shoot:
    cooldown: 10
    speed: 1.0
    damage: 2.0
  dash:
    cooldown: 20
    boost: 1.5
    duration: 20
```

* `base-speed` - The base speed of the mob. This includes both AI and riding speeds.
* `max-health` - Maximum amount of health for the mob.
* `ai.attack-damage` - Amount of damage when AI does melee attack
* `ai.follow-range` - Distance (in blocks) AI can focus on an attack target
* `riding.speed` - Modifier to adjust speed when the mob is ridden. (*`base-speed`* × *`riding.speed`* = actual riding speed)
* `riding.bounce` - Whether the dolphin will bounce up/down in the water when being ridden
* `riding.bubbles` - Whether bubbles appear when dolphin is being ridden
* `riding.spacebar-mode` - Mode for the spacebar action (shoot or dash)
* `riding.saddle.require` - Requires saddle in hand to ride
* `riding.saddle.consume` - Consumes saddle in hand
* `riding.shoot.cooldown` - How long (in ticks) between dolphin spits
* `riding.shoot.speed` - Speed which the spit projectile travels
* `riding.shoot.damage` - Amount of damage dealt by spit
* `riding.dash.cooldown` - How long (in ticks) between dolphin dashes
* `riding.dash.boost` - Speed modifier for boost (*`base-speed`* × *`riding.speed`* × *`riding.dash.boost`* = boosted riding speed)
* `riding.dash.duration` - How long (in ticks) the boost lasts for
