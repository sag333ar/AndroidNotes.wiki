Invoking web-service using Async task.

**Step 1.** Update `AndroidManifest.xml` file & make sure you've added `INTERNET` uses permission.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.sagar.kothari.sampleapp18may">
    <uses-permission android:name="android.permission.INTERNET" />
```

**Step 2.** Create a Custom Async class.

Please thoroughly review the following code with inline comments.

```java
// Create a class for Async task. In my case, it is GetAPICalls.
// 1. Void = Background Process takes no input = doInBackground(Void... params)
// 2. Void = On receiving updates from process, we do nothing = onProgressUpdate(Void... values)
// 3. String = On completing process, it returns String = String doInBackground

public class WebServiceGet extends AsyncTask<Void, Void, String> {

    // Context is needed to show progress dialog.
    Context context;

    // On Pre-execute, we'll show progress dialog & on post-execute, we'll hide it.
    ProgressDialog progressDialog;

    // Using callback, we'll send the received string to class
    // which has implemented following interface.
    WebServiceGetCompletionHandler webServiceGetCompletionHandler;

    // A string passed by invoker-class from which we'll generate URL
    String stringURL;

    // Default public Constructor, in which we set context to show progress dialog.
    // we set completionHandler - to execute a call-back method from onPostExecute
    // we set a string - which will be used in doInBackground to execute Async task.
    public WebServiceGet(Context context,
                         WebServiceGetCompletionHandler webServiceGetCompletionHandler,
                         String stringURL) {
        this.context = context;
        this.webServiceGetCompletionHandler = webServiceGetCompletionHandler;
        this.stringURL = stringURL;
    }

    // doInBackground will invoke method below. Overriding following method is must.
    @Override
    protected String doInBackground(Void... params) {
        try {
            return this.getStringFromRequest();
        } catch (Exception e) {
            return null;
        }
    }

    // A method which will execute get request
    protected String getStringFromRequest() throws Exception {
        // take HttpURLConnection & bufferReader variables.
        // we're declaring it here so that in finally scope, we can close & disconnect them.
        HttpURLConnection httpURLConnection = null;
        BufferedReader bufferedReader = null;

        // Try creating URL, try connecting try reading Buffer etc.
        try {
            // Create URL
            URL url = new URL(stringURL);

            // open connection
            httpURLConnection = (HttpURLConnection) url.openConnection();

            // set the request method
            httpURLConnection.setRequestMethod("GET");

            // connect the connection.
            httpURLConnection.connect();

            // get the inputStream.
            InputStream stream = httpURLConnection.getInputStream();

            // if inputStream is null, there is nothing to get. return immediately.
            if (stream == null) {
                return null;
            }

            // create a new String buffer
            StringBuffer buffer = new StringBuffer();

            // from inputStream, create InputStreamReader & from that create bufferReader.
            bufferedReader = new BufferedReader(new InputStreamReader(stream));

            // An instance to iterate through loop.
            String line;

            // iterate till the end of response & append to buffer
            while((line = bufferedReader.readLine()) != null) {
                buffer.append(line + "\n");
            }

            // convert buffer to string & return that string.
            return buffer.toString();
        } catch (Exception e) {
            // re-throw exception.
            throw e;
        } finally {
            // make sure connection is closed.
            if (httpURLConnection != null) {
                httpURLConnection.disconnect();
            } if (bufferedReader != null) {
                // make sure reader is closed.
                try {
                    bufferedReader.close();
                } catch (Exception e) {
                    throw e;
                }
            }
        }
    }

    @Override
    protected void onPreExecute() {
        super.onPreExecute();
        // start showing progress dialog.
        progressDialog = new ProgressDialog(context);
        progressDialog.setTitle("Loading Data");
        progressDialog.show();
    }

    @Override
    protected void onPostExecute(String s) {
        super.onPostExecute(s);
        // on completion hide progress dialog.
        progressDialog.hide();

        // invoke the callback if set.
        if (this.webServiceGetCompletionHandler  != null) {
            this.webServiceGetCompletionHandler.completionHandler(s);
        }
    }

    @Override
    protected void onProgressUpdate(Void... values) {
        super.onProgressUpdate(values);
    }

    @Override
    protected void onCancelled() {
        super.onCancelled();
        // on cancel hide progress dialog.
        progressDialog.hide();
    }
}
```

**Step 3.** Interface which is used in above code.

```java
public interface WebServiceGetCompletionHandler {
    void completionHandler(String message);
}
```

**Step 4.** Implement above interface & execute above Async Task.

```java
public class MainActivity extends AppCompatActivity implements WebServiceGetCompletionHandler {
    public static final String extraMsg = "extraMsg";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    public void btnTapped(View view) {
        // Create an instance of Async Task
        GetAPICalls getAPICalls = new GetAPICalls(this);
        // Set the call back method
        getAPICalls.setGetAPICallBack(this);
        // start the async task
        getAPICalls.execute();
    }

    // following method will be invoked when async task is complete.
    @Override
    public void completionHandler(String message) {
        Intent intent = new Intent(this, SecondActivity.class);
        intent.putExtra(MainActivity.extraMsg, message);
        startActivity(intent);
    }
}
```