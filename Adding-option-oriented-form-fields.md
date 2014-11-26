Option-oriented fields — select boxes, radio buttons, and checkboxes — can be added to `Form` and `Fieldset` elements.

```php
$form->addSelect($name, $label, $options, $args)
     ->addRadio($name, $label, $options, $args)
     ->addCheckbox($name, $label, $options, $args);
```

## Parameters
* **$name** (string) Required. Value of the "name" attribute of the form element. Not visible to the user.
* **$label** (string) Required. Readable label attached to the form element. Visible to the user.
* **$options** (array) Required. Numeric or associative array of options. If an associative array is given, the key is used as the option's "value" attribute and the value is used as the visible option to the user. If a numeric array is given, the value is used for both elements. To use the key values of a numeric array as the options' "value" attribute, set the useNumericValue argument to true (see below).
* **$args** (array) Optional. Associative array of additional options to pass to the element. Options are:
requiredSymbol (string) "Required" symbol for this element. Default: "*"
    * **beforeElement** (string_ HTML to be displayed before this form element.
    * **afterElement** (string) HTML to be displayed before this form element.
    * **attr** (array) Associative array of additional attributes (array("attribute" => "value")) that will be included in this element's tag
    * **required** (boolean) Is this form field required to be completed? Default: false
    * **useNumericValue** (boolean) Use the key values of a numeric array as the options' value attribute. `<option value="1">First Option</option>` instead of `<option value="First Option">First Option</option>` Default: false