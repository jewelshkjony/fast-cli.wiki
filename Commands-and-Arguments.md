From v8.2.0, **FAST** provides total **9** commands.

## 🗺️ Global Arguments
These arguments are supported globally. It means you can pass these global arguments with all available commands.

| Argument | Description |
--- | ---
`-d` | Pass this argument to enable verbose logging. It enables debug compilation with the `build` command. Helpful for debugging the extension.
`-dir` | You can change the current working directory with this argument. E.g. `-dir <absolute-path-of-directory>`.
`-yml` | Pass to use this config for this build/sync. E.g. `-yml <kodular.yml>`
`-minSdk` | Pass to override project's minimum Android SDK API.
`-gradle` | Pass to use Gradle as dependency resolver.
`-maven` | Pass to use Maven as dependency resolver.

## 🔰 List of Available Commands
These below commands are currently available.
1. [create](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#create)
2. [sync](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#sync)
3. [build](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#build)
4. [copy](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#copy)
5. [clean](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#clean)
6. [jetify](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#jetify)
7. [migrate](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#migrate)
8. [upgrade](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#upgrade)
9. [check](https://github.com/jewelshkjony/fast-cli/wiki/Commands-and-Arguments#check)

# create
This command is used to create a new FAST extension project.

Steps to run this command:
1. Open or navigate terminal at where you want to create new project.
2. Run `fast create <ComponentName>`.
3. Enter the package name. Example: `com.jewel`
4. Enter author name. Example: `JEWEL`
5. Select language (Java | Kotlin | Xtend) [Default: Java]. Example: `Java`
6. Done.

Below arguments can be passed with this command:
| Argument | Description |
--- | ---
`-p` | Pass package name to create project with.
`-a` | Pass author name to create project with.
`-l` | Pass language name to create project with.
`-case` | Pass to make the package name case sensitive.
`-all` | Pass to write all the available attributes in `fast.yml`.

Here is one more way to create a project within a single line of commands.
```ps1
fast create <ComponentName> -p <PackageName> -a <AuthorName> -l <Java|Kotlin|Xtend> -dir <WorkingDirectory>
```

# sync
This command is used to synchronize your project. If you use any remote dependencies so you need to run this command to resolve those dependencies. Also when you change `kotlin_version` in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) you need to run this command.

Steps to run this command:
1. Open or navigate terminal at where your project is.
2. Run `fast sync`.
3. Done.

Below arguments can be passed with this command:
| Argument | Description |
--- | ---
`-f` | Pass to clear caches before parsing AARs.
`-mani` | Pass to merge manifests from libraries to `$PROJECT_DIR/src/AndroidManifest.xml`.
`-self` | Pass to resolves required tools from outside of project directory.
`--del-remote` | Pass to clear the caches of downloaded dependencies for the current project.
`--del-local` | Pass to clear the caches of parsed local AARs.
`-ns` | Pass this flag to resolve dependencies with `sources.jar`.

# build
This command is used to compile extensions created with FAST. You can run it by executing `fast build <args>`, where `<args>` represents any supported options. The resulting AIX file will be located in the `out` directory.

Steps to run this command:
1. Open or navigate terminal at where your project is.
2. Run `fast build`.
3. Done.

Below arguments can be passed with this command:
| Argument | Description |
--- | ---
`-r` | This argument indicates the current build as a release build. When marked as a release build, FAST applies optimizations with ProGuard, resulting in a smaller AIX file.
`-s` | This argument indicates the current build as a release build, FAST applies optimizations with R8 shrinker, resulting in a smaller AIX file.
`-b` | This argument indicates to generate blocks as PNG for each platforms.
`-mini` | Pass to run minimizer (Strips unused classes).
`-dx` | This argument indicates to generate the DEX Bytecode by the R8 dexer, resulting in smaller `classes.jar`.
`-o` | This argument indicates to optimize the size of AndroidRuntime.jar by applying hard zip compression.
`-m` | Pass to keep (activity, service, receiver, provider) classes declared in manifest.
`-kt` |  Pass to keep kotlin module & metadata while merging dependencies.
`--core-lib` | Pass to run coreLibraryDesugaring task.
`--non-class` | Pass to allow non class resources while merging dependencies.
`-shadow` | Pass to run the blocks generator to generate shadow blocks.
`-online` | Pass to run Gradle resolver with internet access.

# copy
This command is used to copy selected blocks into Clipboard.

Steps to run this command:
1. Open or navigate terminal at where your project is.
2. Run `fast copy`.
3. Select builder to copy blocks for.
4. Select component to copy blocks for.
5. Select blocks type to copy blocks them.
6. Done.

# clean
This command is used to clean your project. This cleaning process will delete all caches from your project.

Steps to run this command:
1. Open or navigate terminal at where your project is.
2. Run `fast clean`.
3. Done.

Below arguments can be passed with this command:
| Argument | Description |
--- | ---
`-x` | Pass to delete the `$PROJECT_DIR/out` directory.

# jetify
This command is used to migrate Android support libraries to Androdx. Learn more [from here](https://developer.android.com/tools/jetifier).

Steps to run this command:
1. Open or navigate terminal at where your project is.
2. Run `fast jetify`.
3. Done.

# migrate
This command allows you to convert your old extensions (`Rush`, `extension-template` or `App Inventor` source based) project to FAST. Regardless of the size of your extension, the migration will be completed in just a few seconds.

#### ❓️ How to Migrate Rush Project
Two ways available to migrate Rush project.

1. The first way is:
    * Open or navigate terminal at where your Rush project is.
    * Run `fast migrate`.
    * The current Rush project will be migrated to FAST.
    * Done.

2. The second way is:
    * Open or navigate terminal at where you want to create the migrated project.
    * Rush `fast migrate <rush.yml>` (Absolute path of the `rush.yml` file.)
    * If the migration succeeds, congratulations! Your extension has been migrated to FAST and will be located one directory up with the same name as your extension.
    * Done.

#### ❓️ How to Migrate Template Project
To migrate your extension built using extension-template, follow these steps:
1. Open or navigate terminal at where you want to create the migrated project.
2. Run `fast migrate <build.xml> <extension.aix>`
    * `<build.xml>` (Absolute path of `build.xml`)
    * `<extension.aix>` (Absolute path of the output extension file that was generated by extension-template.)
3. If the migration succeeds, congratulations! Your extension has been migrated to FAST and will be located one directory up with the same name as your extension.
4. Done.

#### ❓️ How to Migrate AI2 Source Based Project
To migrate your extension built using App Inventor source, follow these steps:
1. Open or navigate terminal at where you want to create the migrated project.
2. Run `fast migrate <build.xml> <extension.aix>`
    * `<build.xml>` (Absolute path of `build.xml`.)
    * `<extension.aix>` (Absolute path of the output extension file that was generated by App Inventor source.)
3. If the migration succeeds, congratulations! Your extension has been migrated to FAST and will be located one directory up with the same name as your extension.
4. Done.

#### ❓️ How to Migrate old FAST project
It's very simple. You can do it yourself by modifying the `fast.yml`, or use below steps:
1. Open or navigate terminal at where your project is.
2. Run `fast migrate`.
3. Done.

# upgrade
This command is used to upgrade FAST to the latest version.

Steps to run this command:
1. Open terminal and run `fast upgrade`.
2. Select update type.
3. FAST will download the zip and re-install it.
4. Done.

Below arguments can be passed with this command:
| Argument | Description |
--- | ---
`-f` | Pass to force download even no update is available. (Clean install)
`-to` | Pass to download any specific version using version name.

# check
This command is used to inspect and print extension metadata (including SHA-256).

Steps to run this command:
1. Open the terminal.
2. Run `fast check <file|url> [optional-args...]`
3. Done.

Below arguments can be passed:
| Argument | Description |
--- | ---
`_t` | Community session token. Retrieve this from your browser's Developer Tools under Cookies (`_t`).

If any other tags & values are required to download any file from internet, those can be passed. If the tag starts with underscore (_) so it can be passed as it is, otherwise add two underscore (__) before the tag.

Example with local file:
```bash
fast check <absolute-path-file>
```

Example with URL:
```bash
fast check https://community.appinventor.mit.edu/uploads/short-url/ooiQWWvJXgghWXYT0kZTJTNyGLT.aix _t <your_session_token>
```