Bits of HTML can be added to `Form` and `Fieldset` elements. You may find this useful if you need to add extra information within a form.

```php
$form->addText($name, $html);
```

## Parameters
* **$name** (string) Required. Short name of the HTML bit.
* **$html** (string) Required. HTML to display within the form.