# Setup Builder

The Setup Builder Gradle Plugin allows to bundle Java (or other) software into platform specific installer formats. It supports Windows `.msi`, Debian/Ubuntu `.deb`, Suse/RedHat `.rpm` and macOS `.dmg` style installer.

The actual capacity of support and capabilites differs depending on the platform.

The DSL has the following default tasks:

  * `setupBuilder {}` [basic setup](dsl-setupBuilder)

  * `msi {}` and `msi32 {}` [Windows platform task](dsl-windows-builder)

  * `dmg {}` [macOS platform task](dsl-macos-builder)
    * `bundleApp {}` [macOS platform application builder task](dsl-appbundler-builder)

  * `deb {}` [Debian and Ubuntu platform task](dsl-debian-builder)

  * `rpm {}` [Suse and RedHat platform task](dsl-rpm-builder)

Please [have a look at the DSL](dsl-setupBuilder) the plugin provides for more information.
