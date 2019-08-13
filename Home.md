The Setup Builder Gradle Plugin allows to bundle Java (or other) software into platform specific installer formats. It supports Windows `.msi`, Debian/Ubuntu `.deb`, Suse/RedHat `.rpm` and macOS `.dmg` style installer.

The actual capacity of support and capabilites differs depending on the platform.

The DSL has the following default tasks:

  * `setupBuilder {}` [basic setup](DSL-of-setupBuilder)

  * `msi {}` and `msi32 {}` [Windows platform task](DSL-of-Windows-Builder)

  * `dmg {}` [macOS platform task](DSL-of-macOS-Builder)
    * `bundleApp {}` [macOS platform application builder task](DSL-of-Application-Bundler)

  * `deb {}` [Debian and Ubuntu platform task](DSL-of-Debian-Builder)

  * `rpm {}` [Suse and RedHat platform task](DSL-of-RPM-Builder)

Please [have a look at the DSL](DSL-of-setupBuilder) the plugin provides for more information.
