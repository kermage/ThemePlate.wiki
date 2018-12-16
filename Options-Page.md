## Creation
accepts 1 parameter - the array of options page configuration

```php
ThemePlate()->page( $config );
```

## Config
Each options page is configured using these following keys:

### Required
* `id`
* `title`

### Optional - _(defaults)_
* `parent` - _''_
* `menu` - _`title`_
* `icon` - _''_
* `position` - _null_
* `capability` - _'manage_options'_