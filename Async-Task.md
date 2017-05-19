Invoking web-service using Async task.

Step 1. Update `AndroidManifest.xml` file & make sure you've added `INTERNET` uses permission.

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.sagar.kothari.sampleapp18may">
    <uses-permission android:name="android.permission.INTERNET" />
```

Step 2. Create a Custom Async class.

Please thoroughly review the following code with inline comments.

```java
// Create a class for Async task. In my case, it is GetAPICalls.
// 1. Void = Background Process takes no input = doInBackground(Void... params)
// 2. Void = On receiving updates from process, we do nothing = onProgressUpdate(Void... values)
// 3. String = On completing process, it returns String = String doInBackground
public class GetAPICalls extends AsyncTask<Void, Void, String> {

    // Context is needed to show progressHud.
    Context context;

    // On Pre-execute, we'll show progress dialog & on post-execute, we'll hide it.
    ProgressDialog progressDialog;

    // Using callback, we'll send the received string to class which has implemented following interface.
    GetAPICallBack getAPICallBack;

    // Default public Constructor, in which we set context to show progress dialog.
    public GetAPICalls(Context context) {
        this.context = context;
    }

    // Setter method to set the interface for call-back.
    public void setGetAPICallBack(GetAPICallBack getAPICallBack) {
        this.getAPICallBack = getAPICallBack;
    }

    // Overriding following method is must.
    @Override
    protected String doInBackground(Void... params) {
        // try catch is must as function may throw exception.
        try {
            return this.getStringFromRequest();
        } catch (Exception e) {
            return null;
        }
    }

    // A method which will execute get request
    protected String getStringFromRequest() throws Exception {

        // take HttpURLConnection, String & bufferReader variables.
        HttpURLConnection httpURLConnection = null;
        BufferedReader bufferedReader = null;
        String json = null;

        // Try connecting to URL
        try {
            // Create URL
            URL url = new URL("http://www.mocky.io/v2/591eccf7110000ad0007b3e4");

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

            // iterate till the end of response.
            while((line = bufferedReader.readLine()) != null) {
                buffer.append(line + "\n");
            }

            // convert buffer to string.
            json = buffer.toString();

            // return the response received in JSON.
            return json;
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
        if (this.getAPICallBack != null) {
            this.getAPICallBack.stringReceived(s);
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

Step 3. Interface which is used in above code.

```java
public interface GetAPICallBack {
    void stringReceived(String message);
}
```

Step 4. Implement above interface & execute above Async Task.

```java
public class MainActivity extends AppCompatActivity implements GetAPICallBack {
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
    public void stringReceived(String message) {
        Intent intent = new Intent(this, SecondActivity.class);
        intent.putExtra(MainActivity.extraMsg, message);
        startActivity(intent);
    }
}
```