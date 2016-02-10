# since v3.0

In BungeePerms 3.0 many things changed. BungeePerms has some common config and some platform specific options.  

## Common config options
`useUUIDs`  
Descripton: Whether or not players are identified by their UUID.  
Type: boolean  
Possible values: true, false  
Default value: false  

`useregexperms`  
Descripton: Whether or not permissions are used as regex to check permissions.  
Type: boolean  
Possible values: true, false  
Default value: false  
Note: Enabling can cause a higher load and check time.  

`grouppermission`  
Descripton: Whether or not the `group.<groupname>` is added to groups.  
Type: boolean  
Possible values: true, false  
Default value: true  

`backendtype`  
Descripton: The kind of database in which permissions are stored.  
Type: special  
Possible values: YAML, MySQL, MySQL2  
Default value: YAML  
Recommented: MySQL2 (better performance, less RAM usage, multi server compatible)  
Deprecated: MySQL (bad table layout, RAM usage)  

`uuidplayerdb`  
Descripton: The kind of database in which user names and their UUID are stored.  
Type: special  
Possible values: None, YAML, MySQL  
Default value: None  
Note: only used when `useUUIDs: true`  

`tablePrefix`  
Descripton: Wether or not the `group.<groupname>` is added to groups.  
Type: string  
Possible values: a string without spaces  
Default value: bungeeperms_  
Note: only used when `backendtype` or `uuidplayerdb` are some type of MySQL  

`uuidfetcher.cooldown`  
Descripton: The time in milliseconds the uuid fetcher waits between requests to Mojang during useuuid-migration to avoid a too-many-requests response (429).  
Type: integer  
Possible values: 0-2.147 billion (approx.)  
Default value: 3000  

`saveAllUsers`  
Descripton: Whether or not all users are saved in the permissions database even if they are in default groups only.  This includes user prefixes, suffixes, display names and user permissions.  
Type: boolean  
Possible values: true, false  
Default value: true  

`deleteUsersOnCleanup`  
Descripton: Whether or not users are deleted during the cleanup command. This option only allows deleting of trivial users (all groups are default, no user prefixes, suffixes and display names, no user permissions)  
Type: boolean  
Possible values: true, false  
Default value: false  

`notifyPromote`  
Descripton: Whether or not users recieve a promote message.  
Type: boolean  
Possible values: true, false  
Default value: false  

`notifyDemote`  
Descripton: Whether or not users recieve a demote message.  
Type: boolean  
Possible values: true, false  
Default value: false  

`tabComplete`  
Descripton: Whether or not BungeePerms should complete user names on tabbing.  
Type: boolean  
Possible values: true, false  
Default value: false  

`locale`  
Descripton: Which language BungeePerms should use.  
Type: locale  
Possible values: all valid locale descriptors  
Default value: en-GB  
Currently supported languages: en-GB  

`terminate.prefix.reset`  
Descripton: Whether or not the reset color code should be appended to a user's prefix.  
Type: boolean  
Possible values: true, false  
Default value: true  

`terminate.suffix.reset`  
Descripton: Whether or not the reset color code should be appended to a user's suffix.  
Type: boolean  
Possible values: true, false  
Default value: true  

`terminate.prefix.space`  
Descripton: Whether or not a space should be appended to a user's prefix.  
Type: boolean  
Possible values: true, false  
Default value: true  

`terminate.suffix.space`  
Descripton: Whether or not a space should be appended to a user's suffix.  
Type: boolean  
Possible values: true, false  
Default value: true  

`cleanup.interval`  
Descripton: The interval for user cache cleanups in seconds.  
Type: integer  
Possible values: 0-2.147 billion (approx.)  
Default value: 1800  

`cleanup.threshold`  
Descripton: The threshold how long a user object may remain in memory if the user is offline (in seconds). Useful if you develop a plugin (e.g. reset plugin an you need the user objects).  
Type: integer  
Possible values: 0-2.147 billion (approx.)  
Default value: 600  

`async-commands`  
Descripton: Whether or not command are run async to the server.  
Type: boolean  
Possible values: true, false  
Default value: true  

## BungeeCord only  

`networktype`  
Descripton: Determines the type of the BungeePerms network. `Global` assumes all servers registered in your BungeeCord config remain in your BungeePerms network. `ServerDependend` limits the BungeePerms network to the servers registered at `networkservers`. `ServerDependendBlacklist` work like the `ServerDependend` but excludes the servers in `networkservers`. `Standalone` limits the network to BungeeCord only.  
Type: special  
Possible values: Global, ServerDependend, ServerDependendBlacklist, Standalone  
Default value: Global  

`networkservers`  
Descripton: Defines which servers are included in/excluded from the BungeePerms network. This option is only recongnized if `networktype: ServerDependend` or `networktype: ServerDependendBlacklist`.  
Type: list or string  
Possible values: list of servers in your BungeeCord config  
Default value: [lobby]; depends


## Spigot only  
`servername`  
Descripton: Tells BungeePerms which server it's running on.  
Type: string  
Possible values: the name of the server (should match the server name in you BungeeCord config)  
Default value: servername  

`allowops`  
Descripton: Whether ops have op-default permissions or are ignored.  
Type: string  
Possible values: true, false  
Default value: true  

`superpermscompat`  
Descripton: Whether or not superperms compatibility is enabled.  
Type: boolean  
Possible values: true, false  
Default value: false  

`standalone`  
Descripton: Whether or not this server runs its own BungeePerms network  
Type: boolean  
Possible values: true, false  
Default value: false  


# until v2.6

## Bungee part:

```
saveAllUsers: true  
deleteUsersOnCleanup: true
debug:
    path: plugins/BungeePerms/debug.log
    showexceptions: true
    showlogs: false
backendtype: MySQL2
tablePrefix: bungeeperms_
bungeeperms:
    general:
        mysqlhost: localhost
        mysqlport: '3306'
        mysqldb: database
        mysqluser: mysqluser
        mysqlpw: password
useUUIDs: true
uuidplayerdb: MySQL
useregexperms: false
uuidfetcher:
    cooldown: 3000
tabcomplete: true
```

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

```
servername: main
debug:
    path: plugins/BungeePermsBukkit/debug.log
    showexceptions: true
    showlogs: false
backendtype: MySQL2
tablePrefix: bungeeperms_
bungeeperms:
    general:
        mysqlhost: localhost
        mysqlport: '3306'
        mysqldb: database
        mysqluser: mysqluser
        mysqlpw: password
allowops: true
useUUIDs: true
uuidplayerdb: MySQL
useregexperms: false
superpermscompat: true
```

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