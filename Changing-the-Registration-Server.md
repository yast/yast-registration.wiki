Registration Server URL
------------------------

***
![Warning](https://raw.github.com/yast/yast-theme/master/openSUSE/icons/32x32/apps/msg_warning.png)  **This is just a proposal, it has not been implemented yet!**
***

The registration module evaluates the registration server in the following order (the first found will be used):

### Installation

- Boot option (use `reg_url=<URL>` to configure the registration URL)
- AutoYast profile (obviously in AutoYast mode only)
- old configuration ( only in upgrade mode )
- SLP discovery (if network configured, not in AutoYast mode - needs user interaction), see [FATE#316384](https://fate.suse.com/316384)
- Fallback to the default URL (`https://scc.suse.com/connect`)


### Installed system

- SLP discovery if the system is not registered yet, see [FATE#316384](https://fate.suse.com/316384)
- Read URL from a configuration file (running system should use the same server which was used during installation, the URL needs to be saved to a file for later use)
- The configuration file may contain a flag indicating using a SLP discovery again to allow using a different server in re-registration (default off)
- Fallback to the default URL (`https://scc.suse.com/connect`)


*Note: only <b>one</b> registration server is supported, it is not possible to register different products (add-ons) to different registration servers!*