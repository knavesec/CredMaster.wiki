### Plugin Overview

This module allows for authentication to the Ping Federated IDP solution. This module has not been tested to the fullest, if there are bugs please submit an issue/PR.

### Unique Command-Line Options

This has one required command line arg, `--url` to identify the desired PingFed endpoint as `https://ping.domain.com`

### Throttle Notes

Throttle settings may depend on a per-application basis. Use your own discretion.

### Example Command

```
credmaster.py <usual arguments> --plugin pingfed --url https://ping.example.com
```
