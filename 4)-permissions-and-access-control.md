

### control($perm_par = false)
It is a special function which control if a current user has permission (described below) for given permisiion rule to see page.
$perm_parm can be id or name of rule.
If user doesn't have permission, it stops the execution and shows a message (can be changed from config file)
If user has permission, it updates user's last activity date-time
if perm_par is not given just control user logged in or not

i recommend you to use this function inside every conrtollers' constructer.

to control access of a user for permission rule with id 5
```php
$this->aauth->control(5)
```

to control 'bla' permission
```php
$this->aauth->control('bla')
```

