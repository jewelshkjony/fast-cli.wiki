The config file, `fast.yml`, replaces MIT App Inventor 2 annotations such as `UsesLibraries` and `UsesAssets`. Written in YAML format, it defines your extension's configuration, including its dependencies, and required assets with additional build configuration.

## Supported Fields

Field Name | Required? | Type | Default | Description
-|-|-|-|-
author | ✅ | text | FAST | The **name** of the extension developer
min_sdk | ✅ | number | 7 | Define the **minimum** Android SDK level your extension supports.
proguard | ❌ | boolean | false | If enabled, extension will be optimized using **ProGuard**.
R8 | ❌ | boolean | false | If enabled, extension will be optimized using **R8**.
kotlin | ❌ | boolean | false | If enabled, **Kotlin Standard** Libraries will be **included** with the extension.
kotlin_version | ❎ | number | 1.9.24 | Kotlin **Compiler version** (Required when `kotlin` is enabled)
desugar_sources | ❌ | boolean | false | If enabled, you will be able to use **Java 8** language **features** in your extension **source code**.
desugar_deps | ❌ | boolean | false | Enable it, if any of your **dependencies** use **Java 8** language **features**.
desugar_dex | ❌ | boolean | false | If enabled, the **D8** tool will generate **desugared** jar (`classes.dex`)
repositories | ❌ | array | empty | Specify **custom repos** using their **URL**.
dependencies | ❌ | array | empty | Extension **dependencies** [**JAR** & **AAR** Should be present into `deps` directory]
compile_time | ❌ | array | empty | Define **compile-time** dependencies only [`Remote only`]
excludes | ❌ | array | empty | Define **dependencies** those are should be **skipped** during resolving. [`Remote only`]
assets | ❌ | array | empty | Extension assets. [Should be present into `assets` directory]
gen_docs | ❌ | boolean | false | Enable to **generate documentation** in **Markdown** for your extension during build.
auto_version | ❌ | boolean | false | Enable to **increment** the version number of each **component** during build.
deannonate | ❌ | boolean | false | Enable to remove `@annotations` from the extension.
filter_mit_classes | ❌ | boolean | false | Enable to skip matching classes provided by **AI2**.
xmls | ❌ | array | empty | Attach custom [XML](https://github.com/mit-cml/appinventor-sources/pull/3292) to bundle it with **APK**. [Should be present into `assets` directory within relative child directory]
mock_js | ❌ | array | empty | Mock JS for each Component. [Should be present into `assets` directory]. The file name should be like `ComponentName.mock.js`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)
mock_css | ❌ | array | empty | Dedicated CSS for each mock. [Should be present into assets directory]. The file name should be like `ComponentName.mock.css`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)
