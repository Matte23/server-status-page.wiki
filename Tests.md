A Test is used to check if a determinate server / service is working.
Tests configuration are stored into the config.json file. Example:

```json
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

| Entry   | Description                                   |
| ------- | --------------------------------------------- |
| `name`  | The name of the service, used on the web page |
| `type`  | The Tester name                               |
| `data`  | The data object to pass to the Tester         |

# Testers
## Ping
This test return Operational if an host is online, false otherwise.

Data:

| Entry   | Description                                   |
| ------- | --------------------------------------------- |
| `ip`    | The ip of the host                            |

## HTTP
This test return Operational if a web page returns 200, Offline if it's not available, Error otherwise.

Data:

| Entry   | Description                                   |
| ------- | --------------------------------------------- |
| `url`   | The url of the web page                       |

## Port
This test return Operational if a port is opened, Offline otherwise.

Data:

| Entry      | Required                 | Description                                              |
| ---------- | ------------------------ | -------------------------------------------------------- |
| `ip`       | Yes                      | The ip of the host                                       |
| `port`     | Yes                      | The port to check                                        |
| `type`     | No, default TCP          | The port type, set `udp` if you're dealing with an UDP port. Set `tcp` for a TCP port |
| `timeout`  | No, default 10 (seconds) | How much time to wait before stop waiting for a response |

> **WARNING:**  The UDP port check is tricky and not always works. Before creating a new issue check if the tested server returns an ICMP Port unreachable when connecting to a closed port.

## Telnet
This test return Operational if a telnet server return a string equals to the expected entry, Offline if the server is unvailable, Error otherwise. This test is useful to check if a SMTP / IMAP server is working properly

Data:

| Entry      | Description                                   |
| ---------- | --------------------------------------------- |
| `ip`       | The ip of the host                            |
| `port`     | The port of the service                       |
| `expected` | The expected response of the server           |