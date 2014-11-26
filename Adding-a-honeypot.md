[Honeypot](http://haacked.com/archive/2007/09/11/honeypot-captcha.aspx) is a technique to prevent spam bots from submitting data to your form. Basically, you add a field to the form that is hidden from the user using CSS. Since the user cannot see it, he/she will not fill it out. However, spam bots will see this form field and fill it out with something. Upon validation, if this form field is filled out, we know we have a bot. See section on validation for how to catch the bot.

```php
$form->addHoneypot($args);
```

## Parameters
* **$args** (array) Optional. Associative array of additional options to pass to the element. Options are:
    * **beforeElement** (string_ HTML to be displayed before this form element.
    * **afterElement** (string) HTML to be displayed before this form element.
    * **attr** (array) Associative array of additional attributes (array("attribute" => "value")) that will be included in this element's tag