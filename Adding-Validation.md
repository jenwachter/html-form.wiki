## Datatype validation

Certain datatypes (number, range, email, url) are automatically validated. For example, using `addUrl()` to add a text box will automatically initiate datatype validation on that field. If input is found to not be a URL, an error will be thrown.


## Regular expression

If the datatype you need to validate is not included with this library, you can [submit an issue](https://github.com/jenwachter/html-form/issues/new) or create your own validation with a regular expression. Any field can be validated with a regexp by passing `"pattern" => "/YourRegexPattern/"` as an element in the $args array:

```php
$form->addTextbox("age", "Age", array(
    "pattern" => "\d{1,3}"
));
```


## Required fields

Any field can be required by passing `"required" => true` as an element in the $args array:

```php
$form->addTextbox("firstName", "First Name", array(
    "required" => true
));
```


## Honeypot

To catch a bot, make sure you have a honeypot within your form. Just like the other validation types, honeypots are validated automatically; however the honeypot error is kept in a separate location from the other form errors. If the overall form passed validation, but the honeypot fails, you can fool the bot into thinking it successfully submitted the form by proceeding with the form submission process, but not store any of the data.