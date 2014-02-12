Sometimes you need to update Yast code in installation (for debugging, testing a new patch,...).

This documentation describes how to run the latest code from Git in the Yast installer.

Start Installation
------------------

The first step is to start the installation with `startshell=1` boot option. This will open a shell session before starting the Yast installer.

Also add `netsetup=dhcp` to automatically configure the network via DHCP (if you need static IP, or if you omit the option you can configure manually).

(Do not forget to add `insecure=1` if you use a non-official SUSE installation image, like from [Devel:YaST:Head](http://download.suse.de/ibs/Devel:/YaST:/Head/images/iso/)).


Get the Latest Files from Git
-----------------------------

Now you need to copy the latest file from Git to the installation system.



