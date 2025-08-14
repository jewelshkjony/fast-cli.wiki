The build command is used to compile extensions created with FAST. You can run it by executing `fast build <args>`, where `<args>` represents any supported options. The resulting AIX file will be located in the `out` directory.

## 🤝 Supported flags

| Argument | Description |
--- | ---
`-d` | This argument indicates the current build as a debug build. Helpful for debugging the extension.
`-r` | This argument indicates the current build as a release build. When marked as a release build, FAST applies optimizations with ProGuard, resulting in a smaller AIX file.
`-s` | This argument indicates the current build as a release build, FAST applies optimizations with R8 shrinker, resulting in a smaller AIX file.
`-b` | This argument indicates to generate blocks as PNG for each platforms.
 `-o` | This argument indicates to optimize the size of AndroidRuntime.jar by applying hard zip compression.
`-dx` | This argument indicates to generate the DEX Bytecode by the R8 dexer, resulting in smaller `classes.jar`.
`-gradle` | This argument indicates to use Gradle as resolver.
`-maven` | This argument indicates to use Maven as resolver.