To start creating an html form, you must first create an instance of the `Form` object. This object can be instantiated with a variety of different configuration options.
```php
$config = array(
    "method" => "post",
    "action" => "http://www.example.com",
    "id" => "hfc",
    "repopulate" => true,
    "attr" => array(),
    "beforeElement" => "",
    "afterElement" => ""
);

$form = new \HtmlForm\Form($config);
```
## Configuration options
* **method** (string) Optional. "get" or "post". Default: "post"
* **action** (string) Optional. Value of HTML form "action" attribute. Default: URL of current page plus any existing query string.
* **id** (string) Optional. Value of "id" attribute assigned to the form and used to store post values in a user session. Default: "hfc"
* **repopulate** (bool) Optional. Whether the form will repopulate values upon failed submission or page reload. Sessions are required to be enabled. Default: true
* **attr** (array) Optional. Associative array of additional attributes (array("attribute" => "value")) that will be included in the <form> tag. Default: array()
* **beforeElement** (string) Optional. HTML to be displayed before each form element. Default: ""
* **afterElement** (string) Optional. HTML to be displayed after each form element. Default: ""