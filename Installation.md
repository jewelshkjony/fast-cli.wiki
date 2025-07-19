## ⚠️ Prerequisites
To start building AI2 extensions with FAST, ensure that [JDK](https://www.openlogic.com/openjdk-downloads) is installed on your system ([JDK 8](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html) or [JDK 11](https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html) is recommended).<br>
To verify the correct JDK version, run `java -version` in your preferred terminal. The output should look something like this:

```sh
java version "1.8.0_391
```

To install FAST on your system, execute the following commands in the appropriate shell.

### 🖥️ Windows (PowerShell)
```ps1
iwr https://raw.githubusercontent.com/jewelshkjony/fast-cli/main/scripts/install/win.ps1 -useb | iex
```

### 💻 Linux, MacOS & Android Termux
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

This [tutorial video](https://www.youtube.com/watch?v=SAGu58KTDww&list=PLczFHGJFYQrlIbcD-Qm3XrFAYSjwGDcWc) might be helpful for you.

### ⚙️💻 Manual Setup for Linux, MacOS, Android Termux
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

This [tutorial video](https://www.youtube.com/watch?v=d9Z5irgtkZE&list=PLczFHGJFYQrlIbcD-Qm3XrFAYSjwGDcWc) might be helpful for you.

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