### Get information about a location.
```php
$result = \Instagram::getLocation($token, $locationId);
```

### Get a list of recent media objects from a given location.
```php
$result = \Instagram::getLocationMediaRecent($token, $locationId, $params = []);
```

### Search for a location by geographic coordinate.
```php
$result = \Instagram::searchLocation($token, $params = []);
```