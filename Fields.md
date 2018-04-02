```php
array(
    'fields' => array(
        'field_1_id' => array(
            'name' => 'Sample Field',
            'desc' => 'Its description',
            'type' => 'text',
        ),
        'id_of_2' => array(
            'name' => 'Choose One',
            'type' => 'select',
            'options' => array( 'Candy', 'Chips', 'Chocolate' ),
        ),
        'sample' => array(
            'name' => 'Create a carousel',
            'desc' => 'Using multiple images',
            'type' => 'file',
            'multiple' => true,
        ),
    ),
)
```

## Config
Each field is configured using these following keys:

* `name`
* `desc`
* `type`
* `std`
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
