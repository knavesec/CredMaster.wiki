### Plugin Overview

The ADFS module is for brute-forcing on-prem ADFS instances using the "/adfs/ls/" URI method. 

Code and technique compliments of [@frycos](https://twitter.com/frycos)

### Unique Command Line Options

The OWA plugin adds one new required argument, `--url`.

### Throttle Notes

On prem ADFS can employ smart lockout for password spraying, this is difficult to detect. More information can be found here: [https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/operations/configure-ad-fs-extranet-smart-lockout-protection](https://docs.microsoft.com/en-us/windows-server/identity/ad-fs/operations/configure-ad-fs-extranet-smart-lockout-protection) (thanks [@sprocket_ed](https://twitter.com/sprocket_ed)) 

### Example Command

```
python3 credmaster.py --access_key <key> --secret_access_key <key> \
    --plugin adfs --url https://adfs.domain.com \
    -u userfile.txt -p passfile.txt -a useragents.txt -o outputfile \
    -t 5 -j 20 -m 10 -d 360 --passwordsperdelay 3
```
