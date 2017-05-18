Welcome to the AndroidNotes wiki!

## AndroidManifest.xml

### Application tag
To provide application settings. 
Few examples are provided below.
It comes under root-`manifest` xml-element.

What - `android:icon="@mipmap/ic_launcher"`

Why - Provide App Launch Icon

***

What - `android:label="@string/app_name"`

Why - Provide App name

***

What - `android:roundIcon="@mipmap/ic_launcher_round"`

Why - Provide App Round Icon

***

#### Example of Application tag is as follows.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.sagar.kothari.sampleapp18may">
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

***

### Activity tag

Why - All activities which are part of application must be listed here under application tag.
Followings are the examples for different settings for activity.

***

What - `<activity android:name=".SecondActivity"> </activity>`

Why - To provide activity name. Activity name is must. It will populate automatically based on number of activity classes that you've in application.

***

What - `android:parentActivityName=".MainActivity">`

Why - To specify parent activity name. If you provide such parent activity name, you'll see a back button on top orElse user has to press back from Android.

***

What - Intent filter

Why - So far, as per my knowledge (at this initial learning stage), for specifying launching activity.

```xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

#### An example of activity tags is as follows.

```xml
<activity android:name=".MainActivity">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

<activity android:name=".SecondActivity"
    android:parentActivityName=".MainActivity">
</activity>
```
