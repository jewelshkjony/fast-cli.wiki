## Project Tree

```
<PROJECT_DIR>
  ┣━ .fast
  ┣━ .idea
  ┣━ .vscode
  ┣━ aidl 1️⃣
  ┃    ┗━ <domain>
  ┃       ┗━ <company>
  ┃          ┗━ <example>
  ┃             ┗━ <SourceFile.aidl>
  ┣━ assets 2️⃣
  ┣━ cpp 3️⃣
  ┃   ┣━ <CMakeLists.txt>
  ┃   ┗━ <SourceFile.cpp>
  ┣━ deps 4️⃣
  ┣━ out 5️⃣
  ┣━ res 6️⃣
  ┃   ┣━ drawable
  ┃   ┃  ┗━ shape_oval_normal.xml
  ┃   ┃  ┗━ shape_rectangle_normal.xml
  ┃   ┣━ layout
  ┃   ┃  ┗━ bmb_simple_button.xml
  ┃   ┃  ┗━ bmb_ham_button.xml
  ┃   ┗━ values
  ┃      ┗━ strings.xml
  ┃      ┗━ styles.xml
  ┃      ┗━ colors.xml
  ┣━ src 7️⃣
  ┃    ┣━ <domain>
  ┃    ┃   ┗━ <company>
  ┃    ┃     ┗━ <extensionname>
  ┃    ┃        ┗━ <SourceFile>.java
  ┃    ┃        ┗━ <SourceFile>.kt
  ┃    ┃        ┗━ <SourceFile>.xtend
  ┃    ┃        ┗━ <SourceFile>.hx
  ┃    ┣━ AndroidManifest.xml 8️⃣
  ┃    ┗━ proguard-rules.pro 9️⃣
  ┣━ .classpath
  ┣━ .gitignore
  ┣━ .project
  ┣━ fast.yml 🔟
  ┗━ README.md
```

## Explanation

1. **`aidl` directory**
   * This is where you write AIDL sources.

2. **`assets` directory**  
   * This is where you put extension's assets (including components icons and other assets).

3. **`cpp` directory**
   * This is where you write C/C++ sources with the `CMakeLists.txt` file. Run `fast sync` to compile native sources.

4. **`deps` directory**  
   * This is where you keep your extension's dependencies (JAR, AAR).

5. **`out` directory**
   * This is where FAST-CLI generates output files (including extension).

6. **`res` directory**
   * This is where you put extension's resources. Run `fast sync` to compile resources.

7. **`src` directory**
   * This is where you write Java/Kotlin/Xtend or Haxe sources.

8. **`AndroidManifest.xml`**  
   * This file defines all the Android manifest tags required by your extension.  
   * For more details, check out [this wiki](https://github.com/jewelshkjony/fast-cli/wiki/Android%E2%80%90Manifest%E2%80%90File).

9. **`proguard-rules.pro`**  
   * Here you define the ProGuard/R8 rules for your extension.  
   * For more information about ProGuard/R8 rules, refer to the [usage manual](https://www.guardsquare.com/en/products/proguard/manual/usage).

10. **`fast.yml`**  
   * This file holds the build configuration for your extension.  
   * To learn more about `fast.yml` and its supported fields, visit [this wiki](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)).