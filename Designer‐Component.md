This is mandatory to define `@DesignerComponent` or `@Component` annotation to declare the component class. In this way you'll be able to use Multi-component within a single extension.

## Example

```java
@DesignerComponent(
    versionName = "1.0",
    description = "Developed by Jewel Shikder Jony.",
    iconName = "icon.png"
)
```

```java
@Component(
    versionName = "1.0",
    description = "Developed by Jewel Shikder Jony.",
    iconName = "icon.png"
)
```

## Attributes
- Required attributes: `iconName`
- Deprecated attributes: `version`
- Optional attributes: `versionName`, `description`, `designerHelpDescription`, `helpUrl`, `licenseName`, `androidMinSdk`
- Ignored attributes: `category`, `nonVisible`