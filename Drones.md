This page is a list of all the drone NPCs currently available in the MVP.

# Loitering Munition
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Panopticon/Loitering%20Munition/PND1E2E8.png?raw=true)

Health: 15

Class name: MVP_KamikazeDrone

Editor name: Loitering Munition

Editor folder: Vehicles/Panopticon

Editor number: 17024

### Description
> The SB27 is the latest model of one of the AAFs' primary personal loitering munitions, not quite as sophisticated as its larger cousins, but the simplicity comes at the benefit of mass production, although there's no exact public figure, it's estimated that the AAF has at least several tens of millions of them in stockpiles alone, with the ability to easily manufacture millions of them per day even at peace time. This particular model first entered production in 2027 (Hence the name, literally "Drone Bomb 2027"), and besides being manually controllable, is also equipped with a very simple onboard AI, just enough for it to reach its' target. It is relatively fast at speeds of about 20-30 m/s, and makes up for its' relative fragility through it's small size and large numbers. Besides being used to actually attack targets, it is also commonly used as a distraction for keeping enemy forces busy, be it in tactical (i.e one AAF soldier deploying a few in a firefight) or operational (i.e a dedicated platform deploying hundreds or thousands of SB27s) scales.

A very simple NPC, its only purpose is to find an enemy with its' 360 degree vision, and fly within range of them and explode, otherwise it idly flies around in search of targets. Its' explosion has a range of 192 map units (6 meters) and does 128 damage, alongside firing a shower of hitscan shrapnel, and being able to do an extra 16-32 damage to whatever was in front of it at the time of detonation.
They are also fragile, so at 8 or less health, they will spiral out of control and explode, they are immune to the all damage of other friendly drones, preventing them from chain exploding. While for other friendly non-drones, those are immune to the blast itself, but not the shrapnel hitscans.

### User variables
- User_DroneClip: Drones go through other friendly drones, useful if you don't want multiple drones bumping into each other.
- User_Landed: The drone spawns landed on the ground, and takes off when it sees a target, if it loses its' target for whatever reason, will land again.
- User_RandomTarget: Instead of the vanilla behavior of picking the first target in sight, the drone will pick a random target from all enemies in range to attack. This is especially useful in groups for preventing lots of drones dogpiling on the same enemy. 

## Loitering Swarm

![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Editor%20Sprites/MVPEE0.png)

Class name: MVP_DroneGlobSpawner

Editor name: Loitering Swarm

Editor folder: Vehicles/Panopticon

Editor number: 18001

### Description
A simple spawner for spawning large amounts of drones in an area. The loitering drones are randomly placed within the spawners' bounding box, if a position is invalid (Such as if it's blocked or out of bounds), it will try to spawn the drone at a different one up to 32 times, and give up if all attempts fail for that drone. The spawners' friendliness status, TID, angle, and pitch are also passed to the drones.

The spawner has the following custom arguments:
- Amount: How many drones to spawn inside the spawner area.
- Radius, Height: The radius and height of the spawners' bounding box, the size passed will also be visible within UDB.
- Flags: Flags for both the spawner itself and the drones it spawns, the flags are self explanatory from inside UDB.

# Quadcopter
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Panopticon/Quadcopter/Flying/PND2B2B8.png?raw=true)

Health: 50

Class name: MVP_Quadcopter

Editor name: Quadcopter

Editor folder: Vehicles/Panopticon

Editor number: 17025

### Description
> The Hawk 2G (Gunner) drone is one of the AAFs primary small flying combat drones, it is effectively just a conventional walking multirotor drone but with a 5.56mm gun mounted under it, squads often have 1-3 of them assigned for tasks such as surveillance, fighting alongside them (Usually by suppressing enemies), or walking over traps such as landmines. In large contexts they are often deployed by the dozens to thousands to either overwhelm enemies and their defenses by the volume of targets and incoming fire, or to simply serve as distractions and suppression while other units can continue their mission. Similar to loitering munitions like the SB27, H2Gs are mass produced in massive numbers and exist in massive stockpiles, though not quite as large as the SB27 and its' kin. There's estimated to be ~13.2 million H2Gs and H2RBs in active service.

The quadcopter is a nimble flying drone that can fire on the move, dodge projectiles, stay away from enemies and other threats like hazards, scale incoming obstacles in advance, and even walk on the ground. It's armed with a small machine gun that it fires in bursts of 3, and while it's not particularly durable, it makes up for it by being a much smaller and nimbler target that doesn't need to ever stop to fire (And there being copious amounts of them).

