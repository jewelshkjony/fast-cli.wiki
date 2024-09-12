The `migrate` command allows you to transition your old extensions (Rush or extension-template) projects to Fast. Regardless of the size of your extension, the migration will be completed in just a few seconds.

## How to Migrate
To migrate your extension built with Rush or extension-template, follow these steps:
* [Install Fast](https://github.com/jewelshkjony/fast-cli/wiki/Installation).
* Open your terminal and navigate (`cd`) to the directory where you want to create the migrated project.
* Run `fast migrate rush <rush.yml>` or `fast migrate ai2 <packageName> <build.xml>`.
* If the migration fails, there may be errors in your extension's source file. Fix them and re-run `fast migrate`.
* If the migration succeeds, congratulations! Your extension has been migrated to Fast and will be located one directory up with the same name as your extension.

## FAQs
1. **Why do I get the "rush.yml is not found!" error?**  
   👉 This error occurs because Fast could not locate the `rush.yml` file in the Rush project directory.

2. **Why do I get the "build.xml is not found!" error?**  
   👉 This happens when Fast is unable to find the `build.xml` file in the extension-template project directory.

3. **Why do I get the "package is not found!" error?**
    👉 This error occurs because Fast could not locate the package directory files in the extension-template project directory.

4. If you’re sure the missing file is present, start a new discussion [here](https://github.com/jewelshkjony/fast-cli/discussions), and we’ll help investigate the issue.

5. **Why am I unable to build the migrated extension?**  
   👉 The `@DesignerComponent` annotations may be missing or the `version` attribute is missing on this annotaion.
   👉 The `@SimpleProperty` annotations may be missing the `category` attribute.