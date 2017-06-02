### Get information about a tag object.
```php
$result = \Instagram::getTag($token, $tagName);
```

### Get a list of recently tagged media.
```php
$result = \Instagram::getTagMediaRecent($token, $tagName);
```

### Search for tags by name.
```php
$result = \Instagram::searchTag($token, $tagName);
```