![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/mbt/Sprites/Vehicles/MBT/MMBT%5B2.png)

Health: 6000

Class name: MVP_MBT

Editor name: Main Battle Tank

Editor folder: Vehicles/Tanks
Editor number: 17016

### [[Aliases]]
* MVP_MBT_MG: Spawn the tank with it's 12.7mm remote weapon station.
* MVP_MBT_Minigun: Spawn the tank with it's 7.62mm minigun RWS.
* MVP_MBT_Full: Spawn the tank with both of its' active protection systems enabled. Each of them have a default cooldown of 1 second.
* MVP_MBT_Full_MG: Ditto, but with the 12.7mm included.
* MVP_MBT_Full_Minigun: Ditto, but with the minigun included.

### [[Damage factors|Damage factors and types]]
* All damage: 0.6x
* Explosion/Explosive/ExplosiveImpact: 0.5x
* Grenade: 0.4x
* Hitscan: 0.55x
* Fire: 0.3x
* Plasma: 0.5x
* Shell: 0.7x (Generic damage type for large shells used by the MVP)
* TankShell: 0.7x (Possible alternative damage type for tanks made by others)
* APShell: 1.0x (The APFSDS shells' damage type)
* MarineHMG: 0.2x
* MarineGrenade: 0.55x
* MarineRifle: 0.5x
* Autocannon: 0.25x
* Shrapnel: 0.2x
* RifleBullet: 0.1x
* Missile: 0.7x
* AntiAir: 0.3x

### Description
TODO: Write the rest of the article.

### Shell types
The tanks' turret has several ammunition types it can switch between. Which also make it adjust it's target prediction based on the current rounds' velocity.

#### HEAT
(Add in-universe descriptions, followed by in-game explanations)
##### Conditions
(When does the tank pick this)
#### APFSDS
Ditto
##### Conditions
#### ATGM
Ditto
##### Conditions

### Remote weapon stations
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/WikiFiles/RWS.png)
The tank has two optional remote weapon stations that can be attached to the turret using the User_RWS variable.

### Defenses
In addition to all its' attacks, the tank also has 4 different methods for defending itself.

#### Smokescreens
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/WikiFiles/Smokescreen.png)

If the tank determines it is in too great of a danger, it will deploy a temporary smoke screen for a few seconds and stay in place. Which will make it harder for enemies to aim at both the tank [[and any actors trying to aim through the smoke|https://github.com/inkoalawetrust/Military-Vehicles-Pack/wiki#global-mod-changes]]*.

##### Conditions
The tank decides to deploy smoke based on how overall dangerous enemies around the hulls' target (Or if it has none, the hull itself) are. In addition, it becomes extra likely to deploy smoke if the hulls' target is extra dangerous. If -fastmonsters is on, it becomes even more overall likely to deploy smoke, since fast projectiles are more dangerous.

#### Hull down
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/WikiFiles/Hull%20down.png)

When driving around, the tank can stop moving and take a hull down position behind any piece of level geometry that is 45 map units above the tanks' bottom, and less than 77 map units above the tank. This works similar to how marines can take cover, except that the tank ignores other solid actors, since enemy APFSDS rounds can punch straight through them. This defense can be disabled with User_NoHullDown.

##### Conditions
The tank hull will exit this position if 5 to 10 seconds have passed since the covering level geometry have moved away, the turret has had no target, or the turrets' target has not been in the turrets' sight. It will also immediately begin moving again if the turret is trying to aim too high or low down, there is too much danger within 512 MU of the tank, or there is an enemy within 192 MU or less of the tank.

>Note: Keep in mind that the lower you set the cooldown period of the two APS, the more performance intensive they become.
#### Hard-kill APS
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/WikiFiles/APS.png)

The tank can optionally defend itself with a [[hard-kill APS|https://en.wikipedia.org/wiki/Active_protection_system#Hard-kill_measures]]. Which will shoot down incoming enemy projectiles in a 360 degree, 640 map unit radius around the tank. And prioritizes the most powerful projectile that is about to hit the tank. The cooldown for this APS can be set with User_APSDelay.

##### Conditions
The hard-kill APS can shoot down any projectile with a [[velocity|https://zdoom.org/wiki/Actor_properties#Speed]] below 200 map units per tick (218 m/s), with a 100% success rate, this includes all vanilla projectiles and enemy ATGMs. However, if the projectile is faster than 200 mu/tic, it's chance of shooting it down begins to rapidly decline with every bit of velocity over the speed limit. Any projectiles going above 327 mu/tic (357 m/s) are impossible to stop. For example, the APS can block bullets, but not always, is even less likely to block HEAT shells, and will never be able to stop an incoming APFSDS dart.

#### Soft-kill APS
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/WikiFiles/AltAPS.png)

In addition, the tank also has a [[soft-kill APS|https://en.wikipedia.org/wiki/Active_protection_system#Soft-kill_measures]], which can disrupt any enemy homing projectiles in front of the tanks' turret, within a 1024 MU radius. Causing them to begin flying in random directions and crashing. Including ATGMS.

## Projectile deflection

## See also
- [[SPAAG]]
- (Add links to other tank variants in the future.)