# How to use:

1. Place the following code in an AI group's init field. (Make sure to put it in the groups init field, not a group members field, otherwise the script will stop working when that group member dies)
2. Disable LAMBS on the unit via the LAMBS Danger.fsm tab in group attributes.
3. Save the group as a custom composition.
4. Place the composition in Zeus and the script will automatically get the group to home-in on the nearest blufor unit.

# Notes:
* The script currently targets any none west/opfor unit. This could include any civilians in your mission.
To modify this behaviour change `if (side _target != east` (line 27) to `if (side _target == <insert a side here>` using a side from https://community.bistudio.com/wiki/Side to target a specific side.