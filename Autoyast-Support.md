## Creating Autoyast configuration

#### Using Autoyast UI

- Start AutoYast module (Yast -> Miscellaneous -> Autoinstallation or `yast2 autoyast` from console)
- Start the registration module (Support -> SUSE Customer Center Configuration)
- Enter email address, registration code, select extensions,...
- The available extensions can be downloaded (if the machine running Autoyast is registered). Or you can manually add the extension identifiers, see [the available extensions document](Available-SCC-Extensions-for-Use-in-Autoyast). 
- Finish the module
- Save the created configuration to an XML file

#### Manually Editing an Autoyast Profile

- Add the registration section to the XML file, example:

```xml
  <suse_register>
      <do_registration config:type="boolean">true</do_registration>
      <!-- if you use SMT specify the server URL here -->
      <reg_server>https://smt.example.com</reg_server>
      <!-- optionally download the SMT SSL certificate (not recommended, see below) -->
      <reg_server_cert>http://smt.example.com/smt.crt</reg_server_cert>
      <!-- optional server certificate fingerprint - the matching certificate
           will be automatically imported (more secure than "reg_server_cert") -->
      <reg_server_cert_fingerprint_type>SHA1</reg_server_cert_fingerprint_type>
      <reg_server_cert_fingerprint>01:23:...:CD:EF</reg_server_cert_fingerprint>

      <email>user@example.com</email>
      <reg_code>my_secret_SLES_regcode</reg_code>
      <install_updates config:type="boolean">true</install_updates>
      <slp_discovery config:type="boolean">false</slp_discovery>

      <--! optionally register an extension or module -->
      <addons config:type="list">
        <addon>
          <name>sle-sdk</name>
          <version>12</version>
          <arch>x86_64</arch>
          <release_type>nil</release_type>
          <--! a reg code is not needed for SDK -->
          <reg_code/>
        </addon>
      </addons>
  </suse_register>
```
#### Semi Automatic Workflow
While Autoyast installation it is possible to start the registration UI. So the admin has the possibility to edit the registration key manually. For that case following entry (instead of <suse_register> entry) has to be added to autoinst.xml:

```xml
  <general>
...
..
.
   <semi-automatic config:type="list">
      <semi-automatic_entry>scc</semi-automatic_entry>
    </semi-automatic>
.
..
...
  </general>
```

#### Using Installed Network Environment
In some cases it is important to use the network environment which is defined in autoinst.xml and which will be installed on the target system.

You can run the `<networking>` configuration in Autoyast installation stage1, just before registration. You need to set the boolean `<networking>` `<setup_before_proposal config:type="boolean">true</setup_before_proposal>` to activate stage1 network configuration.