🏃‍♂️ **FAST** (<ins>Feature-rich AppInventor Source Terminal</ins>) is An Efficient Way to Build & Publish App Inventor Extensions.<br>
With **FAST**, you no longer need to use any class level annotations except `@DesignerComponent` or `@Component`.<br>

🏅 If you are interested in accessing its premium features, please consider making a request for a ([weekly](https://buymeacoffee.com/jewelshkjony/e/491987)/[monthly](https://buymeacoffee.com/jewelshkjony/e/491973)/[yearly](https://buymeacoffee.com/jewelshkjony/e/491976)/[lifetime](https://buymeacoffee.com/jewelshkjony/e/412700)) premium access.

## 🪶 Features
<kbd>🥇 Premium features</kbd>
- [Core Library](https://developer.android.com/studio/write/java8-support#library-desugaring) & [Java 8 Desugaring](https://developer.android.com/studio/write/java8-support).
- FastGuad (String Obfuscator).
- [Maven](https://mvnrepository.com/) & [Gradle](https://docs.gradle.org/current/userguide/dependency_resolution.html) Dependency Resolver.
- Android [manifests-merging](https://developer.android.com/build/manage-manifests#merge-manifests).
- [Package Relocator](https://gradleup.com/shadow/configuration/relocation/) (Repackage classes).
- [Minimizer](https://gradleup.com/shadow/configuration/minimizing/) (Strip unused classes).
- [Xtend](https://eclipse.dev/Xtext/xtend/) Programming Language.
- [Haxe](https://haxe.org/) Programming Language.
- [Scala](https://www.scala-lang.org/) Programming Language.
- Modern Java (9-25) syntax.
- [Attach AAR](https://github.com/mit-cml/appinventor-sources/pull/3555) Libraries.
- Attach [Custom XML](https://github.com/mit-cml/appinventor-sources/pull/3292).
- Generates [Shadow blocks](https://github.com/jewelshkjony/fast-cli/blob/main/ReleaseNotes.md#whats-called-shadow-blocks%EF%B8%8F).
- Apply ProGuard/R8 rules from AARs.
- Copy blocks into Clipboard.
- [Project specific JDK](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)#java_home).
- [Specifying defaults arguments](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)#default_args).
- Supports compiling [AIDL](https://developer.android.com/develop/background-work/services/aidl) sources.

<kbd>🔥 Hot features</kbd>
- Dynamic Android [Compile SDK](https://developer.android.com/build#android_sdk_settings) API level.
- Generates docs in Markdown.
- Generates blocks as PNG for each builder when `-b` passed.
- Dynamic [ProGuard](https://github.com/Guardsquare/proguard) library.
- Integration of [R8 Shrinker](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization#overview).
- Dynamic [Kotlin Compiler](https://kotlinlang.org/docs/command-line.html).
- Seamless support for Java, Kotlin, Xtend, Haxe & Scala languages.
- Supports `AAR` as dependencies.
- Supports for multi-components in extension.
- Direct process helper classes without pre-compiling when JDK 8/11.
- Supports red <small><kbd>drop-down</kbd></small> helper blocks.
- All `@annotations` will be removed from built AIX even no ProGuard/R8.
- Supports GitHub [Actions](https://github.com/features/actions) workflows.

<kbd>💧 Cool features</kbd>
- Inspect and print extension metadata with `check` command.
- SHA-256 Checksum Generation.
- Code suggestions on [VSCode](https://code.visualstudio.com/), [Eclipse](https://eclipseide.org/), [IntelliJ IDEA](https://www.jetbrains.com/idea/) & [Android Studio](https://developer.android.com/studio).
- Declare manifest in AndroidManifest.xml.
- Supports shorthand class names `(e.g: ...MyService)` in manifest.
- Keep classes declared in manifest automatically when `-m` passed.
- Auto Project migration from [Rush](https://github.com/shreyashsaitwal/rush-cli), [extension-template](https://github.com/mit-cml/extension-template) & [AI2 source](https://github.com/mit-cml/appinventor-sources/) based project.
- [Jetifier](https://developer.android.com/tools/jetifier) to migrate Android support libraries to Androidx.
- Java 8 support, including lambda expressions `()->`.
- Generates a smaller size of extension.
- Ability to filter AI2 provided classes to reduce the AIX size.
- Ready for server side integration.

## 🤝 Supported OS
- Windows
- Linux
- MacOS
- Android <small>(Termux)</small>

## 🔌 Installation
- [Using PowerShell](https://github.com/jewelshkjony/fast-cli/wiki/Installation#%EF%B8%8F-windows-powershell)
- [Using Shell](https://github.com/jewelshkjony/fast-cli/wiki/Installation#-linux--macos)
- [Android Termux](https://github.com/jewelshkjony/fast-cli/wiki/Installation#%EF%B8%8F-setup-process-for-android-termux)

## 📂 Creating a New Project
1. Open or navigate terminal at where you want to create your extension project.
2. Run `fast create <extension_name>` and simply follow the prompts.
3. Your brand-new **FAST** project is ready to go! 🎉

## 💽 Building a FAST Project
1. Open or navigate terminal at where your project is.
2. Run `fast build`, once the build process finishes, your extension will be available in the out directory.
3. Congratulations! You've just built your first **FAST** extension.<br>
For more details about the `build` command and its available flags, visit the [Build Command](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#build) Wiki.

## ❓ What Makes FAST Different?
1. If you examine the generated Java file for your extension, you'll notice that there are no class-level annotations except `@DesignerComponent` or `@Component`. Writing the `@DesignerComponent` or `@Component` annotation is mandatory to declare the component class. In this way, you'll be able to use multi-component within a single extension.

2. FAST replaced old annotations with new and short annotations. However, old annotations are still supported.
    * `@DesignerComponent` -> `@Component`
    * `@DesignerProperty` -> `@Designer`
    * `@SimpleProperty` -> `@Property`
    * `@SimpleFunction` -> `@Function`
    * `@SimpleEvent` -> `@Event`

## 🗒️ The Config File (`fast.yml`)
Instead of traditional build configurations and minimum Android SDK requirements, **FAST** uses a config file called `fast.yml`. This file manages everything, including external libraries and assets required by your extension. To learn more, visit the [Config File](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) Wiki.

> ### Note
> Local dependencies and assets specified in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) must be placed in the `deps` and `assets` directories, respectively.

## 🈸 AndroidManifest.xml
Writing Java @annotations to define Android manifest elements is very painful.

With **FAST**, there’s no need to worry. It provides built-in support for using an `AndroidManifest.xml` file directly. This file is automatically generated inside the `src` directory when you create your extension using the `fast create` command.

> ### Note
> Due to restrictions in MIT App Inventor's extension system, not all manifest tags are supported. For a detailed list of allowed tags, refer to the [Android Manifest File](https://github.com/jewelshkjony/fast-cli/wiki/Android%E2%80%90Manifest%E2%80%90File) Wiki.

## 🥷 Code Optimization and Obfuscation
When building your extension with the (`-r`) argument, **FAST** obfuscates, shrinks, and optimizes your Java code using **ProGuard**. You can customize the default behavior by modifying the **ProGuard** rules file (`proguard-rules.pro`), located in the `src` directory. Make sure that the **ProGuard** is enabled in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)).

```yaml
proguard: true
```

## 🔪 Uses of R8 Shrinker
If you want to use the **R8** shrinker tool instead of **ProGuard** so pass `-s` as an argument instead of `-r`. Make sure that the **R8** is enabled in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)).

```yaml
R8: true
```

## 🔃 Project Synchronization
To synchronize your project, execute the `fast sync` command. This will download any necessary or missing dependencies and integrate them into your project. For more details about the `sync` command and its available flags, visit the [Sync Command](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#sync) Wiki.

* Why/when Sync is Required?

Answer: When you modify, add or removed libraries from `dependencies`, `compile_time` or `excludes` you need to sync your project. Also when you make changes in `kotlin` or `kotlin_version` you need to sync your project.
