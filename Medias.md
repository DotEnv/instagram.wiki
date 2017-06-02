### Get information about a media object
```php
$result = \Instagram::getMediaById($token, $mediaId);
```

### This endpoint returns the same response as GET /media/media-id.
```php
$result = \Instagram::getMediaByShortcode($token, $shortcode);
```

### Search for recent media in a given area.
```php
$result = \Instagram::mediaSearch($token, $params = []);
```