## Prerequisites
To start building AI2 extensions with Fast, ensure that **Java JDK version 8** is installed on your system. To verify the correct JDK version, run `java -version` in your preferred terminal. The output should look something like this:
```.sh
  java version "1.8.0_391"
```

To install Fast on your system, execute the following commands in the appropriate shell.

### Using PowerShell <small>(Windows only)</small>
   ```ps1
   iwr https://raw.githubusercontent.com/jewelshkjony/fast-cli/main/scripts/install/install.ps1 -useb | iex
   ```

With PowerShell, the script automatically updates the `PATH` environment variable for you.

### Using Shell
   ```sh
   curl https://raw.githubusercontent.com/jewelshkjony/fast-cli/main/scripts/install/install.sh -fsSL | sh
   ```