A Test is used to check if a determinate server / service is working.
Tests configuration are stored into the config.json file. Example:

```json
{
  "defaults": {
    "Ping": {
      "ip": "192.168.1.88",
      "timeout": 10
    }
  },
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
        "port": 25,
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

| Entry     | Type    | Required                | Description                                              |
| --------- | ------- | ----------------------- | -------------------------------------------------------- |
| `ip`      | String  | Yes                     | The ip of the host                                       |
| `count`   | Integer | No, default 1           | How many packets to send                                 |
| `timeout` | Integer | No, default 5 (seconds) | How much time to wait before stop waiting for a response |

## HTTP
This test return Operational if a web page returns 200, Offline if it's not available, Error otherwise.

Data:

| Entry   | Type   | Required | Description                                   |
| ------- | ------ | -------- | --------------------------------------------- |
| `url`   | String | Yes      | The url of the web page                       |

## Port
This test return Operational if a port is opened, Offline otherwise.

Data:

| Entry      | Type    | Required                       | Description                                                                           |
| ---------- | ------- | ------------------------------ | ------------------------------------------------------------------------------------- |
| `ip`       | String  | Yes                            | The ip of the host                                                                    |
| `port`     | Integer | Yes                            | The port to check                                                                     |
| `type`     | String  | No, default TCP                | The port type, set `udp` if you're dealing with an UDP port. Set `tcp` for a TCP port |
| `timeout`  | Integer | No, default 100 (milliseconds) | How much time to wait before stop waiting for a response                              |

> **WARNING:**  The UDP port check is tricky and not always works. Before creating a new issue check if the tested server returns an ICMP Port unreachable when connecting to a closed port.

> **Note:** If using UDP, remember that if the service is running, the test will last at least the time specified in `timeout`

## Telnet
This test return Operational if a telnet server return a string equals to the expected entry, Offline if the server is unavailable, Error otherwise. This test is useful to check if a SMTP / IMAP server is working properly

Data:

| Entry      | Type    | Required                        | Description                                              |
| ---------- | ------- | ------------------------------- | -------------------------------------------------------- |
| `ip`       | String  | Yes                             | The ip of the host                                       |
| `port`     | Integer | Yes                             | The port of the service                                  |
| `expected` | String  | Yes                             | The expected response of the server                      |
| `timeout`  | Integer | No, default 1000 (milliseconds) | How much time to wait before stop waiting for a response |

## Certificate
This test return Operational if a SSL/TLS certificate is still valid, Offline otherwise.

Data:

| Entry               | Type    | Required               | Description                                                                                      |
| ------------------- | ------- | ---------------------- | ------------------------------------------------------------------------------------------------ |
| `host`              | String  | Yes                    | The address of the host                                                                          |
| `port`              | Integer | Yes                    | The port of the service                                                                          |
| `verify_peer`       | Boolean | No, default true       | Whether to check the certificate chain                                                           |
| `verify_peer_name`  | Boolean | No, default true       | Whether to check the hostname with the one specified in the certificate                          |
| `allow_self_signed` | Boolean | No, default false      | Whether to accept self-signed certificates                                                       |
| `timeout`           | Integer | No, default 1 (second) | How much time to wait before stop waiting for a response                                         |
| `days`              | Integer | No, default 0 (days)   | If the certificate validity is less than this variable, the certificate is considered expired |

> **Note:** To run this test, you also need the php-openssl extension. This module is precompiled into the PHP binary for most distro. If you encounter errors, try to search and install this module using your package manager

# Defaults
You can change the default settings for every test by adding this to your json:
```json
  "defaults": {
    "Telnet": {
      "ip": "192.168.1.88",
      "timeout": 5000
    },
    "Ping": {
      "ip": "192.168.1.88",
      "timeout": 10
    }
  },
```
Create an entry for each test you want to define custom default values. Then you can write your settings inside the curly brackets.