In addition to their flying mode, they can also land on the ground and walk around, which they sometimes do when idle, or when chasing a target and happen to be close to the ground (In that case, they are also even more likely to do it if there's little airspace), and will take off again when the situation is too dangerous, they can't fire at their target, or their target is unreachable on foot. When walking, they are much slower, but can get away with firing much longer bursts (Albeit with recoil and less accuracy) than they would in the air. Placing a drone on the floor will also make it initially spawn on the ground.

Like other vehicles, the drones support NPC orders like wandering, staying still, and following.

### Gyrojet variant
Class name: MVP_GyrojetQuadcopter

Editor name: Quadcopter (Gyrojet)

Editor folder: Vehicles/Panopticon

Editor number: 17026

> The Hawk 2 Rocket Bullet is simply the name of Hawk 2 walking multirotors that are instead armed with smart rocket propelled guns, which they are named after. Unlike the H2Gs' normal gun, the H2RBs' gun fires rocket-propelled explosive bullets, which are slower than the H2Gs' normal gun but have the advantage of being able to track targets using a very simple and mass producible system. These rounds can either be normal exploding rounds or small shaped charges (Although they only partly make up for the lack of penetration compared to a conventional gun).

This is an orange colored variant of the normal quadcopter, it's only real difference from the normal quadcopters is that it fires recoilless explosive gyrojet rounds instead of normal bullets, which can also track enemies for as long as their engines are active.

### User variables
- [[User_RetreatDistance|Shared-vehicle-user-variables#general-user-variables]]: How much distance the drone keeps from very dangerous enemies, default is 384 map units. Setting this to -1 turns off the drone from keeping any distance at all, even from targets below the threshold, however it will still keep a minimum distance to not bump right at enemies.
- [[User_NoHeadlights|Shared-vehicle-user-variables#general-user-variables]]: Turns off the single front eye light on the drone.
- User_DodgeRange: How close projectiles must be for the drone to dodge them, default range is 256. -1 turns off projectile dodging entirely, which also happens to make them a lot less dangerous.
- User_NoWalking: Turns off the drones' ability to walk on the ground entirely.

# Tracked drone
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Editor%20Sprites/MVPEF2.png)

Health: 60

Class name: MVP_GunDrone

Editor name: Tracked Drone

Editor folder: Vehicles/Panopticon

Editor number: 17027

### Description
> The MUSC-4A is a very simple drone, essentially just being a tracked drone with a stripped 5.56mm gun mounted on it. It's -17 designation indicates that it's the 17 variant/version of the basic MUSC-4 design. It serves similar purposes to other similar basic drones, such as simple reconnaissance and fire support on behalf of infantry units and other more sophisticated drones. In a squad, there are usually 1-3 of these drones assigned, often used for simple suppressive fire or just moving ahead of the infantry to catch any potential enemy fire instead, or simply driven over mines and other traps. There's estimated to be around 19 million R-3s in active service.

A simple small tracked drone, its' only attack is firing a burst of 3 5.56mm bullets, or if the target is too far away, a single more accurate round. It can also try to dodge projectiles, avoid hazards, and keeps a certain amount of distance from its' target based on how dangerous it is, keeping double that distance when low on health, and reversing if the target is TOO close. It also drives away from its' turrets target if said target is too high up for the turret to hit it, so that it can get a better shot.

This drone is essentially the closest thing in the MVP to Doom's vanilla zombieman.

### User variables: 
- User_RetreatDistance: Since the drone keeps different amounts of distance from its' target based on its' threat level. This variable instead determines the range to the target at which the drone will start reversing away instead. Default is 256
- User_DodgeRange: How close projectiles can get to the drone before it begins driving away from them. Default is 384.

# Large tracked drone
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Editor%20Sprites/MVPEF8.png)

Health: 250

Class name: MVP_BigGunDrone

Editor name: Large Tracked Drone

Editor folder: Vehicles/Panopticon

Editor number: 17028

### Description
> The MUGSC-4A is a large ground drone designed for suppressive fire and general frontline combat. While almost all AAF drones are highly intelligent; unlike smaller drones such as the MUSC-4 (It and its' variants being a much smaller version of the MUGSC-4), the MUGSC-4A is still much more capable of standing on its' own even in low numbers due to being far tougher and more armed than its' smaller brethren. The MUGSC-4A is armed with a 7.62mm machine gun and a 70mm rocket pod. Unlike more fodder designs such as the Hawk 2 and R-3, it is often used alongside infantry on much more equal footing, instead of simply and wholy being an extension of said infantry. It is also one of the primary drones used in fully mechanized formations, although its' autonomy (Such as navigating interior environments) is still limited due to its' body being a tracked chassis.

The original, much bigger variant of the tracked drone. It fires more powerful 7.62mm bullets and instead of being limited to 3 shots or 1, this drone can switch between firing single accurate shots, decently accurate bursts, or full auto based on the actual chance of hitting its' target at the given range and target size. In addition it is armed with a rocket pod that can fire 3 rockets at a time, that it particularly uses against crowds of enemies and strong enemies.
Besides its' stronger attacks, it also has all the same features as its' smaller version such as dodging, plus a few improved (And more expensive to run) ones like less jittery reversing, and most importantly, being able to take cover from whatever the turret is currently attacking to avoid exposing itself.

### User variables:
Besides supporting the smaller drones' own variables, it also has the following:
- User_NoCover: If turned on, this drone will not search for cover to hide behind when attacking.
- User_NoRockets: If turned on, this drone will never use its rocket pod.

# Strider
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Panopticon/Strider/Idle/PNS3A2.png?raw=true)

Health: 600

Class name: MVP_Strider

Editor name: Strider

Editor folder: Vehicles/Panopticon

Editor number: 17029

### Description
> Originally designed as a security drone for UAC and other government facilities, made to handle nothing more dangerous than a riot or an SMG. The R-11-B Paŝegulo was adopted by the AAF in 73 as a frontline combat drone, this military variant, designed as a large infantry drone and armed with a variety of weapons such as lethals grenade launchers and miniguns, has proven a capable asset with its' armaments, flexibility, and speed, having seen widespread use in the past decade.

A large bipedal robot, it's armed with a nose mounted machine gun, two miniguns, two rocket pods, a grenade launcher, lasers, and can also use its' legs to perform melee attacks, and uses all of those weapons appropriately. The nose gun itself can switch between single shot, burst, and full auto based on its' chance of hitting its' target, it also uses the grenade launcher mainly to fire over obstacles like walls that enemies as hiding behind. It can use its' lasers to shoot down incoming projectiles (optional), and to fire them as a weak, short range hitscan weapon.

Beyond attacks, it can also run, dodge, jump to cross terrain/dodge/fall back etc, take cover, crouch to navigate tight sectors and sneak up on players, retreat from enemies and hazards (Including by walking backwards), and so on. Essentially, it's not a vehicle as much as it is a large infantry unit, so it's closer to [[the marines|https://github.com/inkoalawetrust/Smart-Marines/wiki/Marine]] than any vehicle.

### User variables
Besides supporting the stock variables like User_DefaultOrder, User_SpawnMoving and User_ChaseTime, it also supports:
- User_JumpMode: How far the Strider can jump when navigating terrain, 0 disables jumping for navigation or retreating, 1 uses the default values (Default, obviously), and 1 doubles its' jump height and other jumping properties.
- User_DodgeRange: How close an incoming projectile has to be for the Strider to dodge it, default is 512 map units.
- User_RetreatDistance: How close the Strider's target has to be before it jumps away from them, only affects powerful enemies, default is 512 map units.
- User_NoCover: Disables the Strider from trying to take cover behind nearby objects.
- User_Color: The color of the Strider, available colors are: White, Black, Yellow, Orange, Red, Blue, Default, and Random.
- User_NoParkour: Disables parkouring behavior like crouching under tight spaces, climbing steep inclines like walls, jumping over gaps, etc.
- User_APS: Enables an optional Active Protection System [[similar to the one on the MBT|Main-Battle-Tank#hard-kill-aps]] but with worse performance, allowing the Strider to shoot down incoming slow projectiles, as long as they are not coming in from too high of an angle. Default is 0 (No APS), the value is the cooldown before the Strider can shoot down another projectile again.
- User_NoLaser: Disables the Strider using its' lasers as an offensive weapon.

# [[Drone swarms|Vehicle groups]]
In addition to working alone, drones can be added together within _MVP_DroneSwarm_ groups, this NPC group type allows drones in it to do the following:
- Drones within the swarm will avoid having overlapping targets, that is, if a drone in the group has the same target as another, it will try finding a different target instead.
- Loitering drones added within the group will pick random quadcopters within the group (If any) to follow around.
- If the groups' leader is not a very [[non-threatening|https://github.com/inkoalawetrust/KAI/wiki/Threat-assessment]] actor or loitering drone, the drones within the group will begin following the leading actor around. Allowing you to assign drone swarms to NPCs and players. For example, you could make a large tracked drone the leader of the swarm (And even add a few of them as members) to have them all follow that larger, more dangerous drone.

[[The method for creating drone swarms is the same as any other NPC groups.|https://github.com/inkoalawetrust/KAI/wiki/KAI_NPCGroup#creategroupacs]]

> ScriptCall ("KAI_NPCGroup","CreateGroupACS","Me and the boys",69,0,"MVP_DroneSwarm");