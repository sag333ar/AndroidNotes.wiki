Welcome to the AndroidNotes wiki!

* [AndroidManifest.xml](https://github.com/sag333ar/AndroidNotes/wiki/AndroidManifest.xml)
* [Activity](https://github.com/sag333ar/AndroidNotes/wiki/Activity)
* [Async Task](https://github.com/sag333ar/AndroidNotes/wiki/Async-Task)

### Quick Tips / Code snippets

#### Starting another activity

```java
Intent intent = new Intent(this, AnotherActivity.class);
intent.putExtra("MessageName", "Data To Pass");
startActivity(intent);
```

#### Getting Extra message from previous Activity.

```java
public class SecondActivity extends AppCompatActivity {

    TextView textView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_second);

        // set the textView
        this.textView = (TextView) findViewById(R.id.SecondTextView);

        // Get Intent
        Intent intent = getIntent();

        // Get Extra message which was passed by previous Activity
        String string = intent.getStringExtra(MainActivity.extraMsg);

        // Set that as a text on a textView
        this.textView.setText(string + getResources().getString(R.string.app_name));
    }
}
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