# MacOS-only Bug
### Test #6 - bug 1
In enterprise mode and using `AP_LIST` - for SSIDs with spaces, grep is broken.

Example:
```bash
--------
usage: grep [-abcDEFGHhIiJLlmnOoqRSsUVvwxZ] [-A num] [-B num] [-C[num]]
	[-e pattern] [-f file] [--binary-files=value] [--color=when]
	[--context[=num]] [--directories=action] [--label] [--line-buffered]
	[--null] [pattern] [file ...]
 Connected to:        (External)     
 SSID: ssid with spaces
 RSSID: 1
 (closest / loudest signal)
 Channel: Y
 BSSID: -79
--------
```
*This bug is only triggered on the single SSID; the overall list returned is unaffected.*



# Global Bug
Codebase needs linting; some shellcheck specifications broke things on Mac, so additional testing is necessary when cleaning.

***
***
Find other bugs or need help? [Post an issue](https://github.com/angela-d/wifi-network-testing/issues)
