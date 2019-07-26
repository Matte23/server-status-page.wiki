Writing a new test is an easy task.
First create a new php file into the `tests` folder.

Example:
```php
<?php

class MyTest
{
    static function run($data)
    {
        return Constants::RETURN_OK;
    }
}
```

Then write your test into the run function. The `$data` parameter is an array which contains the test configuration obtained from the .json configuration file. This method should return:
* `Constants::RETURN_OK` if the tests was successful
* `Constants::RETURN_WARNING` if there were some errors
* `Constants::RETURN_ERROR` if the test failed
* `Constants::RETURN_INFO` if you want to notify something