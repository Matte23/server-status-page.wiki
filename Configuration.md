The config.php file hold the configuration. Here is an example

```php
return [
    'server_name' => 'Server name',
    'config_file' => 'config.json',
    'update_method' => 'cron',
    'storage_type' => 'file',
    'file_name' => 'test_results'
];
```

## Configuration table
| Settings        | Values            | Description                                                               |
| --------------- |------------------ | ------------------------------------------------------------------------- |
| `server_name`   | string            | The service name, used in the page title                                  |
| `config_file`   | string            | The file containing the tests definitions                                 |
| `update_method` | `request`, `cron` | When run tests. Request: on every HTTP request. Cron: by calling cron.php |
| `storage_type`  | `file`            | If using cron. How save test results. Currently only file is available    |
| `file_name`     | string            | If using file. Where save test results                                    |

### Request vs Cron
`cron` is better than `request`, as it allows faster page retrieving.
However `request` is useful when you don't have write permissions.
If you want to use `cron` you have to set up an external system for calling cron.php periodically (like crontab)

## Tests
See [Tests page](https://github.com/Matte23/server-status-page/wiki/Tests) 