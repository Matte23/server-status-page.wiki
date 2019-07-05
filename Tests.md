A Test is used to check if a determinate server / service is working.
Tests configuration are stored into the config.json file. Example:

```
{
  "tests": [
    {
      "name": "MyWebServer",
      "type": "HTTP",
      "data": {
        "url": "https://example.com/"
      }
    },
    {
      "name": "MySMTPServer",
      "type": "Telnet",
      "data": {
        "ip": "192.168.1.50",
        "port": "25",
        "expected": "220 example.com ESMTP\r\n"
      }
    }
  ]
}
```
Every test should have those entries:
| Entry | Description                                   |
| ----- | ----------------------------------------------|
| name  | The name of the service, used on the web page |
| type  | The Tester name                               |
| data  | The data object to pass to the Tester         |
