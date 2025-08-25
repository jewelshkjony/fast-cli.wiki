## Project Tree

```
<extension-name>
  ┣━ .fast
  ┣━ .idea
  ┣━ .vscode
  ┣━ assets 1️⃣ 
  ┣━ aidl 2️⃣
  ┃    ┗━ <domain>
  ┃        ┗━ <company>
  ┃            ┗━ <example>
  ┃                ┗━ <SourceName>.aidl 3️⃣
  ┣━ deps 4️⃣
  ┣━ out 5️⃣
  ┣━ src 6️⃣
  ┃    ┣━ <domain>
  ┃    ┃   ┗━ <company>
  ┃    ┃       ┗━ <extensionname>
  ┃    ┃           ┗━ <ExtensionName>.java 7️⃣  
  ┃    ┃           ┗━ <RelevantSource>.kt
  ┃    ┣━ AndroidManifest.xml 8️⃣
  ┃    ┗━ proguard-rules.pro 9️⃣ 
  ┣━ .classpath
  ┣━ .gitignore
  ┣━ .project
  ┣━ fast.yml 🔟
  ┗━ README.md
```

## Explanation

1. **`assets` directory**  
   * This is where you store all your extension's assets.

2. **`aidl` directory**
   * This is the root/parent directory root for .aidl files.

3. **

2. **`deps` directory**  
   * This is where you keep your extension's dependencies (JAR, AAR).

3. **`<Extension>.java`**  
   * This is your extension's source file (Java/Kotlin).

4. **`AndroidManifest.xml`**  
   * This file defines all the Android manifest tags required by your extension.  
   * For more details, check out [this wiki](https://github.com/jewelshkjony/fast-cli/wiki/Android%E2%80%90Manifest%E2%80%90File).

5. **`proguard-rules.pro`**  
   * Here you define the ProGuard/R8 rules for your extension.  
   * For more information about ProGuard/R8 rules, refer to the [usage manual](https://www.guardsquare.com/en/products/proguard/manual/usage).

6. **`fast.yml`**  
   * This file holds the build configuration for your extension.  
   * To learn more about `fast.yml` and its supported fields, visit [this wiki](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)).