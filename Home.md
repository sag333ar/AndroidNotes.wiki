Welcome to the AndroidNotes wiki!

* [AndroidManifest.xml](https://github.com/sag333ar/AndroidNotes/wiki/AndroidManifest.xml)
* [Activity](https://github.com/sag333ar/AndroidNotes/wiki/Activity)

### Quick Tips / Code snippets

#### Starting another activity.

```java
Intent intent = new Intent(this, AnotherActivity.class);
intent.putExtra("MessageName", "Data To Pass");
startActivity(intent);
```