```php
array(
    'fields' => array(
        'field_1_id' => array(
            'title' => 'Sample Field',
            'description' => 'Its description',
            'type' => 'text',
        ),
        'id_of_2' => array(
            'title' => 'Choose One',
            'type' => 'select',
            'options' => array( 'Candy', 'Chips', 'Chocolate' ),
        ),
        'sample' => array(
            'title' => 'Create a carousel',
            'description' => 'Using multiple images',
            'type' => 'file',
            'multiple' => true,
        ),
    ),
)
```

## Config
Each field is configured using these following keys:

> These are all optional but must have at least one key for the field to show

* `title`
* `description`
* `type`
* `default`
* `style`
* `repeatable`

### Specifics
* `options`
  * Select, Radio, Checkbox
  * Color
  * Number, Range
  * Post
  * Page
  * User
  * Term
* `multiple`
  * Select, File, Post, Page, User, Term
* `none`
  * Select, Post, Page, User, Term
