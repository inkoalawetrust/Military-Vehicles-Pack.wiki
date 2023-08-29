As you may already know, damage in ZDoom is notjust a simple value to subtract the victims' health by. The damage of attacks can also be multiplied by [[damage factors|https://zdoom.org/wiki/Actor_properties#DamageFactor]]. Which are used by vehicles to act as pseudo-armor. Making them less or sometimes more vulnerable to certain types of damage. And the mod also includes some custom generic damage types that the vehicles and my other mods use.

This page lists the default vehicle damage factors, shared by all MVP vehicles unless specified on a vehicles' page. And most of the custom damage types the mod and the Smart Marines use.

# Damage types
#### Explosion/Explosive/ExplosiveImpact
Generic damage types for explosions, the explosions produced by the MVP (Such as death effects, explosive attacks, etc) use these types. Usually all 3 of these types have the exact same value since they are just synonyms. The _ExplosiveImpact_ type itself is not used by the MVP. But it IS used by [[Project Brutality|https://github.com/pa1nki113r/Project_Brutality]].
#### Shrapnel
Generic damage type that is presumably used by most mods for, well, shrapnel. Brutal Doom uses this type for its' frag grenades.
#### Plasma
Generic damage type that is presumably used for plasma attacks. Brutal Doom uses this too, but most mods with plasma weapons probably do too.
#### Grenade
A generic damage type presumably used by at least some mods for grenade blasts. In the future, marine grenades will use this damage type instead of _MarineGrenade_.
#### Autocannon
Damage type used by autocannon projectiles (Like MVP_AutocannonShell), such as the ones fired by the APCs' autocannon. The direct impact of autocannon shells uses this type, while the resulting explosion itself, if any, uses _Explosive_.

The real world equivalent of this damage type is a 30mm autocannon shell, like the ones used on the autocannon turrets of the Lazar 3, which the APC is based on. Perhaps in the future I could add a SmallAutocannon (20/25mm) and LargeAutocannon (37mm) damage type.
#### RifleBullet
Used by the rifle rounds (MVP_RifleBullet) fired by the smaller machine guns mounted on vehicles, such as the machine gun mounted on top of the APCs' autocannon turret. In the future the MarineRifle and MarineHMG damage types will likely be replaced with SmallRifleBullet (5.56mm NATO) and LargeRifleBullet (12.7m NATO) types. To be more agnostic name wise.

The real world equivalent of this damage type is the 7.62mm NATO round.

> NOTE: Since I plan to eventually rewrite the Smart Marines, these marine damage types will eventually be replaced with more generically named ones.
#### MarineGrenade
The damage type used by the SmartMarines' grenades.
#### MarineRifle
The damage type used by the hitscan attack of the marines' rifles. Since small vehicle MGs fire more damaging bullets, this is assumed to be 5.56mm rounds. Like the ones used on the M4 Carbine.
#### MarineHMG
The damage type used by the bullets fired by the turret emplacements in the Smart Marine mod, which marines and players can use. Also used in the MVP for the large machine gun weapons like the turrets' machine gun turret. This is assumed to be the 12.7mm/.50 BMG round. And the large bullet round.
#### Shell
The damage type used by the [[tanks|Main Battle Tank]]' HEAT shell. And the generic MVP damage type for large artillery shells.
### APShell
The damage type used by the tanks' APFSDS shell.
# Default damage factors

All damage: 0.9x

Drowning/Poison/PoisonCloud: 0.0x, since the vehicles are not themselves alive, they are not affected by these effects.

Melee: 0.2x

Electric: 0.2x

Explosion/Explosive/ExplosiveImpact: 0.75x

Grenade: 0.7x

Hitscan: 0.8x, internally, this is the default generic damage type actually used by hitscan attacks. And therefore should cover most modded hitscans.

Shrapnel: 0.6x

Fire: 0.8x

Crush: 1.5x

Disintegrate: 1.5x

Railgun: 2.0x

Falling: 1.25x

MarineHMG: 0.8x
MarineGrenade/MarineRifle: 0.7x
