# Setup Builder

The Setup Builder Gradle Plugin allows to bundle Java (or other) software into platform specific installer formats. It supports Windows `.msi`, Debian/Ubuntu `.deb`, Suse/RedHat `.rpm` and macOS `.dmg` style installer.

The actual capacity of support and capabilites differs depending on the platform.

The DSL has the following default tasks:

  * `setupBuilder {}` [basic setup](dsl/dsl-setupBuilder.md)

  * `msi {}` and `msi32 {}` [Windows platform task](dsl/dsl-windows-builder.md)

  * `dmg {}` [macOS platform task](dsl/dsl-macos-builder.md)
    * `bundleApp {}` [macOS platform application builder task](dsl/dsl-appbundler-builder.md)

  * `deb {}` [Debian and Ubuntu platform task](dsl/dsl-debian-builder.md)

  * `rpm {}` [Suse and RedHat platform task](dsl/dsl-rpm-builder.md)

Please [have a look at the DSL](dsl/dsl-setupBuilder.md) the plugin provides for more information.
