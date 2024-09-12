Here is the example of the `@DesignerComponent` annotation:

````java
@DesignerComponent(
    version = 1,
    versionName = "1.0",
    description = "Developed by Jewel Shikder Jony.",
    iconName = "icon.png"
)
````

The `version` and the `iconName` attributes are mandatory to declare, others are optional. And the `@DesignerComponent` should be present at the extension components classes. Fast supports multi-component. The icon should be present in the `assets` directory.