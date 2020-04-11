## Registration
accepts 1 parameter - the array of custom post type configuration

```php
ThemePlate()->post_type( $config );
```

## Config
Each custom post type is configured using these following keys:

### Required
* `name`
* `singular`
* `plural`

### Optional - _(defaults)_
* `args`

```php
array(
    'labels' => array() // with `singular` and `plural`
    'public' => true,
    'show_in_rest' => true,
    'rewrite' => array(
        'with_front' => false,
    ),
)
```