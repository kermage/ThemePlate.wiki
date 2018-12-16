## Addition
accepts 1 parameter - the array of setting configuration

```php
ThemePlate()->settings( $config );
```

## Config
Each setting is configured using these following keys:

### Required
* `id` 
* `title`
* `fields`

### Optional - _(defaults)_
* `description` - _''_
* `style` - _''_
* `priority` - _'default'_
* `page` - _'options'_
* `context` - _'normal'_

