The config `fast.yml` file replaces MIT App Inventor 2 annotations such as `UsesLibraries` and `UsesAssets`. Written in YAML format, it defines your extension's configuration, including its dependencies, and required assets with additional build configuration.
* **

### author
* **
The name of the extension developer. FAST will include this info with the extension.

Example:
```yaml
author: JEWEL
```

`Default Value` : `FAST`

### min_sdk
* **
The minimum version number of the Android SDK the extension needs in order to function properly. It must be greater than or equal to `14`.

Example:
```yaml
min_sdk: 14
```

`Default Value` : `14`

### compile_sdk
* **
Define the compile Android SDK API level. If you're getting `android.jar` is not exists issue after changing the compile SDK version, run `fast sync` once.

Example:
```yaml
compile_sdk: 36
```

`Default Value` : `36`

### target_platform
* **
Specify the target builder. Supported builders are: `AppInventor` `Kodular`, `Niotron`, `AndroidBuilder`. When targeting any builder, you'll be to use their provided classes APIs directly in your extension.

Example:
```yaml
target_platform: kodular
```

`Default Value` : `AppInventor`

### java_home
* **
Set project specific JDK home. This attribute is helpful when your project requires a specific version of JDK but your system has a different version of JDK installed.

`Required Premium` : `yes`

Example:
```yaml
java_home: F:/MyFolder/Java/jdk-11
```

### default_args
* **
Define default arguments using space-separated values. This attribute is helpful when we need to write arguments with each `build` / `sync` command.

`Required Premium` : `yes`

Example:
```yaml
default_args: -r -b
```

### resolver
* **
Select resolver tool between `gradle/maven` to fetch transitive dependencies.

`Required Premium` : `yes`

Example:
```yaml
resolver: gradle
```

`Default Value` : `gradle`

### repositories
* **
Default repositories are Maven Central, Google Maven & Maven Local. If the library you want to use is not available in these repositories, add here by specifying their URLs.

`Required Premium` : `yes`

Example:
```yaml
repositories:
- https://jitpack.io/
- https://oss.sonatype.org/content/repositories/releases/
```

`Default Values` : `Maven Central`, `Google Maven`, `Maven Local`

### dependencies
* **
Runtime dependencies [Remote and Local]. NOTE: Run `fast sync` command before building the extension when you're using local .aar or any remote dependencies. Supports local AAR/JAR and remote dependencies. FAST will resolve transitive dependencies for remote artifacts.

`Required Premium` : `conditional`

Example:
```yaml
dependencies:
- groupId:artifactId:version (premium)
- aar-library.aar
- jar-library.jar
```

### compile_time
* **
Compile-time dependencies [Remote and Local]. NOTE: Run `fast sync` command before building the extension when you're using local .aar or any remote dependencies. Supports local AAR/JAR and remote dependencies. FAST will resolve transitive dependencies for remote artifacts.

`Required Premium` : `conditional`

Example:
```yaml
compile_time:
- groupId:artifactId:version (premium)
- aar-library.aar
- jar-library.jar
```

### shared_deps
* **
Common libraries to include as-is without optimization at compile time. Packaged within the extension's AAR to avoid D8 duplicate class conflicts.

`Required Premium` : `yes`

Example:
```yaml
shared_deps:
- groupId:artifactId:version
- aar-library.aar:groupId:artifactId # Defining groupId and artifactId is recommended for local AARs
- jar-library.jar:groupId:artifactId # Mandatory for local JARs
```

### excludes
* **
Define dependencies to skip during resolve. [Remote and Classes]

Example:
```yaml
excludes:
- groupId:artifactId:version (premium)
- com.example.test.**
```

### assets
* **
Extension assets. [Should be present in assets directory]

Example:
```yaml
assets:
- my-awesome-asset.anything
```

### app_assets
Attach application assets. [Should be present in assets directory]

`Required Premium` : `yes`

Example:

```yaml
app_assets:
- my-awesome-asset.anything
```

### apply_rules
* **
Define AAR libraries to apply ProGuard rules from them. [Remote and Local]

`Required Premium` : `yes`

Example:
```yaml
apply_rules:
- groupId:artifactId:version
- aar-library.aar
```

### aars
* **
Define AAR libraries to attach with extension. [Remote and Local]

`Required Premium` : `yes`

Example:
```yaml
aars:
- groupId:artifactId:version
- aar-library.aar
```

### manifests
* **
Define AAR libraries to merge manifest from them. [Remote and Local]

Run `fast sync -mani` to merge manifests and override to `$PROJECT_DIR/src/AndroidManifest.xml`.

`Required Premium` : `yes`

Example:
```yaml
manifests:
- groupId:artifactId:version
- aar-library.aar
```

### xmls
* **
Attach custom XML to bundle it with APK. [Should be present in assets directory within relative child directory]

`Required Premium` : `yes`

Example:
```yaml
xmls:
- targetPath/file.xml
```

Here the `target-path` is a sub-directory under `$PROJECT_DIR/assets`. And the xml will be written in `res/<targetPath>/<file.xml>`.

