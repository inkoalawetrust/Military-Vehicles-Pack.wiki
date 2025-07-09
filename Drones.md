This page is a list of all the drone NPCs currently available in the MVP.

# Loitering Munition
![](https://github.com/inkoalawetrust/Military-Vehicles-Pack/blob/main/Sprites/Vehicles/Panopticon/Loitering%20Munition/PND1E2E8.png?raw=true)

Health: 15

Class name: MVP_KamikazeDrone

Editor name: Loitering Munition

Editor folder: Vehicles/Panopticon

Editor number: 17024

### Description
> The SB27 is the latest model of the AAFs' primary personal loitering munition, not quite as sophisticated as its larger cousins, but the simplicity comes at the benefit of mass production, although there's no exact public figure, it's estimated that the AAF has at least several million of them in stockpiles alone, with the ability to easily manufacture hundreds of thousands of them per day even at peace time. This particular model first entered production in 2027 (Hence the name, literally "Drone Bomb 2027"), and besides being manually controllable, is also equipped with a very simple onboard AI, just enough for it to reach its' target. It is relatively fast at speeds of about 20-30 m/s, and makes up for its' relative fragility through it's small size and large numbers. Besides being used to actually attack targets, it is also commonly used as a distraction for keeping enemy forces busy, be it in tactical (i.e one AAF soldier deploying a few in a firefight) or operational (i.e a dedicated platform deploying hundreds or thousands of SB27s) scales.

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
The quadcopter is a nimble flying drone that can fire on the move, dodge projectiles, stay away from enemies and other threats like hazards, scale incoming obstacles in advance, and even walk on the ground. It's armed with a small machine gun that it fires in bursts of 3, and while it's not particularly durable, it makes up for it by being a much smaller and nimbler target that doesn't need to ever stop to fire (And there being copious amounts of them).

In addition to their flying mode, they can also land on the ground and walk around, which they sometimes do when idle, or when chasing a target and happen to be close to the ground (In that case, they are also even more likely to do it if there's little airspace), and will take off again when the situation is too dangerous, they can't fire at their target, or their target is unreachable on foot. When walking, they are much slower, but can get away with firing much longer bursts (Albeit with recoil and less accuracy) than they would in the air. Placing a drone on the floor will also make it initially spawn on the ground.

Like other vehicles, the drones support NPC orders like wandering, staying still, and following.

### Gyrojet variant
Class name: MVP_GyrojetQuadcopter

Editor name: Quadcopter (Gyrojet)

Editor folder: Vehicles/Panopticon

Editor number: 17026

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

The original, much bigger variant of the tracked drone. It fires more powerful 7.62mm bullets and instead of being limited to 3 shots or 1, this drone can switch between firing single accurate shots, decently accurate bursts, or full auto based on the actual chance of hitting its' target at the given range and target size. In addition it is armed with a rocket pod that can fire 3 rockets at a time, that it particularly uses against crowds of enemies and strong enemies.
Besides its' stronger attacks, it also has all the same features as its' smaller version such as dodging, plus a few improved (And more expensive to run) ones like less jittery reversing, and most importantly, being able to take cover from whatever the turret is currently attacking to avoid exposing itself.

### User variables:
Besides supporting the smaller drones' own variables, it also has the following:
- User_NoCover: If turned on, this drone will not search for cover to hide behind when attacking.

# [[Drone swarms|Vehicle groups]]
In addition to working alone, drones can be added together within _MVP_DroneSwarm_ groups, this NPC group type allows drones in it to do the following:
- Drones within the swarm will avoid having overlapping targets, that is, if a drone in the group has the same target as another, it will try finding a different target instead.
- Loitering drones added within the group will pick random quadcopters within the group (If any) to follow around.
- If the groups' leader is not a very [[non-threatening|https://github.com/inkoalawetrust/KAI/wiki/Threat-assessment]] actor or loitering drone, the drones within the group will begin following the leading actor around. Allowing you to assign drone swarms to NPCs and players. For example, you could make a large tracked drone the leader of the swarm (And even add a few of them as members) to have them all follow that larger, more dangerous drone.

[[The method for creating drone swarms is the same as any other NPC groups.|https://github.com/inkoalawetrust/KAI/wiki/KAI_NPCGroup#creategroupacs]]

> ScriptCall ("KAI_NPCGroup","CreateGroupACS","Me and the boys",69,0,"MVP_DroneSwarm");