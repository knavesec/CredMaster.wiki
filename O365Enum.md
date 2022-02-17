### Plugin Overview

The O365enum module is for users on Managed Office365 instances using the "login.microsoft.com" URL method. This only works for Managed environments, the script will warn if an unsupported domain is found in the users.

_This plugin does not make an authentication request, however it does require an input password file due to tool design constraints. Will be fixed in a future update_

This module was based off [Joe Helle's](https://twitter.com/joehelle) [Oh365UserFinder](https://github.com/dievus/Oh365UserFinder) tool and [Cameron Geehr's](https://twitter.com/BarrelTit0r) [o365enum](https://github.com/BarrelTit0r/o365enum) tool.

Plugin was compiled by [Max Gruenberg](https://twitter.com/Max_Gruenberg)

### Unique Command Line Options

This plugin does not require any additional arguments, however as of now there is a specific configuration requirement. The input passwords file can _only_ have one password within it. If any more passwords are within, it will re-run the enum with the same list multiple times. Working on a fix for this, but requires major code changes.

### Throttle Notes

In requests, the site will respond with a "ThrottleStatus" variable. The script will warn if the request is throttled. Future functionality (unimplemented currently) would requeue throttled users with a time delay, to let the throttle lapse and get full coverage.

This has been tested with 15 threads and the entirety of [statistically-likely-username's](https://github.com/insidetrust/statistically-likely-usernames) [jsmith.txt](https://github.com/insidetrust/statistically-likely-usernames/blob/master/jsmith.txt) userlist (~50k usernames). This resulted in zero throttling/rate-limiting from Microsoft. 

### Example Command

```
python3 credmaster.py --access_key <key> --secret_access_key <key> \
    --plugin o365enum \
    -u userfile.txt -p passfile.txt -a useragents.txt -o outputfile \
    -t 5 -j 20 -m 10 -d 360 --passwordsperdelay 3
```
