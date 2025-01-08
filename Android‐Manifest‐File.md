Similar to an Android Archive (AAR) library, FAST allows you to define the necessary Android manifest tags for your extension directly in the `AndroidManifest.xml` file. This eliminates the need for annotations like `@UsesServices`, `@UsesPermissions` and `@UsesActivities`, reducing the complexity of managing Android manifest tags.

### Supported tags
* Every tag that goes inside the [`<application>`](https://developer.android.com/guide/topics/manifest/application-element) tag.
* [`<uses-permission>`](https://developer.android.com/guide/topics/manifest/uses-permission-element)
* [`<queries>`](https://developer.android.com/guide/topics/manifest/queries-element)

### Component Specific
When you're using multi-components and need to declare specific manifest stuff for each one, check out this example:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
  package="domain.company.extensionname">

  <component name="MyFirstComponent">
    <application>
      <meta-data android:name="io.sentry.ndk.scope-sync.enable" android:value="true" />
      <meta-data android:name="io.sentry.auto-init" android:value="false" />
    </application>
  
    <uses-permission android:name="android.permission.INTERNET" />
  </component>

  <component name="MySecondComponent">
    <application>
      <meta-data android:name="com.startapp.sdk.RETURN_ADS_ENABLED" android:value="false" />
      <activity android:name="com.facebook.ads.AudienceNetworkActivity" 
        android:configChanges="keyboardHidden|orientation|screenSize" 
        android:exported="false" />
      <activity
        android:name="io.bidmachine.nativead.view.VideoPlayerActivity" />
    </application>

    <queries>
      <intent>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" />
      </intent>
    </queries>
  
    <uses-permission android:name="android.permission.INTERNET" />
  </component>
</manifest>
```