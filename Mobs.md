# Bat
<img alt="Minecraft Bat" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/09/Bat.gif" height=100 align=right>

Bats are a flying mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing `spacebar` makes them fly upward. You can adjust the upward speed using the `vertical` setting in the config.

Releasing `spacebar` makes them slowly fall back to the ground. You can adjust the falling speed using the `gravity` setting in the config.

**Permissions**:
- *`allow.ride.bat`* - Allows players to ride bats

**Configuration**:

    bat:
      enabled: false     # enable bat as a ridable entity
      speed: 1.0         # riding speed modifier
      vertical: 1.0      # vertical boost when pressing spacebar
      gravity: 0.04      # amount of gravity while not pressing spacebar
      ride-in-water: true # allow mob to be ridden in water


# Blaze
<img alt="Minecraft Blaze" src="https://vignette.wikia.nocookie.net/minecraft/images/f/f2/Blaze_%28Icon%29.png/revision/latest?cb=20120816212913" height=110 align=right>

Blazes are a flying mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing `spacebar` makes them fly upward. You can adjust the upward speed using the `vertical` setting in the config.

Releasing `spacebar` makes them slowly fall back to the ground. You can adjust the falling speed using the `gravity` setting in the config.

Using the mouse to `left click` or `right click` will make the blaze shoot a fireball in the direction you are looking. Use the `shoot.cooldown` setting in the config to control how often players can shoot fireballs. Use the `shoot.speed` setting in the config to control how fast the fireballs move. Use the `shoot.damage` setting in the config to control how much damage the fireballs deal to entities. Use the `shoot.grief` setting in the config to toggle whether these fireballs can do block damage or not.

**Permissions**:
- *`allow.ride.blaze`* - Allows players to ride blazes
- *`allow.shoot.blaze`* - Allows players to use mouse clicks to make blazes shoot fireballs

**Configuration**:

    blaze:
      enabled: false     # enable blazes as a ridable entity
      speed: 1.0         # riding speed modifier
      vertical: 0.5      # vertical boost when pressing spacebar
      gravity: 0.04      # amount of gravity while not in motion
      ride-in-water: true # allow mob to be ridden in water
      shoot:
        cooldown: 20     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        damage: 5.0      # damage per hit (1 heart = 2.0 damage)
        grief: true      # whether fireballs can damage the blocks in the world


# Cave Spider
<img alt="Minecraft Cod Fish" src="https://lh3.googleusercontent.com/qy_oUG6JhHiWVvMErRyCgvK79HplUOykP-MHe9LBOX9daVRTdgTw_jX4wft7BBZ91Oe_D7WyJAxL22uPh11BAw=s80" height=80 align=right>

Cave spiders are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

To climb walls, use the `W` key to keep moving forward into the wall. Releasing the `W` key will make the spider fall at full speed of gravity (can cause damage/death if falling from a large height). This can be enabled/disabled in the config using the `climb-walls` setting. You can also adjust the speed of how fast it climbs upward using the `climb-speed` setting in the config.

Pressing the `spacebar` key will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

**Permissions**:
- *`allow.ride.cave_spider`* - Allows players to ride cave spiders

**Configuration**:

    cave_spider:
      enabled: false     # enable cave spider as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      ride-in-water: true # allow mob to be ridden in water
      climb-walls: true  # enable climbing walls
      climb-speed: 1.0   # speed of vertical climb


# Chicken
<img alt="Minecraft Chicken" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/a/a3/Chicken.png" height=70 align=right>

Chickens are a floating mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will make it jump. You can adjust it's jump height using the `jump-power` setting in the config.

Chickens will not take fall damage, as they will always float down towards the ground slowly regardless of height.

**Permissions**:
- *`allow.ride.chicken`* - Allows players to ride chickens

**Configuration**:

    chicken:
      enabled: false     # enable chicken as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Cod Fish
<img alt="Minecraft Cod Fish" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/4/41/Cod.png" height=50 align=right>

Cod fish is a water type mob.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

**Permissions**:
- *`allow.ride.cod`* - Allows players to ride cod fish

**Configuration**:

    cod:
      enabled: false     # enable cod as a ridable entity
      speed: 1.0         # riding speed modifier

