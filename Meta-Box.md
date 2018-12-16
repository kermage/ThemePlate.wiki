## Addition
accepts 1 parameter - the array of meta box configuration

```php
ThemePlate()->post_meta( $config );
ThemePlate()->term_meta( $config );
ThemePlate()->user_meta( $config );
ThemePlate()->settings( $config );
```

## Config
Each meta box is configured using these following keys:

### Required
* `id` 
* `title`
* `fields`

### Optional - _(defaults)_
* `description` - _''_
* `show_on` - _array()_
* `hide_on` - _array()_
* `style` - _''_
* `priority` - _'default'_

#### Specifics
##### Post
* `screen` - _array()_
* `context` - _'advanced'_

##### Term
* `taxonomy` - _array()_

##### Settings
* `page` - _'options'_
* `context` - _'normal'_

