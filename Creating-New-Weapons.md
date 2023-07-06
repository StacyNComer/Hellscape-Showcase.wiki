This guide will go over how to add/change weapon in the Hellscape project, these being the game's foci (wands, staffs, etc.) and spells.

# Changing Weapon Stats
You can change the stats of any weapon by editing the values under "Weapon / Weapon Stats" in its blueprints. Weapon stats are also instance-editable. For instance, if you want a version of the Laser Staff that deals Ice damage, you could simply duplicate one of the currently placed staves and change its Attack Damage Type to Freezing.

# Attack Damage Type Colors
Every Attack Damage Type has a color associated with it. Changing a weapon's Attack Damage Type automatically changes the color of projectiles and particle effects which are set up for this.

Unfortunately, the color of the Foci/Spell models or icons do not yet change based on the damage type.

# Changing Weapon Names/Icons
A weapon's inventory Name/Icon can be changed via values under "Item Display" in their blueprints. These values are also instance editable.