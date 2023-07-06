This guide will go over how to add/change weapon in the Hellscape project, these being the game's foci (wands, staffs, etc.) and spells.

# Changing Weapon Stats
You can change the stats of any weapon by editing the values under "Weapon / Weapon Stats" in its blueprints. Weapon stats are also instance-editable. For instance, if you want a version of the Laser Staff that deals Ice damage, you could simply duplicate one of the currently placed staves and change its Attack Damage Type to Freezing.

# Attack Damage Type Colors
Every Attack Damage Type has a color associated with it. Changing a weapon's Attack Damage Type automatically changes the color of projectiles and particle effects which are set up for this.

Unfortunately, the color of the Foci/Spell models or icons do not yet change based on the damage type.

# Changing Weapon Names/Icons
A weapon's inventory Name/Icon can be changed via values under "Item Display" in their blueprints. These values are also instance editable.

# Creating New Weapon Types
All weapon blueprints are derived from either the FocusBase or SpellBase classes written in C++. The most important methods for both weapon types are the **Attempt Cast** function and **Cast** event.

The **Attempt Cast** function checks if all of the weapon's requirements (mana/cooldown/etc.) are met. If all of these checks succeed, the Cast event is invoked.

The **Cast** event decides what happens when the weapon is used successfully. It is made to be implemented in blueprints for each weapon type.

Foci and Spells both have slightly different ways of having their functionality implemented.

## Foci
By default, Foci do not call the Attempt Cast function. If you want to quickly set up a custom made Focus, simply create a new blueprint class derived from the "BP_FocusRapidFireBase" class. This subclass will call Attempt Cast each tick that the "Fire" input (left mouse) is held down, so you only need to implement the Cast event.

When the "Fire" input is pressed, an **isCasting** boolean is set to true and a **StartCasting** event is invoked. When the "Fire" button is released, IsCasting is set to false and a **StopCasting** event is invoked. It is up to each subclass to use isCasting and its related events to decide when to call Attempt Cast. This is to allow different firing modes for different Foci, such as being semi-automatic or charged.

## Spells
The Attempt Cast function for equipped spells is already bound to the player's input via C++. You only need to implement the "Cast" event to make a spell work properly.

