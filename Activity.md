### Creating an Activity

```java
public class ActivityName extends AppCompatActivity {
}
```

### Overriding On create method

```java
@Override // Override keyword
protected void onCreate(Bundle savedInstanceState) { // method defination
    // method body

    // invoke super onCreate method
    super.onCreate(savedInstanceState);

    // load layout-xml for that activity
    setContentView(R.layout.activity_name_layout);
}
```

### Connecting Graphic Interface Elements to Activity class

```java
public class SecondActivity extends AppCompatActivity {

    // Step 1.
    // a variable which can be accessed within class' object.
    TextView textView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_second);

        // Step 2.  
        // After loading the layout, connect GUI-layout-element to class.
        this.textView = (TextView) findViewById(R.id.SecondTextView);
    }
}
```