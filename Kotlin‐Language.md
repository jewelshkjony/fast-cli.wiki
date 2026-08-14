With **FAST** v2.0.0+, extension developers enjoy first-class Kotlin language support! You can:
  * Write your extensions in pure Kotlin.
  * Use Kotlin libraries in new or existing extensions.
  * Integrate Kotlin seamlessly into your existing extensions.

### Enabling Kotlin in extensions
1. In your extension's config file (`fast.yml`), add the following:
  
   ```yaml
      kotlin: true
   ```

* or just add this line into `dependencies`:

  ```yaml
     dependencies:
     - org.jetbrains.kotlin:kotlin-stdlib:1.9.24
  ```

2. You're done! You’re now set to use libraries written in Kotlin and mix Kotlin code with existing Java code.

   **2.1:** Build the extension as you normally would with the `fast build` command. When you're ready to ship the extension, use `fast build -r` or `fast build -s` to optimize and reduce its size.

### Changing Kotlin compiler version
By default FAST provides `v1.9.24`. If you want to change the kotlin compiler version, follow below steps:

1. Change the `kotlin_version` in [fast.yml](https://github.com/jewelshkjony/fast-cli/wiki/Config%E2%80%90File%E2%80%90(fast.yml)) like below:

```yaml
kotlin_version: 1.9.24
```

2. Now sync project by running `fast sync` (mandatory).
3. If necessary, FAST will download the specific compiler. Wait until it downloads. 
4. You're done. FAST will now use the specified compiler for compiling Kotlin sources for this project.

### Frequently Asked Questions

1. **Why is the extension size so large when built without the `-r` or `-s` argument?**<br>
   **Answer:** This is because AI2 does not natively support Kotlin, so FAST includes the Kotlin Standard libraries with every extension that uses Kotlin or Kotlin libraries. To address this, using the proguard (`-r`) or the R8 (`-s`) argument during the build process, it will shrink your extension's size by nearly 99% by removing unnecessary parts of the Kotlin Standard library. Alternatively, if you're not using ProGuard or R8, pass (`-o`) argument to optimize the `AndroidRuntime.jar` by compressing it hardly.

2. **Why does kotlin compilation take so long?**<br>
   **Answer:** This is due to the nature of the Kotlin compiler, which is generally slower than the Java compiler in most cases. Unfortunately, there isn’t much that can be done to significantly improve the compilation performance.

3. **Can I write Java & Kotlin both together in same extension?**<br>
   **Answer:** Yes, you can!