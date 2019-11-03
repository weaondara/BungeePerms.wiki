## Properties:
* **Name**: The name of the group
* **Inheritances**: Groups of which permissions are inherited 
* **Timed inheritances**: Groups of which permissions are inherited temporarly
* **Permissions**: The permissions of this group. (default: no permissions)
* **Timed permissions**: The timed permissions of this group. (default: no permissions)
* **Rank**: Determines the order of groups in the same ladder. The lower the value the higher the group is in the ladder. (default: 1000 (1500 on group creation))
* **Weight**: Determines which group is the primary group of a player. The group with the lowest value of all groups the player is in is the primary group. (default: 1000 (1500 on group creation))
* **Ladder**: Allows grouping of groups. Group with same ladder build a chain. The Pro/Demote command will take the next group according to rank of the groups in the ladder. (default: default)
* **Default**: Determines if this group should be added to new users automatically. (default: false)
* **Display**: A option to set a display name of a group. (default: \<not set\>)
* **Prefix**: A option to set a prefix of a group. This will be seen in chat plugins if configured. (default: \<not set\>)
* **Suffix**: A option to set a suffix of a group. This will be seen in chat plugins if configured. (default: \<not set\>)
