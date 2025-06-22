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