Registration Server URL
------------------------

***
![Warning](https://raw.github.com/yast/yast-theme/master/openSUSE/icons/32x32/apps/msg_warning.png)  **This is just a proposal, it has not been implemented yet!**
***

The registration module evaluates the registration server in the following order:

### Installation

- Boot option (use `reg_server=<URL>` for setting the server to use)
- AutoYast profile (obviously in AutoYast mode only)
- SLP discovery (if network configured, not in AutoYast mode - needs user interaction), see [FATE#316384](https://fate.suse.com/316384)
- ??? Product file ??? (see `product-url(register)` property in [SLES-12 product](https://build.suse.de/package/view_file/SUSE:SLE-12:GA/_product:SLES-release/SLES-release.spec?expand=1) - currently there is http://register.novell.com/ which is not relevant to product registration, it is needed at all??)
- Fallback to the default URL (`https://scc.suse.com/connect`)


### Installed system

- SLP discovery (if network configured and the system is not registered yet), see [FATE#316384](https://fate.suse.com/316384)
- From a configuration file (if installation used a specific server it should be used in running system later as well, it needs to be saved to a file for later use)
- ??? Product file ??? (see `product-url(register)` property in [SLES-12 product](https://build.suse.de/package/view_file/SUSE:SLE-12:GA/_product:SLES-release/SLES-release.spec?expand=1) - currently there is http://register.novell.com/ which is not relevant to product registration, it is needed at all??)
- Fallback to the default URL (`https://scc.suse.com/connect`)

*Question to the product file: How should we handle multiple products using a different registration server?*