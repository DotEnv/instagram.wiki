### Get the list of users this user follows.
```php
$result = \Instagram::whoIFollow($token);
```

### Get the list of users this user is followed by.
```php
$result = \Instagram::followedByMe($token);
```

### List the users who have requested this user's permission to follow.
```php
$result = \Instagram::whoIRequestedBy($token);
```

### Get information about a relationship to another user.
```php
$result = \Instagram::userRelationship($token, $userId);
```

### Modify the relationship between the current user and the target user.
```php
$result = \Instagram::modifyUserRelationship($token, $userId, $action);
```