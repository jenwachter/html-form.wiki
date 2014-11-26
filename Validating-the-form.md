In the logic of your page:

```php
// replace `submit` with the name of your submit button
if (isset($_POST["submit"])) {

    if ($valid = $form->isValid()) {
        // form passed validation; continue with form processing
        // unless you need to check the honeypot...

        if ($honeypot = $form->passedHoneypot()) {
            // form passes honeypot validation
        } else {
            // we have a bot!
        }
    }
}
```

If the form passed validation, `$valid` will evaluate to `true` and you can continue with your form processing (saving to a database, for example). If the form fails validation, an alert box will display with all errors found in the form. If your form is configured to repopulate the form (it is by default), then the user will not have to fill out everything all over again -- just the parts that failed.

If you have a honeypot, you'll need to check that as well before you continue with form processing. `$honeypot` will evaluate to `true` if it has been confirmed that the user submitting the form is **not** a bot. If `$honeypot` evaluates to false, you have a bot on your hands. You can either kill the form right then and there, or you can make the bot think it got its data through by continuing with the submission process, but just not submitting the data.