### Get the most recent media published by the owner of the access_token.
```php
$result = \Instagram::myRecentMedia($token);
```

### Get the list of recent media liked by the owner of the access_token.
```php
$result = \Instagram::myLikedMedia($token);
```

### Get information about a public user. 
```php
$result = \Instagram::getUserInformation($token, $userId);
```

### Get a list of users matching the query. 
```php
$result = \Instagram::userSearch($token, $param);
```
