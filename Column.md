## Addition
accepts 1 parameter - the array of column configuration

```php
ThemePlate()->column( $config );
```

## Config
Each column is configured using these following keys:

### Required
* `id`
* `title`
* `callback`
* `post_type`, `taxonomy`, `users`

### Optional - _(defaults)_
* `position` - _0_
* `callback_args` - _array()_