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

### Optional
* `description`
* `show_on`
* `hide_on`
* `style`
* `priority`

#### Specifics
##### Post
* `screen`
* `context`

##### Term
* `taxonomy`

##### Settings
* `page`
* `context`

