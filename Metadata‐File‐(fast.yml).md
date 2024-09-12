The metadata file, `fast.yml`, replaces App Inventor annotations such as `UsesLibraries`, `UsesNativeLibraries`, and `UsesAssets`. Written in YAML format, it defines your extension's metadata, including its dependencies, and required assets with additional build configuration.

## Supported Fields

Field Name | Required? | Default | Description
---|---|---|---
author | ❌ | FAST | The name of the extension developer
auto_version | ❌ | false | If enabled, the version number of every component will be increased automatically.
min_sdk | ✅ | 7 | The minimum Android SDK level your extension supports. Minimum SDK defined in AndroidManifest.xml or @DesignerComponent are ignored, you should always define it here.
kotlin | ❌ | false | If enabled, Kotlin Standard Libraries (V1.9.24) will be included with the extension. If you want to add specific Kotlin Standard Libraries so disable it.
desugar_sources | ❌ | false | If enabled, you will be able to use Java 8 language features in your extension source classes.
desugar_deps | ❌ | false | Enable it, if any of your dependencies use Java 8 language features.
desugar_dex | ❌ | false | If enabled, the D8 tool will generate desugared (classes.jar) classes.dex
deannonate | ❌ | false | If enabled, components @annotations will be not present in built extension.
optimize | ❌ | true | If enabled, it will optimizes the extension with ProGuard.
dependencies | ❌ | empty | Extension dependencies (JAR).
assets | ❌ | empty | Extension assets. [Should be present into assets directory]
mock_js | ❌ | empty | Mock JS for each Component. [Should be present into assets directory]. The file name should be like `ComponentName.mock.js`. {Upcoming feature}
mock_css | ❌ | empty | Dedicated CSS for each mock. [Should be present into assets directory]. The file name should be like `ComponentName.mock.css`. {Upcoming feature}
