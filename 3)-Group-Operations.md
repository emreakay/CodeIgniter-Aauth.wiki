Groups are most important part of Aauth  
First you must know groups settings can be changed from Aauth config file  
``'admin_group' => 'admin'`` is group name of admin  
``'default_group' => 'default'`` is for new users  
``'public_group' => 'public'`` for whom not logged in  
  
In Aauth, Users can have more than one group.  
Admin has all rights

lets look at functions  

### create_group($group_name)  
creates a group and returns new group id.

### update_group($group_id, $group_name)
updates group using group_id

### delete_group($group_id)
deletes group

### add_member($user_id, $group_par)
adds member to a group. group_par can be group id or group name

### fire_member($user_id, $group_par)
get given user out of given group.

