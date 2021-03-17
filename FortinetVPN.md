### Plugin Overview

This module allows for authentication to the Fortinet VPN solution. 

### Unique Command-Line Options

It adds two new plugins args: `--url` and `--domain`. The domain flag is optional, to specify a realm to log in with.

### Usage Notes

TBD, more research required (feel free to PR with notes). This module has not been tested to the fullest yet. Throttle settings depend on a per-application basis. Use your own discretion.

### Example Command

```
credmaster.py <usual arguments> -m fortinetvpn --url https://example.com {--domain super_sweet_domain}
```