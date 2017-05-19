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