The config file, `fast.yml`, replaces MIT App Inventor 2 annotations such as `UsesLibraries` and `UsesAssets`. Written in YAML format, it defines your extension's configuration, including its dependencies, and required assets with additional build configuration.
* **

### author
* **
The name of the extension developer. FAST will include this info with the extension.

Example:
```yaml
author: JEWEL
```

### min_sdk
* **
The minimum version number of the Android SDK the extension needs in order to function properly. It must be greater than or equal to `14`.

Example:
```yaml
min_sdk: 14
```

### compile_sdk
* **
Define the compile Android SDK API level. If you're getting `android.jar` is not exists issue after changing the compile SDK version, run `fast sync` once.

Example:
```yaml
compile_sdk: 35
```

### java_home
* **
Set project specific JDK home. Requires premium access. This attribute is helpful when your project requires a specific version of JDK but your system has a different version of JDK installed.

Example:
```yaml
java_home: F:/MyFolder/Java/jdk-11
```

### default_args
* **
Define default arguments using space-separated values. Requires premium access. This attribute is helpful when we need to write arguments with each build/sync command.

Example:
```yaml
default_args: -r -b
```

### resolver
* **
Select resolver tool between `gradle/maven` to fetch transitive dependencies. Requires premium access.

Example:
```yaml
resolver: gradle
```

### repositories
Default repositories are Maven Central, Google Maven & Maven Local. If the library you want to use is not available in these repositories, add here by specifying their URLs. Requires premium access.

Example:
```yaml
repositories:
- https://jitpack.io/
```

### dependencies
Runtime dependencies [Remote and Local]. NOTE: Run `fast sync` command before building the extension when you're using local .aar or any remote dependencies. Supports local AAR/JAR and remote dependencies. FAST will resolve transitive dependencies for remote artifacts.

Example:
```yaml
dependencies:
- groupId:artifactId:version (premium)
- aar-library.aar
- jar-library.jar
```

### compile_time
Compile-time dependencies [Remote and Local]. NOTE: Run `fast sync` command before building the extension when you're using local .aar or any remote dependencies. Supports local AAR/JAR and remote dependencies. FAST will resolve transitive dependencies for remote artifacts.

Example:
```yaml
compile_time:
- groupId:artifactId:version (premium)
- aar-library.aar
- jar-library.jar
```

### excludes
Define dependencies to skip during resolve. [Remote and Classes]

Example:
```yaml
excludes:
- groupId:artifactId:version
- com.example.test.**
```

### assets
Extension assets. [Should be present in assets directory]

Example:
```yaml
assets:
- my-awesome-asset.anything
```

### apply_rules
Define AAR libraries to apply ProGuard rules from them. [Remote and Local] Requires premium access.

Example:
```yaml
apply_rules:
- groupId:artifactId:version
- aar-library.aar
```

### aars
Define AAR libraries to attach with extension. [Remote and Local] Requires premium access.

Example:
```yaml
aars:
- groupId:artifactId:version
- aar-library.aar
```

### manifests
Define AAR libraries to merge manifest from them. [Remote and Local] Requires premium access. Run `fast sync -mani` to merge and override the `$PROJECT_DIR/src/AndroidManifest.xml`.

Example:
```yaml
manifests:
- groupId:artifactId:version
- aar-library.aar
```

### xmls
Attach custom XML to bundle it with APK. Requires premium access. [Should be present in assets directory within relative child directory]

Example:
```yaml
xmls:
- <target-path>/myfile.xml
```

### shader
Define packages to relocate them. Requires premium access.

Example:
```yaml
shader:
- com.company.package.**
```

### kotlin
If enabled, Kotlin Standard Libraries will be included with the extension.

Example:
```yaml
kotlin: true
```

### kotlin_version
Define specific Kotlin Compiler version if required for your project. Run `fast sync` once to download the specific compiler if missing.

Example:
```yaml
kotlin_version: 1.9.24
```

### xtend
If enabled, Xtend Standard Libraries will be included with the extension. Requires premium access.

Example:
```yaml
xtend: true
```

### fastguard
Enable to obfuscate hardcoded string literals. Requires premium access. Supported values (true/false/source)

Example:
```yaml
fastguard: true
```

### mock_js
* **
Mock JS for each Component. [Should be present into `assets` directory]. The file name should be like `ComponentName.mock.js`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)

Example:
```yaml
mock_js:
- MyComponentName.mock.js
```

### mock_css
* **
Dedicated CSS for each mock. [Should be present into assets directory]. The file name should be like `ComponentName.mock.css`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)

Example:
```yaml
mock_css:
- MyComponentName.mock.css
```