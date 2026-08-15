From v7.0.0, **FAST** provides total **8** commands.

## 🗺️ Global Arguments
These arguments are supported globally. It means you can pass these global arguments with all available commands.

| Argument | Description |
--- | ---
`-d` | Pass this argument to enable verbose logging. It enables debug compilation with the `build` command. Helpful for debugging the extension.
`-dir` | You can change the current working directory with this argument. E.g. `-dir <absolute-path-of-directory>`. 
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

# clean
This command is for cleaning your project. This cleaning process will delete all caches from your project. If you want to delete the `out` directory, pass `-x` as an argument with this command.

# jetify
This command is for migrating Android support libraries to Androdx. Learn more [from here](https://developer.android.com/tools/jetifier).

# migrate
This command is for migrating `Rush`, `extension-template` or `App Inventor` source based extension project to FAST within a few seconds. Learn more [from here](https://github.com/jewelshkjony/fast-cli/wiki/Migrate%E2%80%90command).

# upgrade
This command is for upgrading FAST to the latest version. Learn more [from here](https://github.com/jewelshkjony/fast-cli/wiki/Upgradation#upgrade-by-command).