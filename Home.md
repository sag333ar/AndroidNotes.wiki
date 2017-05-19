Welcome to the AndroidNotes wiki!

* [AndroidManifest.xml](https://github.com/sag333ar/AndroidNotes/wiki/AndroidManifest.xml)
* [Activity](https://github.com/sag333ar/AndroidNotes/wiki/Activity)

### Quick Tips / Code snippets

#### Starting another activity

```java
Intent intent = new Intent(this, AnotherActivity.class);
intent.putExtra("MessageName", "Data To Pass");
startActivity(intent);
```

#### Supporting Localization
Settings for Values. For example, if we wish to support Hindi language, values folder name would be `values-b+hi`.
Make sure you add `-b+` between `values` and language code `hi`.
Here are few examples.

* `values-b+mr` for Marathi.
* `values-b+en` for English.
* `values-b+gu` for Gujarati.

```
values/
    strings.xml
values-b+es/
    strings.xml
```
Settings for Mipmaps or Assets

```
mipmap/
    country_flag.png
mipmap-b+es+ES/
    country_flag.png
```