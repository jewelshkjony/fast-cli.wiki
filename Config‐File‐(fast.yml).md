The config file, `fast.yml`, replaces MIT App Inventor 2 annotations such as `UsesLibraries` and `UsesAssets`. Written in YAML format, it defines your extension's configuration, including its dependencies, and required assets with additional build configuration.

## Supported Fields

Field Name | Required? | Type | Default | Description
-|-|-|-|-
author | ✅ | text | FAST | The **name** of the extension developer
min_sdk | ✅ | number | 7 | Define the **minimum** Android SDK level your extension supports.
proguard | ❌ | boolean | false | If enabled, extension will be optimized using **ProGuard**.
R8 | ❌ | boolean | false | If enabled, extension will be optimized using **R8**.
collect_rules | ❌️ | boolean | false | Enable to collect ProGuard/R8 rules from runtime AARs.
kotlin | ❌ | boolean | false | If enabled, **Kotlin Standard** Libraries will be **included** with the extension.
kotlin_version | ❎ | number | 1.9.24 | Kotlin **Compiler version** (Required when `kotlin` is enabled)
desugar_sources | ❌ | boolean | false | Enable to desugar extension's source code.
desugar_deps | ❌ | boolean | false | Enable to desugar runtime dependencies.
desugar_dex | ❌ | boolean | false | If enabled, the **D8** tool will generate **desugared** jar (`classes.dex`)
resolver | ❌️ | text | gradle | Select resolver tool between `gradle/maven` to fetch transitive dependencies.
repositories | ❌ | array | empty | Default repositories are Maven Central, Google Maven & Maven Local. If the library you want to use is not available in these repositories, add here by specifying their URLs.
dependencies | ❌ | array | empty | Runtime dependencies [Remote and Local]. NOTE: Run `fast sync` command before building the extension when you're using local .aar or any remote dependencies.
compile_time | ❌ | array | empty | Compile-time dependencies [Remote and Local]. NOTE: Run `fast sync` command before building the extension when you're using local .aar or any remote dependencies.
excludes | ❌ | array | empty | Define dependencies to skip during resolve. [Remote only]. NOTE: Run `fast sync` command before building the extension.
assets | ❌ | array | empty | Extension assets. [Should be present into `assets` directory]
xmls | ❌ | array | empty | Attach custom [XML](https://github.com/mit-cml/appinventor-sources/pull/3292) to bundle it with **APK**. [Should be present into `assets` directory within relative child directory]
aars | ❌️ | array | empty | Define AAR libraries to attach with extension. [Remote and Local]. NOTE: Remote libraries should be resolved as runtime or compile-time dependencies.
gen_docs | ❌ | boolean | false | Enable to write docs in Markdown during build. It also generates blocks as PNG for App Inventor, Kodular, Niotron and AndroidBuilder.
auto_version | ❌ | boolean | false | Enable to **increment** the version number of each **component** during build.
deannonate | ❌ | boolean | false | Enable to remove `@annotations` from the extension.
filter_mit_classes | ❌ | boolean | false | Enable to skip matching classes provided by **AI2**.
mock_js | ❌ | array | empty | Mock JS for each Component. [Should be present into `assets` directory]. The file name should be like `ComponentName.mock.js`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)
mock_css | ❌ | array | empty | Dedicated CSS for each mock. [Should be present into assets directory]. The file name should be like `ComponentName.mock.css`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)