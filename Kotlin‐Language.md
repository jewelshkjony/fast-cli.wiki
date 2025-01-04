With **FAST** v1.0.0+, extension developers enjoy first-class Kotlin language support! You can:
  * Write your extensions in pure, idiomatic Kotlin
  * Use Kotlin libraries in new or existing extensions
  * Integrate Kotlin seamlessly into your existing extensions

## Table of contents
* [Enabling Kotlin in extensions](https://github.com/jewelshkjony/fast-cli/wiki/Kotlin%E2%80%90Language#enabling-kotlin-in-extensions)
* [Frequently asked questions](https://github.com/jewelshkjony/fast-cli/wiki/Kotlin%E2%80%90Language#frequently-asked-questions)

## Enabling Kotlin in extensions
1. In your extension's config file (`fast.yml`), add the following:
  
   ```yaml
      kotlin: true
   ```

* or just add this line into `dependencies`:

  ```yaml
     dependencies:
     - org.jetbrains.kotlin:kotlin-stdlib:1.9.24
  ```

2. Done! You’re now set to use libraries written in Kotlin and mix Kotlin code with existing Java code.

   2.1. Build the extension as you normally would with the `fast build` command. When you're ready to ship the extension, use `fast build -r` or `fast build -s` to optimize and reduce its size.

## Frequently Asked Questions

1. **Why is the extension size so large when built without the `-r` or `-s` argument?**<br>
   **Answer:** This is because AI2 does not natively support Kotlin, so FAST includes the Kotlin Standard libraries with every extension that uses Kotlin or Kotlin libraries. To address this, using the proguard (`-r`) or the R8 (`-s`) argument during the build process, it will shrink your extension's size by nearly 99% by removing unnecessary parts of the Kotlin Standard library. Alternatively, if you're not using ProGuard or R8, pass (`-o`) argument to optimize the `AndroidRuntime.jar` by compressing it hardly.

2. **Why does compilation take so long?**<br>
   **Answer:** This is due to the nature of the Kotlin compiler, which is generally slower than the Java compiler in most cases. Unfortunately, there isn’t much that can be done to significantly improve the compilation performance.

3. **Can I use all the APIs of Kotlin Standard Libraries in my extension?**<br>
   **Answer:** Yes, you can!