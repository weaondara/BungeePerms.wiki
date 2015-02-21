# Permission resolving

When a user is checked for a permission the following steps are performed:
* Bukkit: if allowops is set to true and the player is op all permissions are granted
* for all groups the player is in (the order of group depends on the rank of the group; weight is ignored)
   * get the group's global permissions
   * get the group's server permissions
   * get the group's world permissions
* get the user's global permissions
* get the user's server permissions
* get the user's world permissions
* the go through the collected permissions list from top to down and check for the permission
* is the wasn't any rule for this permission (permission neither set nor revoked) superperms will be consulted

