The build command is used to compile extensions created with Fast. You can run it by executing `fast build <flag>`, where `<flag>` represents any supported options. The resulting AIX file will be located in the `./out` directory.

> ### Note
> If you're using Windows, avoid using CMD (Command Prompt). There's a known issue with Fast that leads to unexpected behavior when run in CMD. Instead, use PowerShell or Git Bash.

## Supported flags

| Flag | Description |
--- | ---
`-r` | This flag designates the current build as a release build. When marked as a release build, Fast applies additional optimizations, resulting in a smaller AIX file.
 