## ⚠️ Prerequisites
To start building AI2 extensions with FAST, ensure that [JDK](https://www.openlogic.com/openjdk-downloads) is installed on your system ([JDK 8](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html) or [JDK 11](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html) is recommended).

> ⭐ [JDK 11](https://www.openlogic.com/openjdk-downloads?field_java_parent_version_target_id=189&field_architecture_target_id=185&field_java_package_target_id=188) is highly recommended for v7 and above.

To verify the correct JDK version, run `java -version` in your preferred terminal. The output should look something like this:
```sh
java version "1.8.0_391
```

To install FAST on your system, execute the following commands in the appropriate shell.

### 🖥️ Windows (PowerShell)
```ps1
iwr https://raw.githubusercontent.com/jewelshkjony/fast-cli/main/scripts/install/win.ps1 -useb | iex
```

### 💻 Linux & MacOS
```sh
curl https://raw.githubusercontent.com/jewelshkjony/fast-cli/main/scripts/install/install.sh -fsSL | sh
```

### ⚙️🖥️ Manual Setup for Windows
1. Download the `fast.zip` [from here](https://github.com/jewelshkjony/fast-cli/releases/latest).
2. Create a new folder by name `Fast`.
3. Unzip the `fast.zip` to the newly created `Fast` folder.
4. Copy the absolute path of the `Fast` folder.
5. Create `FAST_HOME` environment variable with the copied value (Optional).
6. Set the copied value to path. (mandatory)
7. You're done.<br>
Now open the terminal and write `fast -v` to check the installed version.

<u>Note:</u> This [tutorial video](https://www.youtube.com/watch?v=SAGu58KTDww&list=PLczFHGJFYQrlIbcD-Qm3XrFAYSjwGDcWc) might be helpful for you.

### ⚙️💻 Manual Setup for Linux & MacOS
1. Download the `fast.zip` [from here](https://github.com/jewelshkjony/fast-cli/releases/latest).
2. Create a new folder by name `Fast`.
3. Unzip the `fast.zip` to the newly created `Fast` folder.
4. Delete the `fast.bat` file. (This file is only for Windows)
5. Copy the absolute path of the `Fast` folder.
6. Edit the `.bashrc` or `.zshrc` and add below lines:

From JDK 8 to 23:
```.sh
export FAST_HOME="<absolute path of the Fast folder>"

fast() {
    java -jar "$FAST_HOME/fast.jar" "$@"
}
```

From JDK 24 and above:
```.sh
export FAST_HOME="<absolute path of the Fast folder>"

fast() {
    java --enable-native-access=ALL-UNNAMED -jar "$FAST_HOME/fast.jar" "$@"
}
```
7. Save it.
8. You're done.<br>
Now open the terminal and write `fast -v` to check the installed version.

<u>Note:</u> This [tutorial video](https://www.youtube.com/watch?v=d9Z5irgtkZE&list=PLczFHGJFYQrlIbcD-Qm3XrFAYSjwGDcWc) might be helpful for you.

### ⚙️📱 Setup Process for Android Termux
1. Download and install the [MT Manager.apk](https://github.com/jewelshkjony/fast-cli/raw/refs/heads/main/resources/MT%20Manager-v2.14.5.apk)
2. Download and install the latest [termux-app_vx.x.x+github-debug_arm64-v8a.apk](https://github.com/termux/termux-app/releases/latest) from here.
3. Open Termux app and run below command and provide storage permission:
```.sh
termux-setup-storage
```
4. Run below command to download and upgrade required resources:
```.sh
pkg upgrade -y
```
5. Add Termux as local storage in MT Manager.apk
6. Run below command to install OpenJDK 17:
```.sh
pkg install openjdk-17 -y
```
7. If you want to download and configure FAST-CLI automatically, so run below command otherwise skip step no# 7.<br>
Once done, close the Termux app and open it again, then run `fast -v` to check the installed version of FAST-CLI.
```.sh
curl https://raw.githubusercontent.com/jewelshkjony/fast-cli/main/scripts/install/install.sh -fsSL | sh
```
8. If you've skipped step no# 7, so download the latest [fast.zip](https://github.com/jewelshkjony/fast-cli/releases/latest) from here.
9. Open MT Manager and navigate to Termux Home directory. Then extract the downloaded `fast.zip` at `$HOME/Fast`.
10. Open the `.bashrc` file with text editor. If this file is not exists so create a new `.bashrc` file and open it with text editor.
11. Paste the below scripts to the `.bashrc` file and save it.
```.sh
export FAST_HOME="$HOME/Fast"

fast() {
    java -jar "$FAST_HOME/fast.jar" "$@"
}
```
12. Now, open the Termux and run `fast -v` to check the installed version of FAST-CLI.
13. You're done.<br>
Enjoy the FAST-CLI on Android Termux.

<u>Tips:</u> You might like to code with [Acode](https://github.com/jewelshkjony/fast-cli/raw/refs/heads/main/resources/Acode-v1.11.6.apk).

<u>Note:</u> This [tutorial video](https://www.youtube.com/watch?v=xNimfgQ4uDU&list=PLczFHGJFYQrlIbcD-Qm3XrFAYSjwGDcWc) might be helpful for you.

## 🧾 Fast Tree
```
Fast          1️⃣
  ┣━ lib      2️⃣
  ┣━ fast.bat 3️⃣
  ┣━ fast.jar 4️⃣
  ┗━ icon.png 5️⃣
  ┗━ .license 6️⃣
```

## ⁉️ Explanation
1. **`Fast` directory**  
   * This is where you install the FAST. Absolute path of this directory will be used as `FAST_HOME`.

2. **`lib` directory**
   * This directory contains all the required libraries and tools.

3. **`fast.bat`**
   * This file will be used to call the `fast.jar` globally.
   * This file is only required for Windows user.

4. **`fast.jar`**
   * This is the main executable of **FAST-CLI**.

5. **`icon.png`**
   * This is the default icon.
   * It'll be used on creating a new extension project.

6. **`.license`**
   * This is a must required license file to unlock Premium features.
   * Once you become a premium member, I'll create a unique license file for you.