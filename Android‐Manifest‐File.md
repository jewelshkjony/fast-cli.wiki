Similar to an Android Archive (AAR) library, FAST allows you to define the necessary Android manifest tags for your extension directly in the `AndroidManifest.xml` file. This eliminates the need for annotations like `@UsesServices`, `@UsesPermissions` and `@UsesActivities`, reducing the complexity of managing Android manifest tags.

## Supported tags
* Every tag that goes inside the [`<application>`](https://developer.android.com/guide/topics/manifest/application-element) tag.
* [`<uses-permission>`](https://developer.android.com/guide/topics/manifest/uses-permission-element)
* [`<queries>`](https://developer.android.com/guide/topics/manifest/queries-element)