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

* `title` - _''_
* `description` - _''_
* `information` - _''_
* `type` - _'text'_
* `default` - _''_
* `style` - _''_
* `repeatable` - _false_
* `minimum` - _0_
* `maximum` - _0_
* `required` - _false_
* `column` - _false_

### Specifics
* `options` - _array()_
  * Select, Radio, Checkbox
  * Color
  * Date
  * Editor
  * File
  * Number, Range
  * Post, Page, User, Term
  * Textarea
* `multiple` - _false_
  * Select, Date, File, Post, Page, User, Term
* `none` - _false_
  * Select, Date, Post, Page, User, Term
