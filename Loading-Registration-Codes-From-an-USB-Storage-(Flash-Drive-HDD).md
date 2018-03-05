# Registration Codes

To make the registration easier you can store your registration codes on an USB storage like a flash drive. YaST will automatically pre-fill the corresponding input fields. This makes the registration more convenient esp. if you need to register many systems or when testing the installation.

## Limitations

Currently the USB drives are scanned only during installation or upgrade. At installed system the scanning is skipped to not interfere with the running system. 

## File Format
Use either `/regcodes.txt` or `/regcodes.xml` on a USB disk. In the file identify the product with  the name quoted by `zypper search --type product` or `SUSEConnect --list-extensions` (without the /version/architecture part).

regcodes.txt:

```
SLES    cc36aae1
SLED    309105d4

sle-we  5eedd26a
sle-live-patching 8c541494
```

regcodes.xml: (xml wins if both xml and txt are present)

```xml
<?xml version="1.0"?>
<profile
 xmlns="http://www.suse.com/1.0/yast2ns"
 xmlns:config="http://www.suse.com/1.0/configns">
  <suse_register>
    <!-- See https://www.suse.com/documentation/sles-12/singlehtml/book_autoyast/book_autoyast.html#CreateProfile.Register.Extension -->
    <addons config:type="list">
      <addon>
        <!-- Name of add-on as listed by "zypper search --type product" -->
        <name>sle-we</name>
        <reg_code>5eedd26a</reg_code>
      </addon>
      <addon>
        <name>sle-live-patching</name>
        <reg_code>8c541494</reg_code>
      </addon>
      <addon>
        <!-- SLES is not an add-on but listing it here allows for combining
             several base product registration codes in a single file -->
        <name>SLES</name>
        <reg_code>cc36aae1</reg_code>
      </addon>
      <addon>
        <name>SLED</name>
        <reg_code>309105d4</reg_code>
      </addon>
    </addons>
  </suse_register>
</profile>
```

## Screenshots


![regcode-from-usb](https://cloud.githubusercontent.com/assets/102056/13245125/4e0bf5de-da0b-11e5-839a-9d8d70052149.png)
![regcode-from-usb-extensions](https://cloud.githubusercontent.com/assets/102056/13255345/127cc83c-da46-11e5-97b5-bc6365361cfd.png)

## References

* FATE: https://fate.suse.com/316796
* RPM: yast2-registration-3.1.169
* PR: https://github.com/yast/yast-registration/pull/241