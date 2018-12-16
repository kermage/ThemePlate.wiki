## Creation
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

### Optional
* `position`
* `callback_args`