## Creation
accepts 1 parameter - the array of custom post type configuration

```php
ThemePlate()->post_type( $config );
ThemePlate()->taxonomy( $config );
```

## Config
Each custom post type is configured using these following keys:

### Required
* `name`
* `singular`
* `plural`

### Optional
* `args`