# Cow
<img alt="Minecraft Cow" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/8/84/Cow.png" height=100 align=right>

Cows are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

**Permissions**:
- *`allow.ride.cow`* - Allows players to ride cows

**Configuration**:

    cow:
      enabled: false     # enable cow as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Creeper
<img alt="Minecraft Creeper" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/0a/Creeper.png" height=100 align=right>

Creepers are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key **while in motion** will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

Pressing the `spacebar` key **while not in motion** will cause them to ignite their fuse. Use the `explosion.damage` setting in the config to control how much damage their explosion deals to nearby entities. Use the `explosion.grief` setting in the config to control whether their explosion will cause block damage or not.

If `explosion.damage` is set above `0.0` the damage will be applied to all nearby entities, including the player riding it. This value may override other damage modifiers from vanilla and/or other plugins.

If `explosion.damage` is set below `0.0` the normal amount of vanilla explosion damage will be dealt.

**Permissions**:
- *`allow.ride.creeper`* - Allows players to ride creepers
- *`allow.special.creeper`* - Allows players to ignite creepers

**Configuration**:

    creepers:
      enabled: false     # enable creeper as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      explosion:
        damage: 5.0      # damage per hit (1 heart = 2.0 damage)
        grief: true      # whether ghast fireballs can damage the blocks in the world


# Dolphin
<img alt="Minecraft Dolphin" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/0b/Dolphin.png" height=50 align=right>

Dolphins are a water mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will activate it's special ability, which is set in the config with the `spacebar` setting.

If the `spacebar` setting is set to `shoot` then the dolphin will spit as it's special action. You can control how long the player must wait between spit attempts with the `shoot.cooldown` setting. You can control the speed of the spit with the `shoot.speed` setting. You can control how much damage the spit deals to entities it hits with the `shoot.damage` setting.

If the `spacebar` setting is set to `dash` then the dolphin will have a short boost in speed as it's special action. You can control how long players must wait between dash attempts with the `dash.cooldown` setting. You can control how much extra speed during dashing with the `dash.boost` setting. You can control how long the dash ability lasts each time it's activated with the `dash.duration` setting.

While riding a dolphin players can make them jump out of the water. Dolphins will **not** try to locate treasure while a player is riding them.

Dolphins can be collected with a water bucket (similar to collecting fish) and placed back down from the bucket.

**Permissions**:
- *`allow.collect.dolphin`* - Allows players to collect dolphins into a water bucket
- *`allow.ride.dolphin`* - Allows players to ride dolphins
- *`allow.shoot.dolphin`* - Allows players to make dolphins spit (when in shoot mode)
- *`allow.special.dolphin`* - Allows players to make dolphins dash (when in dash mode)


**Configuration**:

    dolphin:
      enabled: false     # enable dolphin as a ridable entity
      speed: 1.0         # riding speed modifier
      bounce: true       # enable small up/down bouncing motion when still
      bubbles: true      # enable bubble trail when in motion
      spacebar: "shoot"  # valid options are "shoot" or "dash"
      shoot:
        cooldown: 10     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        damage: 2.0      # damage per hit (1 heart = 2.0 damage)
      dash:
        cooldown: 100    # ticks to wait between dashing
        boost: 1.5       # riding speed multiplier boost
        duration: 20     # ticks boost lasts for with each spacebar press


# Drowned
<img alt="Minecraft Drowned" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/5/57/Drowned.png" height=100 align=right>

Drowned zombies are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust their movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

