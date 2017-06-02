### Get a list of recent comments on a media object.
```php
$result = \Instagram::getMediaComments($token, $mediaId);
```

### Create a comment on a media object with the following rules:
```php
$result = \Instagram::createMediaComment($token, $mediaId, $comment);
```

### Remove a comment either on the authenticated user's media object or authored by the authenticated user.
```php
deleteMediaComment($token, $mediaId, $commentId)
$result = \Instagram::
```