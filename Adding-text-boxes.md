Textboxes can be added to `Form` and `Fieldset` elements.

```php
// Regular 'ol text box
$form->addTextbox($name, $label, $args);

// Data-specific text boxes (come with validation attached)
$fieldset->addEmail($name, $label, $args)
     ->addFile($name, $label, $args)
     ->addNumber($name, $label, $args)
     ->addRange($name, $label, $min, $max, $args)
     ->addUrl($name, $label, $args);

// Additional types
$form->addHidden($name, $label, $args)
     ->addPassword($name, $label, $args);
```

## Parameters
* **$name** (string) Required. Value of the "name" attribute of the form element. Not visible to the user.
* **$label** (string) Required. Readable label attached to the form element. Visible to the user.
* **$min** (string) Required for Range form element only. Minimum number the form element can accept.
* **$max** (string) Required for Range form element only. Maximum number the form element can accept.
* **$args** (array) Optional. Associative array of additional options to pass to the element. Options are:
    * **defaultValue** (string) Default value of the field.
    * **requiredSymbol** (string) "Required" symbol for this element. Default: "*"
    * **beforeElement** (string_ HTML to be displayed before this form element.
    * **afterElement** (string) HTML to be displayed before this form element.
    * **attr** (array) Associative array of additional attributes (array("attribute" => "value")) that will be included in this element's tag
    * **required** (boolean) Is this form field required to be completed? Default: false