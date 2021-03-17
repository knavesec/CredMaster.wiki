### Plugin Overview

The MSOL module is specific to managed Microsoft Online instances like Azure or a managed Office365 setup. This module can provide user enumeration and extra information about login attempts. If you want to spray Office365, you can use this module only if it is a Managed instance (not Federated).

This module was based off DaftHack's [MSOLSpray](https://github.com/dafthack/MSOLSpray) tool, specifically the Python implementation of it [here](https://github.com/MartinIngesen/MSOLSpray).

### Unique Command Line Options

This plugin does not require any additional arguments.

### Throttle Notes

TBD, more research required (feel free to PR with notes). Azure SmartLockout can apply to rate limit requests, however I've only dealt with that for tools that do not rotate IP addresses.

### Example Command

```
python3 credmaster.py --access_key <key> --secret_access_key <key> \
    --plugin msol \
    -u userfile.txt -p passfile.txt -a useragents.txt -o outputfile \
    -t 5 -j 20 -m 10 -d 360 --passwordsperdelay 3
```
