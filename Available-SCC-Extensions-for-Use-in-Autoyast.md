# The Available Extensions fo AutoYaST

Here are listed the currently available extensions for SLES-12 which can be used in your Autoyast profile.

### Notes

- The list of the addons is product and architecture dependent, some extensions might not be available for all architectures.

- The list of addons may change in the time, for example some new addons might be added or some addons might be upgraded to a newer version.

- The list might not be complete, some specific subscriptions might have a different list of addons available.

### How to Get the Addons for Your System

You can use the `SUSEConnect --list-extensions` command to list all available extensions in a registered system. The result contains a text like `Install with: SUSEConnect -p sle-sdk/12.1/x86_64`, the `-p` argument are the name/version/arch values which can be used in the AutoYaST profile.

## SLES-12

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

## SLES-12-SP1

```xml
<addons config:type="list">
  <addon>
    <!-- SUSE Enterprise Storage -->
    <name>ses</name>
    <version>2.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Enterprise Storage -->
    <name>ses</name>
    <version>3</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Linux Enterprise High Availability Extension -->
    <name>sle-ha</name>
    <version>12.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Linux Enterprise High Availability GEO Extension -->
    <name>sle-ha-geo</name>
    <version>12.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Linux Enterprise Live Patching -->
    <name>sle-live-patching</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Linux Enterprise Real Time Extension -->
    <name>SUSE-Linux-Enterprise-RT</name>
    <version>12.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Linux Enterprise Workstation Extension -->
    <name>sle-we</name>
    <version>12.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Manager Proxy -->
    <name>SUSE-Manager-Proxy</name>
    <version>3.0</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Manager Server -->
    <name>SUSE-Manager-Server</name>
    <version>3.0</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE OpenStack Cloud -->
    <name>suse-openstack-cloud</name>
    <version>6</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Package Hub -->
    <name>PackageHub</name>
    <version>12.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- SUSE Linux Enterprise Software Development Kit -->
    <name>sle-sdk</name>
    <version>12.1</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- Advanced Systems Management Module -->
    <name>sle-module-adv-systems-management</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- Certifications Module -->
    <name>sle-module-certifications</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- Containers Module -->
    <name>sle-module-containers</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- Legacy Module -->
    <name>sle-module-legacy</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- Public Cloud Module -->
    <name>sle-module-public-cloud</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>

  <addon>
    <!-- Toolchain Module -->
    <name>sle-module-toolchain</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>
 
  <addon>
    <!-- Web and Scripting Module -->
    <name>sle-module-web-scripting</name>
    <version>12</version>
    <arch>x86_64</arch>
  </addon>
</addons>

```