### Get a list of users who have liked this media.
```php
$result = \Instagram::mediaLikes($token, $mediaId);
```

### Like this media by the currently authenticated user.
```php
$result = \Instagram::likeThisMedia($token, $mediaId);
```

### Unlike this media by the currently authenticated user.
```php
$result = \Instagram::unlikeThisMedia($token, $mediaId);
```
