```php
// Generic button
$form->addButton($name, $buttonText, $args);

// Submit button
$form->addSubmit($name, $buttonText, $args);
```

## Parameters
* **$name** (string) Required. Value of the "name" attribute of the text box. Not visible to the user.
* **$buttonText** (string) Required. Readable label of the button. Visible to the user.
* **$args** (array) Optional. Associative array of additional options to pass to the element. Options are:
    * **beforeElement** (string_ HTML to be displayed before this form element.
    * **afterElement** (string) HTML to be displayed before this form element.
    * **attr** (array) Associative array of additional attributes (array("attribute" => "value")) that will be included in this element's tag