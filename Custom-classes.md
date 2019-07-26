With custom classes, you can:
* Override a Test result
* Create custom cards

Create your custom classes in the `custom` folder

Here is an example:
```php
<?php

class CustomClassExample
{
    private $overrides = [];
    private $status;

    function execute() {
        $this->status = trim(file_get_contents('file.txt'));
    }

    function get_card() {
        if ($this->status !== '') {
            $color = Constants::COLOR_LIST[Constants::RETURN_INFO];

            include "templates/my_custom_card.php";
        }
    }

    function get_data() {
        return $this->status;
    }

    function set_data($data) {
        $this->status = $data;
    }

    function get_overrides() {
        if ($this->status !== '') {
          $this->overrides['Service name']['code'] = Constants::RETURN_INFO;
          $this->overrides['Service name']['string'] = 'backup';
        }
        return $this->overrides;
    }
}
```
## Functions to implement
### `execute()`
This function should get information from external data. It's called by cron or during a request. This is the only function allowed to run time-consuming operations.
### `get_data($data)`
This function is called to save informations obtained by `execute()` to storage.
### `set_data($data)`
This function is called when reading storage. The parameter `$data` contains the data loaded from the storage for this class.
### `get_card()`
This function is called to generate a custom card
### `get_overrides()`
This function should return an array of tests to override:
 ```php
overrides[<service name>]['code'] = Constants::RETURN_INFO; // This sets the return code (Used to set the color of the card)
 overrides[<service name>]['string'] = 'backup'; // This sets the string printed in the page
```