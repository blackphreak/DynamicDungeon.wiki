The trigger that used in this project. Allow user to do some actions when a condition is met.

Attributes:<br />
* Trigger Name: the name of the trigger, used to identify this trigger.<br />
* Trigger Delay: determined how long to delay before do the actions.<br />
* Repeat: determined how many times will this trigger can be triggered.<br />
  -> please note that, if Repeat is set to -1, it will never stop until the DungeonSession has been killed<br />
* Period: when the Repeat is greater than 0, this determined the delay of doing these actions again.<br />
* Action(s): allow user to setup a number of action.<br />

## Trigger List:<br />
|TriggerType|Description|
|-----------|-----------|
|LocationTrigger|triggers when a player walked through the location (or within an area)|
|InteractTrigger|triggers when a player interact with the target block (including button, sign, etc.)|
|MobKillTrigger|triggers when a player killed a target MythicMob|
