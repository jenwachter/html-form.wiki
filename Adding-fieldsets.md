To break up the form into sections, you may want to add fieldsets. Fieldsets can be added only to the `Form` object.

```php
$fieldset = $form->addFieldset($legend, $args);
```

## Parameters
* **$legend** (string) Required. Title of the fieldset.
* **$attr** (array) Optional. Associative array of additional attributes (array("attribute" => "value")) that will be included in this element's tag