### shader
* **
Define packages to relocate them. This feature helps to resolve duplicate classes conflicts.

`Required Premium` : `yes`, at least `120` days.

Example:
```yaml
shader:
- com.company.package.**
```

### override
Define libraries to override them over provided libraries. [Remote and Local]

`Required Premium` : `yes`

Example:
```yaml
override:
- groupId:artifactId:version
- my-library.aar
- provided-library.jar # Note: JAR library name should match the provided one. Include the updated library inside the `dependencies` attribute.
```

### jni_libs
Attach JNI native libraries to bundle them with APK. [Should be present in assets directory within relative child directory]

`Required Premium` : `yes`

Example:
```yaml
jni_libs:
- arm64-v8a/libhello-jni.so
```

### target_abis
Specify Target ABIs for compiling/attaching native libraries. Defaults to all ABIs if not specified, or accepts only for the listed ABIs. Supported ABIs: `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`

Example:
```yaml
target_abis: arm64-v8a, x86_64
```

### kotlin
* **
If enabled, Kotlin Standard Libraries will be included with the extension.

Example:
```yaml
kotlin: true
```

`Default Value` : `false`

### kotlin_version
* **
Define specific Kotlin Compiler version if required for your project. Run `fast sync` once to download the specific compiler if missing.

Example:
```yaml
kotlin_version: 1.9.24
```

`Default Value` : `1.9.24`

### xtend
* **
If enabled, Xtend Standard Libraries will be included with the extension.

`Required Premium` : `yes`

Example:
```yaml
xtend: true
```

`Default Value` : `false`

### scala
* **
If enabled, Scala Standard Library will be included with the extension.

`Required Premium` : `yes`

Example:
```yaml
scala: true
```

`Default Value` : `false`

### fastguard
* **
Enable to obfuscate hardcoded string literals. Supported values (true/false/source)

`Required Premium` : `yes`, at least `14` days.

Example:
```yaml
fastguard: true
```

`Default Value` : `false`

### minimizer
* **
If enabled, unused classes will be removed. [Accepts: boolean or array]

`Require Premium` : `yes`, at least `30` days.

Example:
```yaml
minimizer: true
```

`Default Value` : `false`

Alternatively, if you want to exclude specific classes from the minimization process:
```yaml
minimizer:
- com.company.example.**
```

### R8
* **
If enabled, extension will be optimized using R8.

Example:
```yaml
R8: true
```

`Default Value` : `false`

### R8_fullMode
Full mode does not automatically keep classes or members that are only referenced via reflection.

Example:
```yaml
R8_fullMode: true
```

`Default Value` : `false`

### proguard
* **
If enabled, extension will be optimized using ProGuard.

Example:
```yaml
proguard: true
```

`Default Value` : `false`

### desugar_sources
* **
Enable to desugar extension's source code.

`Required Premium` : `no`

Example:
```yaml
desugar_sources: true
```

`Default Value` : `false`

### desugar_deps
* **
Enable to desugar runtime dependencies.

`Required Premium` : `no`

Example:
```yaml
desugar_deps: true
```

`Default Value` : `false`

### desugar_core
* **
Enable to run coreLibraryDesugaring task.

`Required Premium` : `yes`, at least `120` days.

Example:
```yaml
desugar_core: true
```

`Default Value` : `false`

### desugar_dex
* **
If enabled, the D8 tool will generate desugared `classes.dex`.

Example:
```yaml
desugar_dex: true
```

`Default Value` : `true`

### syntax
* **
Enable to use modern Java (9-25) syntax in extension source code.

`Required Premium` : `yes`

Example:
```yaml
syntax: true
```

`Default Value` : `false`

### gen_docs
* **
Enable to write docs in Markdown during build. It also generate blocks as PNG for `App Inventor`, `Kodular`, `Niotron` and `AndroidBuilder`. Pass `-b` as an additional argument to trigger the Blocks Generator.

Example:
```yaml
gen_docs: true
```

`Default Value` : `false`

### shadow_blocks
* **
Enable to generate blocks with shadow blocks. NOTE: Blocks generator should be enabled.

`Required Premium` : `yes`

Example:
```yaml
shadow_blocks: true
```

`Default Value` : `false`

### deannonate
* **
Enable to remove @annotations from the extension.

Example:
```yaml
deannonate: true
```

`Default Value` : `false`

### omit_provided_classes
* **
Enable to remove platform provided classes from extension. This feature helps to resolve duplicate classes conflicts.

Example:
```yaml
omit_provided_classes: true
```

`Default Value` : `false`

### mock_js
* **
Mock JS for each Component. [Should be present into `assets` directory]. The file name should be like `ComponentName.mock.js`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)

`Required Premium` : `yes`

Example:
```yaml
mock_js:
- MyComponentName.mock.js
```

### mock_css
* **
Dedicated CSS for each mock. [Should be present into assets directory]. The file name should be like `ComponentName.mock.css`. [(Upcoming feature)](https://github.com/mit-cml/appinventor-sources/pull/3200)

`Required Premium` : `yes`

Example:
```yaml
mock_css:
- MyComponentName.mock.css
```