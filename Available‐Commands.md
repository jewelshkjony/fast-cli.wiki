From v2.2.0+, **FAST** provides total **7** commands.

### 🔰 List of Available Commands
These below commands are currently available.
1. [create](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#1%EF%B8%8F%E2%83%A3-create)
2. [build](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#2%EF%B8%8F%E2%83%A3-build)
3. [sync](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#3%EF%B8%8F%E2%83%A3-sync)
4. [clean](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#4%EF%B8%8F%E2%83%A3-clean)
5. [migrate](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#5%EF%B8%8F%E2%83%A3-migrate)
6. [jetify](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#6%EF%B8%8F%E2%83%A3-jetify)
7. [upgrade](https://github.com/jewelshkjony/fast-cli/wiki/Available%E2%80%90Commands#7%EF%B8%8F%E2%83%A3-upgrade)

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

* `-l` is an optional argument. [Default: Java]
* `-dir` is an optional argument. [Default: Current Directory]

## 2️⃣ build
This command is for building a FAST extension project. Learn more [from here](https://github.com/jewelshkjony/fast-cli/wiki/Build%E2%80%90Command).

## 3️⃣ sync
This command is for synchronize your project. If you use any remote dependencies so you need to run this command to resolve those dependencies. Also when you change `kotlin_version` in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) you need to run this command. Learn more [from here](https://github.com/jewelshkjony/fast-cli/wiki#-project-synchronization).

## 4️⃣ clean
This command is for cleaning your project. This cleaning process will delete all caches from your project. If you want to delete the `out` directory, pass `-x` as an argument with this command.

## 5️⃣ migrate
This command is for migrating `Rush`, `extension-template` or `App Inventor` source based extension project to FAST within a few seconds. Learn more [from here](https://github.com/jewelshkjony/fast-cli/wiki/Migrate%E2%80%90command).

## 6️⃣ jetify
This command is for migrating Android support libraries to Androdx. Learn more [from here](https://developer.android.com/tools/jetifier).

## 7️⃣ upgrade
This command is for upgrading FAST to the latest version. Learn more [from here](https://github.com/jewelshkjony/fast-cli/wiki/Upgradation#upgrade-by-command).