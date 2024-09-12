```
<extension-name>
  ┣━ .fast
  ┣━ .idea
  ┣━ .vscode
  ┣━ assets  1️⃣  
  ┣━ deps    2️⃣ 
  ┣━ out
  ┣━ src
  ┃    ┣━ <domain>
  ┃    ┃   ┗━ <company>
  ┃    ┃       ┗━ <extensionname>
  ┃    ┃           ┗━ <ExtensionName>.java  3️⃣ 
  ┃    ┃           ┗━ <RelevantSource>.kt
  ┃    ┣━ AndroidManifest.xml  4️⃣ 
  ┃    ┗━ proguard-rules.pro   5️⃣ 
  ┣━ .classpath
  ┣━ .gitignore
  ┣━ .project
  ┣━ fast.yml  6️⃣
  ┗━ README.md
```

1. **`assets` directory**  
   * This is where you store all your extension's assets.

2. **`deps` directory**  
   * This is where you keep your extension's dependencies (JAR, AAR).

3. **`<Extension>.java`**  
   * This is your extension's source file. Currently, only Java is supported for the main component, but Kotlin support is planned.

4. **`AndroidManifest.xml`**  
   * This file defines all the Android manifest tags required by your extension.  
   * For more details, check out [this wiki](https://github.com/jewelshkjony/fast-cli/wiki/Android%E2%80%90Manifest%E2%80%90File).

5. **`proguard-rules.pro`**  
   * Here you define the ProGuard rules for your extension.  
   * For more information about ProGuard rules, refer to the [usage manual](https://www.guardsquare.com/en/products/proguard/manual/usage).

6. **`fast.yml`**  
   * This file holds the build configuration for your extension.  
   * To learn more about `fast.yml` and its supported fields, visit [this wiki](https://github.com/jewelshkjony/fast-cli/wiki/Metadata%E2%80%90File%E2%80%90(fast.yml)).