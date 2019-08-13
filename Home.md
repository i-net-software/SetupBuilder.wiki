# Setup Builder

The Setup Builder Gradle Plugin allows to bundle Java (or other) software into platform specific installer formats. It supports Windows `.msi`, Debian/Ubuntu `.deb`, Suse/RedHat `.rpm` and macOS `.dmg` style installer.

The actual capacity of support and capabilites differs depending on the platform.

The DSL has the following default tasks:

  * `setupBuilder {}` [basic setup](dsl/dsl-setupBuilder)

  * `msi {}` and `msi32 {}` [Windows platform task](dsl/dsl-windows-builder)

  * `dmg {}` [macOS platform task](dsl/dsl-macos-builder)
    * `bundleApp {}` [macOS platform application builder task](dsl/dsl-appbundler-builder)

  * `deb {}` [Debian and Ubuntu platform task](dsl/dsl-debian-builder)

  * `rpm {}` [Suse and RedHat platform task](dsl/dsl-rpm-builder)

Please [have a look at the DSL](dsl/dsl-setupBuilder) the plugin provides for more information.
