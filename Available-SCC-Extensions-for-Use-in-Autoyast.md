Here are listed currently available extensions for SLES-12-x86_64 which can be used in Autoyast profile.

<i>Note: The list is product and architecture dependent, e.g. only the **sle-sdk** extension is available for SLED and some SLES extensions are not available for all architectures.</i>

Extensions **sle-we**, **sle-ha** and **sle-ha-geo** require a registration code.

```xml
<addons config:type="list">
  <addon>
    <arch>x86_64</arch>
    <name>sle-ha</name>
    <reg_code>YOUR_REG_CODE_HERE</reg_code>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-ha-geo</name>
    <reg_code>YOUR_REG_CODE_HERE</reg_code>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-module-web-scripting</name>
    <reg_code/>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-module-adv-systems-management</name>
    <reg_code/>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-module-legacy</name>
    <reg_code/>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-we</name>
    <reg_code>YOUR_REG_CODE_HERE</reg_code>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-sdk</name>
    <reg_code/>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
  <addon>
    <arch>x86_64</arch>
    <name>sle-module-public-cloud</name>
    <reg_code/>
    <release_type>nil</release_type>
    <version>12</version>
  </addon>
</addons>
```