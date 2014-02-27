### Registration Server URL

***
![Warning](https://raw.github.com/yast/yast-theme/master/openSUSE/icons/32x32/apps/msg_warning.png)  **This is just a proposal, it has not been implemented yet!**
***

The registration module evaluates the registration server in this order (the first found is used):

- Boot option (use `reg_server=<URL>` for setting the server to use)
- AutoYast profile (obviously in AutoYast mode only)
- SLP discovery (if network configured, not in AutoYast mode - needs user interaction)
- ??? Product file ??? (see `product-url(register)` property in [SLES-12 product](https://build.suse.de/package/view_file/SUSE:SLE-12:GA/_product:SLES-release/SLES-release.spec?expand=1) - currently there is http://register.novell.com/ which is not relevant to product registration at all, a bug??)
- From a configuration file (if installation used a specific server it should be used in running system later as well, it needs to be saved to a file for later use)
- Fallback to the default URL (`https://scc.suse.com/connect`)