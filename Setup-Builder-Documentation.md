# Setup Builder

The Setup Builder Gradle Plugin allows to bundle Java (or other) software into platform specific installer formats. It supports Windows `.msi`, Debian/Ubuntu `.deb`, Suse/RedHat `.rpm` and macOS `.dmg` style installer.

The actual capacity of support and capabilites differs depending on the platform.

The DSL has the following default tasks:

  * `setupBuilder {}` [basic setup](Setup-Builder-DSL)

  * `msi {}` and `msi32 {}` [Windows platform task](Windows-Builder-DSL)

  * `dmg {}` [macOS platform task](macOS-Builder-DSL)
    * `bundleApp {}` [macOS platform application builder task](Application-Bunlder-DSL)

  * `deb {}` [Debian and Ubuntu platform task](Debian-Builder-DSL)

  * `rpm {}` [Suse and RedHat platform task](RPM-Builder-DSL)

Please [have a look at the DSL](Setup-Builder-DSL) the plugin provides for more information.
