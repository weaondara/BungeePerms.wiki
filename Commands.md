/bungeeperms - Welcomes you to BungeePerms

/bungeeperms help - Shows this help

/bungeeperms reload - Reloads the permissions

/bungeeperms users [-c] - Lists the users [or shows the amount of them]

/bungeeperms user <username> info - Shows information to the given user

/bungeeperms user <username> addperm <permission> [server [world]] - Adds a permission to the given user

/bungeeperms user <username> removeperm <permission> [server [world]] - Remove a permission from the given user

/bungeeperms user <username> has <permission> [server [world]] - Checks if the given user has the given permission

/bungeeperms user <username> list - Lists the permissions of the given user

/bungeeperms user <username> addgroup <groupname> - Added the given group to the given user

/bungeeperms user <username> removegroup <groupname> - Removes the given group from the given user

/bungeeperms user <username> setgroup <groupname> - Sets the given group as the main group for the given user

/bungeeperms user <username> groups - Lists the groups the given user is in

/bungeeperms groups - Lists the groups

/bungeeperms group <groupname> info - Shows information about the given group

/bungeeperms group <groupname> users [-c] - Lists the users of the given group [or shows the amount of them]

/bungeeperms group <groupname> create - Create a group with the given name

/bungeeperms group <groupname> delete - Create the given group

/bungeeperms group <groupname> addinherit <group> - Adds a inheritance to the given group

/bungeeperms group <groupname> removeinherit <group> - Remove a inheritance from the given group

/bungeeperms group <groupname> rank <new rank> - Sets the rank for the given group

/bungeeperms group <groupname> weight <new weight> - Sets the weight for the given group

/bungeeperms group <groupname> ladder <new ladder> - Sets the ladder for the given group

/bungeeperms group <groupname> default <true|false> - Determines whether the given group is a default group or not

/bungeeperms group <groupname> display <displayname> [server [world]] - Sets the display name for the given group

/bungeeperms group <groupname> prefix <prefix> [server [world]] - Sets the prefix for the given group

/bungeeperms group <groupname> suffix <suffix> [server [world]] - Sets the suffix for the given group

/bungeeperms group <groupname> addperm <permission> [server [world]] - Adds a permission to the given group

/bungeeperms group <groupname> removeperm <permission> [server [world]] - Remove a permission from the given group

/bungeeperms group <groupname> has <permission> [server [world]] - Checks if the given group has the given 
permission

/bungeeperms group <groupname> list - Lists the permissions of the given group

/bungeeperms promote <username> [ladder] - Promotes the given user to the next rank

/bungeeperms demote <username> [ladder] - Demotes the given user to the previous rank

/bungeeperms format - Reformates the permission.yml or mysql table -  BE CAREFUL

/bungeeperms cleanup - Cleans up the permission.yml or mysql table -  !BE VERY CAREFUL! - removes a lot of players 
from the permissions.yml if configured

/bungeeperms backend [yaml|mysql|mysql2] - Shows the used permissions database (file or mysql table) [or migrates 
to the given database] -  !BE CAREFUL! (MAKE A BACKUP BEFORE EXECUTING)

/bungeeperms migrate <backend [yaml|mysql|mysql2]|useuuid [true|false]|uuidplayerdb [None,YAML|MySQL]> - Does 
migrations of different data (permissions, uuid) or shows status -  !BE CAREFUL! (MAKE A BACKUP BEFORE EXECUTING)

/bungeeperms uuid <player|uuid> [-rm] - Gets the UUID of a player from database (-r: reverse; -m: ask mojang)