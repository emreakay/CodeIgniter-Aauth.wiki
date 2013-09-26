With Aauth, users can send pms to each others.

### send_pm($sender_id, $receiver_id, $title, $message)
Simply sends pm.  
  
to send pm from user with id=2 to id=3 
```php
$this->aauth->send_pm(2, 3, 'Message subject', 'Msg body')
```

### list_pms($limit=5, $offset=0, $receiver_id = false, $sender_id=false)
Returns object which contains pms.
You can limit pms by giving limit and offset.  

if you want to list pms from specified sender or reciever, you have to give reciever_id or sender_id or both.
  
to list 50 pm  
```php
$this->aauth->list_pms(50)
```

to list just coming pms for speceified user (id=13)
```php
$this->aauth->list_pms(50,0,13)
```

to list just sent pms for speceified user (id=13)
```php
$this->aauth->list_pms(50,0,false,13);
```

to list pms from id=3 to id=5
```php
$this->aauth->list_pms(50,0,5,3)
```

