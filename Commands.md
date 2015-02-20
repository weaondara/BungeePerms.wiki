All BungeePerms commands begin with /bungeeperms. You can also use the /bp alias in place of /bungeeperms for convenience.

## General Commands

**Command:** `/bungeeperms help`  
**Permission:** bungeeperms.help  
**Description:** Shows help on BungeePerms commands.

**Command:** `/bungeeperms reload`  
**Permission:** bungeeperms.reload  
**Description:** Reloads the permissions from the database or YAML file.

**Command:** `/bungeeperms users [-c]`  
**Permission:** bungeeperms.users.list  
**Description:** Lists all users. Adding -c parameter counts the users instead.


## Managing Users
**Command:** `/bungeeperms user <username> info`  
**Permission:** bungeeperms.user.info  
**Description:** Shows information about the given username.  
**Example:**
```
bungeeperms user tuxillator info
[INFO] About tuxillator
[INFO] UUID: aa868438-e18e-4b14-b7a5-6490bc29273f
[INFO] Groups: mod (40)
[INFO] Effective permissions: 77
```

**Command:** `/bungeeperms user <username> addperm <permission> [server [world]]`  
**Permission:** bungeeperms.user.perms.add  
**Description:** Adds a permission to the given username. Server and world are optional; if included the permission is only provided for the given world/server.  
**Example:**  
To give `tuxillator` access to the BungeeCord `/server` command...
```
/bungeeperms user tuxillator addperm bungeecord.command.server
```

**Command:** `/bungeeperms user <username> removeperm <permission> [server [world]]`  
**Permission:** bungeeperms.user.perms.remove  
**Description:** Removes a permission from the given username. Server and world are optional; if included the permission is only removed for the given world/server.  
**Example:**  
To give remove access earlier given to the BungeeCord `/server` command...
```
/bungeeperms user tuxillator addperm bungeecord.command.server
```

**Command:** `/bungeeperms user <username> has <permission> [server [world]]`  
**Permission:** bungeeperms.user.perms.has  
**Description:** Checks if the given user has the given permission. Server and world are optional; if included the permission is only considered for the given world/server.

**Command:** `/bungeeperms user <username> list`  
**Permission:** bungeeperms.user.perms.list  
**Description:** Lists the permissions of the given username. Each permission will have a suffix in brackets identifying how the permissions resolver determined this entry, and for which servers/worlds if applicable.  
**Example:**
```
teleportsigns.use (visitor)
minecraft.command.gamemode (own | lobby)
```
These rules show the username in question has permission to use TeleportSigns via membership of the `visitor` group. He can also set the gamemode on the `lobby `server via the permission being applied directly to his username.

___
**Command:** `/bungeeperms user <username> addgroup <groupname>`  
**Permission:** bungeeperms.user.group.add  
**Description:** Adds the username to the given group. Note the user will automatically have implicit membership to all parent groups.
___
**Command:** `/bungeeperms user <username> removegroup <groupname>`  
**Permission:** bungeeperms.user.group.remove  
**Description:** Removes the username from the given group.
___
**Command:** `/bungeeperms user <username> setgroup <groupname>`  
**Permission:** bungeeperms.user.group.set  
**Description:** Sets the given group as the main group for the given user. **TODO** fill out what "main group" is along with use-case.
___
**Command:** `/bungeeperms`  
**Permission:** bungeeperms.  
**Description:** 
