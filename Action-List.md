This page list out all the TriggerAction.<br />
All action can be repeated & use in the trigger (Object).<br />

# Trigger<br />
Trigger another Trigger (Object).<br /><br />
**Arguments:**<br />
> [String] Target Trigger Name

# Message<br />
Send message to nearby player(s).<br />
-> Note: if radius is -1, all players who playing this dungeon will receive.<br /><br />
**Arguments:**<br />
> [Location] location<br />
[Double] radius<br />
[String] Message

# Schematic<br />
Allow user to import a schematic.<br />
Provided "transform" option. [On Next Update]<br /><br />
**Arguments:**<br />
> [String] schematic name (without extension)<br />
> [------] transform [On Next Update]

# Teleport<br />
Teleport to a specified location.<br /><br />
**Arguments:**<br />
> [Location] setup on edit session (can be on other world)

# Damage<br />
Damage the target(s) with damage.<br />
@p = all nearby Player(s)<br />
@e = all nearby LivingEntity(-ies) [player included]<br />
@m = all nearby MythicMobs<br />
-> Note: if radius is -1, means damage all entities inside the dungeon.<br /><br />
**Arguments:**<br />
> [Double] damage<br />
[String] target(s) --> options: [@p | @e | @m]<br />
[Double] radius (how close will consider as nearby)

# Potion<br />
Add potion effect to target(s)<br />
<br />**Arguments:**<br />
> type of potion [night_vision | ...]<br />
[Integer] strength (Level)<br />
[Integer] duration (20 = 1 second, 1 = 0.05 second)

# MobSpawner<br />
Add a mob spawner on the location you standing at<br />
<br />**Arguments:**<br />
> [String] spawner name

# RemoveMobSpawner<br />
Remove a mob spawner according to the name<br />
<br />**Arguments:**<br />
> [String] spawner name

# SpawnMob<br />
<br />**Arguments:**<br />
> [String] mob name<br />
> [Integer] amount (the number of mob you want to spawn)

# CheckPoint<br />
Update the Check Point for the playing DungeonSession<br />
<br />**Arguments:**<br />
> [Location] location (which will be the CheckPoint)

# CancelTrigger<br />
Allows you to unregister / cancel a (working) trigger (DungeonTrigger)<br />
<br />**Arguments:**<br />
> [String] name of the target trigger