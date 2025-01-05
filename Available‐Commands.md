From v2.2.0+, **FAST** provides total **7** commands.

### 🔰 List of Available Commands
These below commands are currently available.
1. [create]()
2. [build]()
3. [sync]()
4. [clean]()
5. [migrate]()
6. [jetify]()
7. [upgrade]()

## 1️⃣ create
This command is for creating a new FAST extension project.<br>
Let's see how to use this command:

1. Open or navigate terminal at where you want to create new project.
2. Run `fast create <ComponentName>`.
3. Enter the package name.
4. Enter author name.
5. Select language (Java or Kotlin) [Default: Java].
6. Done.

Here is one more way to create a project within a single line of commands.
```ps1
fast create <ComponentName> -p <PackageName> -a <AuthorName> -l <Java|Kotlin> -dir <WorkingDirectory>
```

* Providing `-l` argument is optional. [Default: Java]
* Providing `-dir` is optional. [Default: Current Directory]