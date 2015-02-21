## Bungee part:

`saveAllUsers: true    
deleteUsersOnCleanup: true`  
`debug:`  
    `path: plugins/BungeePerms/debug.log`  
    `showexceptions: true`  
    `showlogs: false`  
`backendtype: MySQL2`  
`tablePrefix: bungeeperms_`  
`bungeeperms:`  
    `general:`  
        `mysqlhost: localhost`  
        `mysqlport: '3306'`  
        `mysqldb: database`  
        `mysqluser: mysqluser`  
        `mysqlpw: password`  
`useUUIDs: true`  
`uuidplayerdb: MySQL`  
`useregexperms: false`  
`uuidfetcher:`  
    `cooldown: 3000`  
`tabcomplete: true`  

**saveAllUsers:** Whether all users should be saved or users with non-default groups or extra permissions. (possible values: true, false)  
**deleteUsersOnCleanup:** Whether users should be deleted during a cleanup. (possible values: true, false)  
**debug.path:** the file where exceptions and debug infos are logged  
**debug.showexceptions:** whether or not exceptions should be shown (possible values: true, false)  
**debug.showlogs:** whether or not debug infos should be shown (possible values: true, false)  
**backendtype:** the type or your permissions backend (possible values: YAML, MySQL, MySQL2 (recommented))  
**tablePrefix:** the prefix for tablenames when using mysql backends  
**bungeeperms.general.mysqlhost:** the hostname or ip of the host the mysql server is running on  
**bungeeperms.general.mysqlport:** the port of the host the mysql server is running on  
**bungeeperms.general.mysqldb:** the database where BungeePerms should save it data  
**bungeeperms.general.mysqluser:** the user to login at your mysql server  
**bungeeperms.general.mysqlpw:** the password to login at your mysql server  
**allowops:** whether or not OPs are granted all permissions by BungeePerms (possible values: true, false)  
**useUUIDs:** whether UUIDs should be used to identify players (possible values: true, false)  
**uuidplayerdb:** where UUIDs and players are saved for offline player identification (possible values: None, YAML, MySQL)  
**useregexperms:** whether permissions should be resolved using regexes (can be laggy as regexes are laggy) (possible values: true, false)  
**uuidfetcher.cooldown:** delay in milliseconds between UUID resolve requests at Mojang during a UUID backed conversion  
**tabcomplete:** whether user's names should be tabcompleted if they are online  


## Bukkit part:

`servername: main`
`debug:`
  `path: plugins/BungeePermsBukkit/debug.log`
  `showexceptions: true`
  `showlogs: false`
`backendtype: MySQL2`
`tablePrefix: bungeeperms_`
`bungeeperms:`
  `general:`
    `mysqlhost: localhost`
    `mysqlport: '3306'`
    `mysqldb: database`
    `mysqluser: mysqluser`
    `mysqlpw: password`
`allowops: true`
`useUUIDs: true`
`uuidplayerdb: MySQL`
`useregexperms: false`
`superpermscompat: true`

**servername:** The name of the server. This should match the name you set in your BungeeCord config.
**debug.path:** the file where exceptions and debug infos are logged
**debug.showexceptions:** whether or not exceptions should be shown (possible values: true, false)
**debug.showlogs:** whether or not debug infos should be shown (possible values: true, false)
**backendtype:** the type or your permissions backend (possible values: YAML, MySQL, MySQL2 (recommented))
**tablePrefix:** the prefix for tablenames when using mysql backends
**bungeeperms.general.mysqlhost:** the hostname or ip of the host the mysql server is running on
**bungeeperms.general.mysqlport:** the port of the host the mysql server is running on
**bungeeperms.general.mysqldb:** the database where BungeePerms should save it data
**bungeeperms.general.mysqluser:** the user to login at your mysql server
**bungeeperms.general.mysqlpw:** the password to login at your mysql server
**allowops:** whether or not OPs are granted all permissions by BungeePerms (possible values: true, false)
**useUUIDs:** whether UUIDs should be used to identify players (possible values: true, false)
**uuidplayerdb:** where UUIDs and players are saved for offline player identification (possible values: None, YAML, MySQL)
**useregexperms:** whether permissions should be resolved using regexes (can be laggy as regexes are laggy) (possible values: true, false)
**superpermscompat:** if superperms should be consulted if there wasn't a rule to check is a user has a certain permission