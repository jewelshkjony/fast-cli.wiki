The `migrate` command allows you to convert your old extensions (Rush, extension-template or App Inventor source based) project to FAST. Regardless of the size of your extension, the migration will be completed in just a few seconds.

## ⚠️ Prerequisites
Install the [FAST-CLI](https://github.com/jewelshkjony/fast-cli/wiki/Installation) if already not installed.

### ❓️ How to Migrate Rush Project
To migrate your extension built with Rush, follow these steps:
1. Open or navigate terminal at where you want to create the migrated project.
2. Run `fast migrate rush <rush.yml>`.
2.1. `<rush.yml>`, here you need to set the absolute path of the `rush.yml` file.
2.2. If the migration fails, there may be errors in your extension's sources. Fix them and re-run migrate command.
3. If the migration succeeds, congratulations! Your extension has been migrated to FAST and will be located one directory up with the same name as your extension.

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