## Registration
accepts 1 parameter - the array of custom taxonomy configuration

```php
ThemePlate()->taxonomy( $config );
```

## Config
Each custom taxonomy is configured using these following keys:

### Required
* `name`
* `singular`
* `plural`
* `type`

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