Using the mouse to `left click` or `right click` will make the drowned throw a trident in the direction you are looking. Use the `shoot.cooldown` setting in the config to control how often players can throw tridents. Use the `shoot.speed` setting in the config to control how fast the tridents move. Use the `shoot.damage` setting in the config to control how much damage the tridents deal to entities. Use the `shoot.channeling` setting in the config to toggle whether these tridents have the [https://minecraft.gamepedia.com/Enchanting#Channeling](channeling enchantment) on them. Use the `shoot.require-trident` setting to only let drowned throw tridents if they are holding a trident in their hand.

Tridents that are thrown from a drowned while it is being ridden **cannot** be picked up. This is to prevent "free" items from spawning into the game.

**Permissions**:
- *`allow.ride.drowned`* - Allows players to ride drowned zombies
- *`allow.shoot.drowned`* - Allows players to made drowned zombies throw tridents

**Configuration**:

    drowned:
      enabled: false     # enable drowned as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 1.0   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      shoot:
        cooldown: 20     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        damage: 8.0      # damage per hit (1 heart = 2.0 damage)
        channeling: true # thrown tridents have channeling enchantment
        require-trident: false # drowned is required to be holding a trident to throw


# Elder Guardian
<img alt="Minecraft Elder Guardian" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/a/a4/Elder_Guardian.png/1200px-Elder_Guardian.png" height=90 align=right>

Elder guardians are a water mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust their movement speed using the `speed` setting in the config.

**Permissions**:
- *`allow.ride.elder_guardian`* - Allows players to ride elder guardians

**Configuration**:

    elder_guardian:
      enabled: false     # enable elder guardian as a ridable entity
      speed: 1.0         # riding speed modifier


# Ender Dragon
<img alt="Minecraft Ender Dragon" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/0a/Ender_Dragon.gif" height=150 align=right>

```diff
- WARNING: This mob is an experimental mob!
- There are known issues with it that are being worked on!
```
Ender dragons are a flying mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Looking up or down with the mouse while pressing `W` will make them fly up or down.

If no keys are pressed the dragon will hover in the air.

**Permissions**:
- *`allow.ride.ender_dragon`* - Allows players to ride ender dragons

**Configuration**:

    ender_dragon:
      enabled: false     # enable ender dragon as a ridable entity
      speed: 1.0         # riding speed modifier


# Enderman
<img alt="Minecraft Enderman" src="https://vignette.wikia.nocookie.net/minecraft/images/0/05/Enderman_normal.png/revision/latest?cb=20130724211158" height=110 align=right>

Endermen are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

Using mouse `right-click` you can make the ender pick up a block it is looking at, or place a block it has in its hands. Enderman can only pick up [https://minecraft.gamepedia.com/Enderman#Moving_blocks](certain types of blocks).

You can toggle if enderman take damage when wet (in water or standing in rain) using the `when-wet.damage` setting in the config. With the `when-wet.eject` setting you can toggle if players get ejected when the enderman takes damage from water/rain.

Use the `teleport-on-damage` setting to toggle whether the enderman will teleport to a random nearby location when it receives any type of damage.

**Permissions**:
- *`allow.ride.enderman`* - Allows players to ride endermen
- *`allow.special.enderman`* - Allows players to make endermen pick up and place blocks

**Configuration**:

    enderman:
      enabled: false     # enable enderman as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 1.0   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      when-wet:          # Wet meaning in water or rain
        damage: true     # Damage the enderman
        eject: true      # Eject the rider
      teleport-on-damage: true


# Endermite
<img alt="Minecraft Endermite" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/c/cf/Endermite.png" height=100 align=right>

Endermites are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

**Permissions**:
- *`allow.ride.endermite`* - Allows players to ride endermites

**Configuration**:

    endermite:
      enabled: false     # enable endermite as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Evoker
<img alt="Minecraft Evoker" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/2/28/Evoker_attacking.png" height=120 align=right>

Evokers are a normal mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Pressing the `spacebar` key will cause them to jump if they are on the ground. You can adjust how high they can jump using the `jump-power` setting in the config, just be careful not to set it too high or they will take fall damage each time they come back down from jumping.

Mouse `left-click` will cause the evoker to cast the fangs spell in a straight line in the direction you are looking.

Mouse `right-click` will cause the evoker to cast the fangs spell in a circle around your current location

**Permissions**:
- *`allow.ride.evoker`* - Allows players to ride evokers
- *`allow.special.evoker`* - Allows players to make evokers cast fangs spell

**Configuration**:

    evoker:
      enabled: false     # enable evoker as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      spell:
        cooldown: 40     # ticks to wait between casting
        damage: 6.0      # damage per hit (1 heart = 2.0 damage)


# Ghast
<img alt="Minecraft Ghast" src="https://vignette.wikia.nocookie.net/minecraft/images/8/89/Ghast.png/revision/latest?cb=20180523132224" height=100 align=right>

Ghasts are a flying mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Use the mouse to look up or down while pressing `W` to make the ghast fly up or down.

Pressing `spacebar` makes the ghast shoot a fireball in the direction you are looking. Use the `shoot.cooldown` to limit how often a player can shoot fireballs. Use the `shoot.speed` setting to set the speed of the fireball. Use the `shoot.damage` setting to set the amount of damage the fireball deals to entities. Use the `shoot.grief` setting to toggle if fireballs can do damage to blocks in the world

**Permissions**:
- *`allow.ride.ghast`* - Allows players to ride ghasts
- *`allow.shoot.ghast`* - Allows players to make ghasts shoot fireballs

**Configuration**:

    ghast:
      enabled: false     # enable ghast as a ridable entity
      speed: 1.0         # riding speed modifier
      ride-in-water: true # allow mob to be ridden in water
      shoot:
        cooldown: 20     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        damage: 5.0      # damage per hit (1 heart = 2.0 damage)
        grief: true      # whether fireballs can damage the blocks in the world


# Giant
<img alt="Minecraft Giant" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/c/c3/Zombie.png" height=200 align=right>

Giant text...

https://minecraft.gamepedia.com/Biome#Biome_IDs

**Permissions**:
- *`allow.ride.giant`* - Allows players to ride giants

**Configuration**:

    giant:
      enabled: false     # enable giant as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      ai:
        enabled: true    # Enable AI in giants
        health: 100      # Max health of giants
        follow: 32.0     # Follow distance (look for attackable targets)
        hostile: true    # Giants are hostile towards players
        attack: 5.0      # Attack damage (1 heart = 2.0 damage)
      spawn:
        natural: false   # spawn naturally in world
        max-light: 8         # maximum light level creature can spawn in
        weight: 10       # weight of spawn attempt (0-100)
        min-group: 1     # minimum number to spawn in a group
        max-group: 1     # maximum number to spawn in a group
        biomes: [1,2,3,4,5,6,17,18,19,20,27,28,32,33,34,35,36,
                 37,38,39,129,130,131,132,133,134,156,157,160,
                 161,162,163,164,165,166,167]

# Guardian
<img alt="Minecraft Guardian" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/f/fd/Guardian.png/1200px-Guardian.png" height=70 align=right>

Guardian text...

**Permissions**:
- *`allow.ride.guardian`* - Allows players to ride guardians

**Configuration**:

    guardian:
      enabled: false     # enable guardian as a ridable entity
      speed: 1.0         # riding speed modifier


# Husk
<img alt="Minecraft Husk" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/8/8a/Husk.png" height=100 align=right>

Husk text...

**Permissions**:
- *`allow.ride.husk`* - Allows players to ride husk zombies

**Configuration**:

    husk:
      enabled: false     # enable husk as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Illusioner
<img alt="Minecraft Illusioner" src="https://vignette.wikia.nocookie.net/minecraft-mob/images/1/10/295px-Illusioner_attacking.png/revision/latest?cb=20171005105305" height=120 align=right>

Illusioner text...

https://minecraft.gamepedia.com/Biome#Biome_IDs

**Permissions**:
- *`allow.ride.illusioner`* - Allows players to ride illusioners

**Configuration**:

    illusioner:
      enabled: false     # enable illusioner as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      spawn:
        natural: false   # spawn naturally in world
        max-light: 8         # maximum light level creature can spawn in
        weight: 5        # weight of spawn attempt (0-100)
        min-group: 1     # minimum number to spawn in a group
        max-group: 1     # maximum number to spawn in a group
        biomes: [1,2,3,4,5,6,17,18,19,20,27,28,32,33,34,35,36,
                 37,38,39,129,130,131,132,133,134,156,157,160,
                 161,162,163,164,165,166,167]


# Iron Golem
<img alt="Minecraft Iron Golem" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/0d/Iron_Golem.png" height=120 align=right>

Iron golem text...

**Permissions**:
- *`allow.ride.iron_golem`* - Allows players to ride iron golems

**Configuration**:

    iron_golem:
      enabled: false     # enable iron golem as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Llama
<img alt="Minecraft Llama" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/4/4a/Creamy_Llama.png" height=100 align=right>

Llama text...

**Permissions**:
- *`allow.ride.llama`* - Allows players to ride llamas

**Configuration**:

    llama:
      enabled: false     # enable llama as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 1.0   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      caravan: true      # create caravan while riding llama


# Magma Cube
<img alt="Minecraft Magma Cube" src="https://vignette.wikia.nocookie.net/mineplex/images/e/ed/Magma_Cube.png/revision/latest?cb=20150521165947" height=90 align=right>

Magma cube text...

Holding `spacebar` will charge up the magma cube's jump height, making it jump higher.

**Permissions**:
- *`allow.ride.magma_cube`* - Allows players to ride magma cubes
- *`allow.special.magma_cube`* - Allows players to charge up magma cube's jump height

**Configuration**:

    magma_cube:
      enabled: false     # enable magma cube as a ridable entity
      speed: 1.0         # riding speed modifier
      ride-in-water: true # allow mob to be ridden in water


# Mooshroom
<img alt="Minecraft Mooshroom" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/b/bb/Mooshroom.png" height=100 align=right>

Mooshroom text...

**Permissions**:
- *`allow.ride.mooshroom`* - Allows players to ride mooshrooms

**Configuration**:

    mooshroom:
      enabled: false     # enable mooshroom as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Ocelot
<img alt="Minecraft Ocelot" src="https://vignette.wikia.nocookie.net/minecraft/images/7/70/Cats.gif/revision/latest?cb=20120217150254" height=50 align=right>

Ocelot text...

**Permissions**:
- *`allow.ride.ocelot`* - Allows players to ride ocelots

**Configuration**:

    ocelot:
      enabled: false     # enable ocelot as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Parrot
<img alt="Minecraft Parrot" src="https://vignette.wikia.nocookie.net/minecraft/images/3/3d/Parrots.gif/revision/latest?cb=20170622145752" height=90 align=right>

Parrot text...

**Permissions**:
- *`allow.ride.parrot`* - Allows players to ride parrots

**Configuration**:

    parrot:
      enabled: false     # enable parrot as a ridable entity
      speed: 1.0         # riding speed modifier
      vertical: 1.0      # vertical boost when pressing spacebar
      gravity: 0.04      # amount of gravity while not in motion
      ride-in-water: true # allow mob to be ridden in water


# Pig
<img alt="Minecraft Pig" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/3/30/Pig.png" height=75 align=right>

Pig text...

**Permissions**:
- *`allow.ride.pig`* - Allows players to ride pigs

**Configuration**:

    pig:
      enabled: false     # enable pig as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.5   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      saddle-back: true  # Get your saddle back by shift clicking the pig


# Phantom
<img alt="Minecraft Phantom" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/e/ed/Phantom.gif" height=100 align=right>

Phantom text...

**Permissions**:
- *`allow.ride.phantom`* - Allows players to ride phantoms
- *`allow.shoot.phantom`* - Allows players to make phantoms spit flames

**Configuration**:

    phantom:
      enabled: false     # enable phantom as a ridable entity
      speed: 1.0         # riding speed modifier
      gravity: 0.05      # amount of gravity while not in motion
      ride-in-water: false # allow mob to be ridden in water
      fall-damage: true  # damage if fall too quickly
      burn-in-sun: true  # burn in sunlight
      shoot-damage: 1.0  # damage per hit (1 heart = 2.0 damage)


# Polar Bear
<img alt="Minecraft Polar Bear" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/7/78/Polar_Bear.png/280px-Polar_Bear.png?version=14e1930c8cef3a215dc6c075c103a94c" height=100 align=right>

Polar bear text...

**Permissions**:
- *`allow.ride.polar_bear`* - Allows players to ride polar bears

**Configuration**:

    polar_bear:
      enabled: false     # enable polar bear as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      stand: true        # make polar bear stand and roar with spacebar


# Pufferfish
<img alt="Minecraft Pufferfish" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_pl_gamepedia/thumb/d/d6/Rozdymka_%28mob%29_ma%C5%82a.png/120px-Rozdymka_%28mob%29_ma%C5%82a.png?version=9a14898a8cc2ec64817dc1e7a55337ee" height=80 align=right>

Pufferfish text...

**Permissions**:
- *`allow.ride.pufferfish`* - Allows players to ride pufferfish

**Configuration**:

    pufferfish:
      enabled: false     # enable pufferfish as a ridable entity
      speed: 1.0         # riding speed modifier


# Rabbit
<img alt="Minecraft Rabbit" src="https://vignette.wikia.nocookie.net/minecraft/images/f/fd/Rabbit.png/revision/latest?cb=20140703051355" height=80 align=right>

Rabbit text...

**Permissions**:
- *`allow.ride.rabbit`* - Allows players to ride rabbits

**Configuration**:

    rabbit:
      enabled: false     # enable rabbit as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      ride-in-water: true # allow mob to be ridden in water


# Salmon
<img alt="Minecraft Salmon" src="https://vignette.wikia.nocookie.net/minecraft/images/7/75/Salmon_fish.png/revision/latest?cb=20180222214756" height=70 align=right>

Salmon text...

**Permissions**:
- *`allow.ride.salmon`* - Allows players to ride salmon

**Configuration**:

    salmon:
      enabled: false     # enable salmon as a ridable entity
      speed: 1.0         # riding speed modifier


# Sheep
<img alt="Minecraft Sheep" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/6/69/White_Sheep.png/160px-White_Sheep.png?version=607415fa8980cce85c7a1165022314fd" height=100 align=right>

Sheep text...

**Permissions**:
- *`allow.ride.sheep`* - Allows players to ride sheep

**Configuration**:

    sheep:
      enabled: false     # enable sheep as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Shulker
<img alt="Minecraft Shulker" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/0/06/Shulker.png/150px-Shulker.png?version=5c80c38e6cb30bfc1d2894dbf06c3b97" height=100 align=right>

Shulker text...

**Permissions**:
- *`allow.ride.shulker`* - Allows players to ride shulkers
- *`allow.shoot.shulker`* - Allows players to make shulkers shoot bullets

**Configuration**:

    shulker:
      enabled: false     # enable shulker as a ridable entity
      peek-height: 33    # height of shulker lid to be open when riding
      shoot:
        cooldown: 10     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        damage: 4.0      # damage per hit (1 heart = 2.0 damage)


# Silverfish
<img alt="Minecraft Silverfish" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/b/b9/Silverfish.png" height=50 align=right>

Silverfish text...

**Permissions**:
- *`allow.ride.silverfish`* - Allows players to ride silverfish

**Configuration**:

    silverfish:
      enabled: false     # enable silverfish as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Skeleton
<img alt="Minecraft Skeleton" src="https://vignette.wikia.nocookie.net/minecraft/images/2/23/Skeleton.png/revision/latest?cb=20130120052248" height=100 align=right>

Skeleton text...

**Permissions**:
- *`allow.ride.skeleton`* - Allows players to ride skeletons

**Configuration**:

    skeleton:
      enabled: false     # enable skeleton as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water

# Skeleton horse
<img alt="Minecraft Skeleton Horse" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/d/de/Skeleton_Horse.png/200px-Skeleton_Horse.png?version=2de04dfea189102e515f7e0e22131f1e" height=110 align=right>

Skeleton horse text...

**Permissions**:
- *`allow.ride.skeleton_horse`* - Allows players to ride skeleton horses

**Configuration**:

    skeleton_horse:
      enabled: false     # enable skeleton horse as a ridable entity
      step-height: 1.0   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Slime
<img alt="Minecraft Slime" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/3/38/Slime.png" height=90 align=right>

Slime text...

Holding `spacebar` will charge up the slime's jump height, making it jump higher.

**Permissions**:
- *`allow.ride.slime`* - Allows players to ride slimes
- *`allow.special.slime`* - Allows players to charge up slime's jump height

**Configuration**:

    slime:
      enabled: false     # enable slime as a ridable entity
      speed: 1.0         # riding speed modifier
      ride-in-water: true # allow mob to be ridden in water


# Snow Golem
<img alt="Minecraft Snow Golem" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/c/c2/Snow_Golem.png" height=100 align=right>

Snow golem text...

**Permissions**:
- *`allow.ride.snow_golem`* - Allows players to ride snow golems

**Configuration**:

    snow_golem:
      enabled: false     # enable snow golem as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      damage:
        when-hot: true   # snowman takes damage when wet (rain/water)
        when-wet: true   # snowman takes damage when too hot (hot biomes)
      snow-trail: true   # leave a snow layer on ground where snowman walks


# Spider
<img alt="Minecraft Spider" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/8/84/Spider.png" height=90 align=right>

Spider text...

**Permissions**:
- *`allow.ride.spider`* - Allows players to ride spiders

**Configuration**:

    spider:
      enabled: false     # enable spider as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      ride-in-water: true # allow mob to be ridden in water
      climb-walls: true  # enable climbing walls
      climb-speed: 1.0   # speed of vertical climb


# Squid
<img alt="Minecraft Squid" src="https://vignette.wikia.nocookie.net/minecraft/images/8/81/Squid.png/revision/latest?cb=20180521092035" height=120 align=right>

Squid is a water mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Looking up or down with the mouse while pressing the `W` or `S` keys will cause the squid to swim up or down.

Pressing `spacebar` makes the squid squirt ink. You can edit the cooldown for this special ability with the `squid.ink-cooldown` setting.

**Permissions**:
- *`allow.collect.squid`* - Allows players to collect squids in water buckets
- *`allow.ride.squid`* - Allows players to ride squids
- *`allow.special.squid`* - Allows players to make squids squirt ink

**Configuration**:

    squid:
      enabled: false     # enable squid as a ridable entity
      speed: 1.0         # riding speed modifier
      ink-cooldown: 40   # how many ticks for squirt ink cooldown


# Stray
<img alt="Minecraft Stray" src="https://vignette.wikia.nocookie.net/minecraft/images/b/b6/Straypng.png/revision/latest?cb=20160526041916" height=120 align=right>

Stray text...

**Permissions**:
- *`allow.ride.stray`* - Allows players to ride stray zombies

**Configuration**:

    stray:
      enabled: false     # enable stray as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Tropical Fish
<img alt="Minecraft Tropical Fish" src="https://vignette.wikia.nocookie.net/minecraft/images/3/38/Tropical_Fish_2.png/revision/latest?cb=20180309221346" height=60 align=right>

Tropical fish text...

**Permissions**:
- *`allow.ride.tropical_fish`* - Allows players to ride tropical fish

**Configuration**:

    tropical_fish:
      enabled: false     # enable tropical fish as a ridable entity
      speed: 1.0         # riding speed modifier


# Turtle
<img alt="Minecraft Turtle" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/e/e9/Turtle.png" height=70 align=right>

Turtle text...

**Permissions**:
- *`allow.collect.turtle`* - Allows players to collect turtles in water buckets
- *`allow.ride.turtle`* - Allows players to ride turtles

**Configuration**:

    turtles:
      enabled: false     # enable turtles as a ridable entity
      speed:
        on-land: 1.0     # riding speed modifier on land
        in-water: 1.0    # riding speed modifier in water
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)


# Vex
<img alt="Minecraft Vex" src="https://vignette.wikia.nocookie.net/minecraftpocketedition/images/4/4f/Vex.gif/revision/latest?cb=20170710013128" height=70 align=right>

Vex is a flying mob type.

Using the `W` `A` `S` and `D` keys you can move them around in the direction you want to move them. You can adjust it's movement speed using the `speed` setting in the config.

Use the mouse to look up or down while pressing `W` to make the vex fly up or down.

If `noclip` is set to `true` the vex will be able to fly through walls and the ground. The player **will** take suffocation damage as a "cost" to use this ability. Players cannot go below Y coordinate 0 (hardcoded into plugin).

**Permissions**:
- *`allow.ride.vex`* - Allows players to ride vex

**Configuration**:

    vex:
      enabled: false     # enable vex as a ridable entity
      speed: 1.0         # riding speed modifier
      noclip: false      # set to true to allow clipping through walls
      ride-in-water: true # allow mob to be ridden in water


# Villager
<img alt="Minecraft Villager" src="https://media.forgecdn.net/avatars/86/315/636207926016331872.png" height=100 align=right>

```diff
- WARNING: DO NOT enable this if you use another
- plugin with custom NPCs, like Citizens, etc
```

Villager text...

**Permissions**:
- *`allow.ride.villager`* - Allows players to ride villagers

**Configuration**:

    villager:
      enabled: false     # enable villager as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Vindicator
<img alt="Minecraft Vindicator" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/c/c6/Vindicator_attacking.png" height=100 align=right>

Vindicator text...

**Permissions**:
- *`allow.ride.vindicator`* - Allows players to ride vindicators

**Configuration**:

    vindicator:
      enabled: false     # enable vindicator as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Witch
<img alt="Minecraft Witch" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/e/e6/Witch.png" height=120 align=right>

Witch text...

**Permissions**:
- *`allow.ride.witch`* - Allows players to ride witches
- *`allow.shoot.witch`* - Allows players to make witches throw potions

**Configuration**:

    witch:
      enabled: false     # enable witch as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
      shoot:
        cooldown: 40     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        potion: "harming" # for complete list of available potion names see https://minecraft.gamepedia.com/Potion#Item_data


# Wither
<img alt="Minecraft Wither" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/a/aa/Wither.png/250px-Wither.png?version=26ab686c525cc408d78196b088e7048f" height=150 align=right>

Wither text...

**Permissions**:
- *`allow.ride.wither`* - Allows players to ride withers
- *`allow.shoot.wither`* - Allows players to make withers shoot skulls

**Configuration**:

    wither:
      enabled: false     # enable wither as a ridable entity
      speed: 1.0         # riding speed modifier
      ride-in-water: true # allow mob to be ridden in water
      shoot:
        cooldown: 20     # ticks to wait between shooting
        speed: 1.0       # projectile speed
        damage: 1.0      # damage per hit (1 heart = 2.0 damage)
        heal: 1.0        # how much health to "steal" from entities per hit
        grief: true      # whether wither skulls can damage the blocks in the world
        effect-duration: 10 # long (in seconds) the "wither" effect is effective for


# Wither Skeleton
<img alt="Minecraft Wither Skeleton" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/c/cd/Wither_Skeleton.png" height=130 align=right>

Wither skeleton text...

**Permissions**:
- *`allow.ride.wither_skeleton`* - Allows players to ride wither skeletons

**Configuration**:

    wither_skeleton:
      enabled: false     # enable wither skeleton as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Wolf
<img alt="Minecraft Wolf" src="https://vignette.wikia.nocookie.net/minecraft360/images/7/78/Wolf_Animated_GIF.gif/revision/latest?cb=20160120151712" height=70 align=right>

Wolf text...

**Permissions**:
- *`allow.ride.wolf`* - Allows players to ride wolves

**Configuration**:

    wolf:
      enabled: false     # enable wolf as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Zombie
<img alt="Minecraft Zombie" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/c/c3/Zombie.png/163px-Zombie.png?version=1eb9bfbd8bddda1c139e2bf614ee6a97" height=100 align=right>

Zombie text...

**Permissions**:
- *`allow.ride.zombie`* - Allows players to ride zombies

**Configuration**:

    zombie:
      enabled: false     # enable zombie as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Zombie Horse
<img alt="Minecraft Zombie Horse" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/b/b0/Zombie_Horse.png/200px-Zombie_Horse.png" height=110 align=right>

Zombie horse text...

**Permissions**:
- *`allow.ride.zombie_horse`* - Allows players to ride zombie horse

**Configuration**:

    zombie_horse:
      enabled: false     # enable zombie horse as a ridable entity
      step-height: 1.0   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Zombie Pigman
<img alt="Minecraft Zombie Pigman" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/0/09/Zombie_Pigman.png" height=100 align=right>

Zombie pigman text...

**Permissions**:
- *`allow.ride.zombie_pigman`* - Allows players to ride zombie pigmen

**Configuration**:

    zombie_pigman:
      enabled: false     # enable zombie pigman as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water


# Zombie Villager
<img alt="Minecraft Zombie Villager" src="https://d1u5p3l4wpay3k.cloudfront.net/minecraft_gamepedia/thumb/2/26/Zombie_Priest.png/160px-Zombie_Priest.png?version=160235df67645bc9f754b608d3c07008" height=100 align=right>

Zombie villager text...

**Permissions**:
- *`allow.ride.zombie_villager`* - Allows players to ride zombie villagers

**Configuration**:

    zombie_villagers:
      enabled: false     # enable zombie villager as a ridable entity
      speed: 1.0         # riding speed modifier
      jump-power: 0.5    # jumping power (keep in mind they take fall damage)
      step-height: 0.6   # block height of step (1.0 means they can walk up 1 block like horses)
      ride-in-water: true # allow mob to be ridden in water
